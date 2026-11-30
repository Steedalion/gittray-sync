# GitTray Sync — Functional Specification

Version 0.1 · 31 Oct 2026 (updated 4 Nov 2026)

## 1. Purpose and scope

GitTray Sync is a small Linux desktop app that keeps several project folders in sync with their Git remotes, replacing cloud-sync folders. It runs as a background daemon. You control it from a terminal CLI and a system-tray icon that opens a UI.

**Goals**

- Monitor many projects at once, for both local changes (to push) and remote changes (to pull).
- Commit and push on a schedule, either automatically or after asking the user, offering preset commit messages.
- Never lose data: no force-push, no silent overwrites, stop and tell the user on conflicts.
- Stay out of the way: tray icon only, notifications only when something needs attention.

**In scope (v1)**

- Existing Git repositories that already have a remote and an upstream branch configured.
- One branch per project: whatever branch is checked out at the time of each sync cycle.
- Linux desktops with a StatusNotifier/AppIndicator tray (KDE, GNOME with extension, XFCE, Cinnamon).

**Out of scope (v1)**

- Branch management of any kind: creating, switching, merging or tracking multiple branches. The user switches branches with ordinary `git`; the app follows the current branch.
- Creating repositories or remotes, or hosting.
- Conflict resolution inside the app (it detects and reports; the user resolves with Git).
- Windows, macOS, mobile.
- Large-binary handling beyond what the repo's own Git LFS setup already does.

## 2. Concepts and terminology

Each project moves through a small set of states, and every action in the app is defined against them.

| Term | Meaning |
| --- | --- |
| Project | A local Git working tree registered with the app, identified by a short unique name and its absolute path. |
| Current branch | The branch checked out in the project at the moment a cycle starts. The app reads it, never changes it. |
| Upstream | The remote-tracking branch of the current branch (`@{u}`). Required for sync. |
| Sync cycle | One pass over a project: check local changes, commit (auto or ask), fetch, pull, push. |
| Commit mode | Per project: `auto` (commit without asking), `ask` (prompt with preset messages), or `manual` (only on user command). |
| Pull mode | Per project: `auto` (pull when remote is ahead and it is safe) or `notify` (tell the user, wait for a command). |
| Preset message | A commit message template the user picks from, such as `WIP`, `Notes update` or `End of day {date}`. |
| Pause | A project or the whole app stops sync cycles until resumed. Monitoring of status continues. |

**Project states**

| State | Meaning | Tray colour |
| --- | --- | --- |
| Clean | No local changes, not ahead or behind upstream. | Normal |
| Dirty | Uncommitted local changes. | Normal |
| Ahead | Local commits not yet pushed. | Normal |
| Behind | Upstream has commits not yet pulled. | Normal |
| Diverged | Both ahead and behind. | Normal (resolved by pull with rebase) |
| Awaiting input | A commit prompt is waiting for the user. | Attention |
| Syncing | A cycle is running. | Busy |
| Paused | Sync paused by user. | Muted |
| Conflict | A rebase or merge stopped on conflicts. | Error |
| Error | Any other failure: no upstream, auth, network, detached HEAD, missing path. | Error |

## 3. Architecture overview

One background daemon owns all monitoring and every Git operation; the CLI and the tray are thin clients that send it commands and display its state.

```mermaid
flowchart TB
    CLI["gts CLI (terminal)<br/>commands, --json output<br/>interactive commit prompt"]
    TRAY["Tray app<br/>icon, menu, main window<br/>commit prompt dialog"]
    subgraph D["gtsd daemon (systemd user unit)"]
        W["Watcher<br/>inotify + status polling<br/>debounce, then mark Dirty"]
        S["Scheduler<br/>intervals, prompts, timeouts<br/>one Git op per project"]
        E["Sync engine<br/>commit, fetch, pull, push<br/>runs the user's own git"]
        W --> S --> E
    end
    P["Project folders<br/>working trees, current branch"]
    C["Config and state<br/>config.toml, activity log"]
    R["Git remotes<br/>GitHub, GitLab, own server"]
    CLI <-->|Unix socket| D
    TRAY <-->|Unix socket| D
    W -->|watches| P
    S <-->|reads, writes| C
    E <-->|fetch, pull, push| R
```

- **Daemon (`gtsd`)**: runs as a systemd user service, started at login. Holds project state and runs sync cycles. Works with no desktop session.
- **IPC**: JSON messages over a Unix socket in `$XDG_RUNTIME_DIR`. The daemon also pushes state-change events, so the tray and `gts watch` update live.
- **CLI (`gts`)** and **Tray app**: no Git logic of their own. If the tray is closed, prompts fall back to desktop notifications, then to the CLI.
- **Git**: the daemon calls the system `git` binary, so the user's config, hooks, credential helpers, SSH agent and LFS all apply unchanged.

## 4. Functional requirements

Requirements are numbered so they can be referenced in tests and issues; "must" is required for v1, "should" is desired.

### 4.1 Project management

- **FR-1** The user must be able to add a project by path, with an optional name (default: folder name). The app must reject paths that are not Git working trees.
- **FR-2** On add, the app must check that the current branch has an upstream. If not, the project is added in Error state with the message "no upstream; run `git push -u`".
- **FR-3** The user must be able to remove a project. Removing never touches files or the repo.
- **FR-4** The user must be able to list projects with name, path, branch, state, ahead/behind counts and last sync time.
- **FR-5** The user must be able to pause and resume one project or all projects.
- **FR-6** Per-project settings (commit mode, pull mode, intervals, presets) must override global defaults.

### 4.2 Monitoring

- **FR-7** Local changes: the daemon must watch each project's working tree with inotify, ignoring `.git/` and anything Git ignores. Events are debounced (default 30 s of quiet) before the project is marked Dirty.
- **FR-8** As a fallback to inotify (watch limits, network drives), the daemon must also run `git status` on each project every local poll interval (default 5 min).
- **FR-9** Remote changes: the daemon must run `git fetch` for each project every remote poll interval (default 5 min), then compute ahead/behind against upstream.
- **FR-10** The daemon must run a full cycle for all projects at startup, after resume from suspend, and when network connectivity returns.
- **FR-11** Before each cycle the daemon must re-read the current branch. If the branch changed since the last cycle, it must log this and sync the new branch; it must not carry pending prompts across a branch change.
- **FR-12** If HEAD is detached, or a rebase, merge, cherry-pick or bisect is in progress, the project must go to Error (or Conflict) and be skipped until that clears.

### 4.3 Commit

- **FR-13** When a project is Dirty and its commit interval has elapsed (default 15 min since first change), the daemon must act by commit mode:
  - `auto`: stage all (`git add -A`) and commit with the project's default preset.
  - `ask`: raise a commit prompt (see 6.4) and wait.
  - `manual`: only show Dirty; commit on user command.
- **FR-14** Preset messages must support placeholders: `{date}`, `{time}`, `{host}`, `{project}`, `{branch}`, `{files}` (count of changed files), `{summary}` (first three changed paths).
- **FR-15** An unanswered prompt must time out (default 10 min, configurable, or never). On timeout the project's `on_prompt_timeout` setting applies: `auto` (commit with default preset), `skip` (try again next interval) or `wait` (keep waiting).
- **FR-16** The user must be able to commit from the CLI with a preset (`--preset`) or free text (`-m`).
- **FR-17** Commits must use the user's normal Git identity and hooks. If a pre-commit hook fails, the project goes to Error with the hook output.
- **FR-18** The app must never commit files larger than a configurable limit (default 50 MB) unless they are LFS-tracked; it must warn and leave them unstaged.

### 4.4 Pull

- **FR-19** When a project is Behind or Diverged and pull mode is `auto`, the daemon must pull with `git pull --rebase --autostash` on the current branch only.
- **FR-20** If the working tree is Dirty when a pull is due, the daemon must first run the commit step (FR-13). In `ask` mode, the pull waits for the answer.
- **FR-21** If the rebase stops on conflicts, the daemon must run `git rebase --abort`, restore the pre-pull state, set the project to Conflict, and notify the user. It must not attempt resolution.
- **FR-22** In `notify` pull mode, the daemon only shows Behind and notifies once per new upstream commit.

### 4.5 Push

- **FR-23** When a project is Ahead and not Behind, the daemon must push to upstream with a plain `git push` (never `--force`).
- **FR-24** Pushes must be batched: at most one push per project per push interval (default 2 min), so a burst of commits produces one push.
- **FR-25** A rejected push (non-fast-forward) must trigger a fetch and pull (FR-19), then one retry. A second rejection sets Error.

### 4.6 Notifications and history

- **FR-26** Desktop notifications (freedesktop) must be sent for: commit prompt waiting, conflict, error, and (optional, off by default) successful pull of others' changes.
- **FR-27** Each project must keep an activity log of cycles: time, branch, action, result, commit hash, message. The last 500 entries per project are kept.
- **FR-28** Notifications must be rate-limited: the same error on the same project is shown at most once per hour.

## 5. CLI specification

The CLI binary is `gts`. Every command talks to the running daemon; if none is running, commands that need it start it (except `daemon stop`). All commands accept `--json` for machine-readable output. `<project>` is a project name, or `.` for the project containing the current directory; omitted means all projects where that makes sense.

| Command | Purpose |
| --- | --- |
| `gts add <path> [--name N] [--mode auto\|ask\|manual]` | Register a project. |
| `gts remove <project>` | Unregister a project (files untouched). |
| `gts list` | Table of projects: name, branch, state, ahead/behind, last sync. |
| `gts status [<project>]` | Detailed status, including pending prompt and last error. |
| `gts sync [<project>]` | Run a full cycle now (commit per mode, pull, push). |
| `gts commit <project> [--preset P \| -m "msg"]` | Commit now. With no option, prompts in the terminal with the preset list. |
| `gts pull [<project>]` / `gts push [<project>]` | Run only that step now. |
| `gts pause [<project>]` / `gts resume [<project>]` | Pause or resume sync. |
| `gts log [<project>] [-n 20]` | Show the activity log. |
| `gts presets [list\|add\|remove] [<project>]` | Manage preset messages, global or per project. |
| `gts config get\|set <key> [value] [--project P]` | Read or change settings. |
| `gts daemon start\|stop\|restart\|status` | Control the daemon. |
| `gts setup` | Install the systemd user unit and autostart file for the current user. |
| `gts ui` | Open the main window. |
| `gts watch` | Live, refreshing status view in the terminal (exit with q or Ctrl-C). |

**Interactive commit in the terminal.** `gts commit <project>` with no message lists the presets numbered 1 to n, plus "type your own" and "skip". It shows the changed files first (as `git status --short`).

**Exit codes**

| Code | Meaning |
| --- | --- |
| 0 | Success |
| 1 | General error |
| 2 | Invalid usage or arguments |
| 3 | Project not found / not a Git repo |
| 4 | Conflict (sync stopped) |
| 5 | Network or authentication failure |
| 6 | Daemon not reachable |

## 6. Tray and UI specification

The tray icon shows the worst state across all projects and opens everything else; the main window is for detail and settings, not for daily use.

### 6.1 Tray icon

| State shown (worst wins, top to bottom) | Symbolic icon (shape) | Full-colour icon |
| --- | --- | --- |
| Any project in Conflict or Error | Base icon + exclamation badge | Red |
| Any commit prompt awaiting input | Base icon + dot badge | Orange |
| Any cycle running | Circular sync arrows | Animated |
| All projects paused | Base icon + pause bars | Grey |
| Everything else | Base icon | Normal |

State must be readable from shape alone: GNOME recolours symbolic icons to match the panel, so colour cannot carry meaning there. The app ships `-symbolic` SVGs and full-colour variants and lets the icon theme pick.

The tooltip shows a one-line summary, e.g. "6 projects · 1 waiting · last sync 14:02".

### 6.2 Tray menu

- Open GitTray Sync… (main window)
- One entry per project: `name — branch — state`, with a submenu: Sync now, Commit…, Pull, Push, Open folder, Open terminal here, Pause/Resume, Show log.
- Sync all now
- Pause all / Resume all
- Quit (stops the tray; asks whether to also stop the daemon)

Click behaviour differs between desktops and tray extensions, so "Open GitTray Sync…" is the first menu item. Left-click opening the window is a bonus where the desktop supports it, never the only way in.

### 6.3 Main window

- **Projects tab**: table with name, path, branch, state, ahead/behind, last sync, next action time. Buttons: Add, Remove, Sync, Pause. Double-click opens project detail.
- **Project detail**: changed files, commit mode, pull mode, intervals, presets for this project, and the activity log with commit hashes.
- **Settings tab**: global defaults (section 7), preset list editor, notification options, start at login.
- **Log tab**: combined activity log across projects, filterable by project and result.

### 6.4 Commit prompt

Shown as a notification with actions, and as a small dialog when clicked.

- Title: `Commit changes in <project> (<branch>)?`
- Body: count of changed files and the first five paths.
- Preset buttons: the project's presets in order; the default preset is highlighted and bound to Enter.
- A free-text field: "Type your own message".
- Actions: Commit and sync · Commit only (no push) · Snooze 30 min · Skip this time · Show diff (opens the user's configured diff tool or `git diff` in a terminal).
- Only one prompt per project at a time; new changes while it is open just refresh the file list.

## 7. Configuration

All settings live in one human-editable TOML file at `~/.config/gittray-sync/config.toml`; the daemon reloads it on change, and the CLI and UI write to the same file. Runtime state (activity log, last sync times) lives in `~/.local/state/gittray-sync/`.

| Setting | Default | Scope |
| --- | --- | --- |
| `commit_mode` | `ask` | global, project |
| `pull_mode` | `auto` | global, project |
| `commit_interval` | 15 min | global, project |
| `debounce` | 30 s | global, project |
| `local_poll_interval` | 5 min | global, project |
| `remote_poll_interval` | 5 min | global, project |
| `push_interval` | 2 min | global, project |
| `prompt_timeout` | 10 min (0 = never) | global, project |
| `on_prompt_timeout` | `skip` | global, project |
| `default_preset` | first in list | global, project |
| `max_file_size` | 50 MB | global, project |
| `notify_on_pull` | false | global, project |
| `quiet_hours` | none (e.g. `22:00-07:00`, no prompts, auto mode still runs) | global |
| `start_at_login` | true | global |

Example:

```toml
[defaults]
commit_mode = "ask"
pull_mode = "auto"
commit_interval = "15m"
presets = ["WIP {date} {time}", "Notes update", "End of day {date}", "Sync from {host}"]

[[project]]
name = "thesis"
path = "/home/steed/projects/thesis"
commit_mode = "auto"
default_preset = "Sync from {host}"

[[project]]
name = "lab-notes"
path = "/home/steed/notes"
presets = ["Notes {date}", "Meeting notes", "Fix typos"]
```

## 8. Error handling and safety rules

The app must prefer stopping and telling the user over any action that could lose work.

**Safety rules (always apply)**

1. Never `push --force`, `reset --hard`, `clean`, `checkout --` or `stash drop`.
2. Never switch, create or delete branches.
3. Never run a cycle while another Git process holds `.git/index.lock`; wait and retry next interval.
4. Run at most one Git operation per project at a time; projects may run in parallel.
5. If `--autostash` fails to re-apply, leave the stash in place, set Conflict, and tell the user the stash name.
6. Use the user's own Git config, credentials helper and SSH agent; never store credentials.

| Situation | Behaviour |
| --- | --- |
| No upstream on current branch | Error: "no upstream"; skip until fixed. |
| Detached HEAD | Error; skip. |
| Rebase/merge already in progress (user's own) | Skip until it ends; show Error "Git operation in progress" without a notification (FR-12). |
| Pull conflict | Abort rebase, restore state, Conflict, notify. |
| Push rejected twice | Error with Git's message. |
| Network down | Mark Offline (sub-state of Error, no notification); commits continue locally; retry when network returns. |
| Auth failure (SSH/HTTPS) | Error, one notification; no retry until next remote poll interval × 4. |
| Pre-commit hook fails | Error with hook output; changes stay uncommitted. |
| Project path missing (e.g. unmounted drive) | Error "path not found"; keep the project registered. |
| Branch changed by user mid-prompt | Cancel the prompt; next cycle starts fresh on the new branch. |
| inotify watch limit hit | Fall back to polling for that project; log a warning once. |
| Daemon crash | Restarted by systemd user unit; on start, finds any half-done operation and reports it, never resumes it automatically. |

## 9. Non-functional requirements and acceptance

v1 is done when every acceptance test below passes on a clean Linux install with 10 registered projects.

**Non-functional requirements**

- **NFR-1 Footprint**: daemon idle memory under 50 MB and under 1% CPU with 10 projects.
- **NFR-2 Responsiveness**: tray menu opens in under 300 ms; CLI commands return in under 500 ms, excluding network work.
- **NFR-3 Dependencies**: requires only `git` (2.30 or later) on PATH; tray via StatusNotifierItem/AppIndicator; notifications via freedesktop.
- **NFR-4 Packaging**: single install (distro package, pipx or Flatpak) shipping `gts`, the tray app, and a systemd user unit.
- **NFR-5 Logging**: daemon log at `~/.local/state/gittray-sync/daemon.log`, rotated at 5 MB.
- **NFR-6 Security**: daemon listens only on a Unix socket in `$XDG_RUNTIME_DIR`, readable by the user only.
- **NFR-7 Headless**: the daemon and CLI must work with no desktop session (SSH, servers); the tray is optional.

**Acceptance tests**

- [ ] Edit a file in an `auto` project: a commit with the default preset is pushed within commit interval + push interval.
- [ ] Edit a file in an `ask` project: a prompt appears; choosing a preset commits and pushes with that message, placeholders filled.
- [ ] Ignore a prompt: after the timeout, `on_prompt_timeout` is applied.
- [ ] Push from a second machine: the first machine pulls within the remote poll interval, with no prompt in `auto` pull mode.
- [ ] Create a conflicting edit on two machines: the second machine aborts the rebase, shows Conflict and a notification, and its files are unchanged.
- [ ] Switch branch with `git checkout`: the next cycle syncs the new branch; the old branch is not touched.
- [ ] Disconnect the network: commits continue, state shows Offline, pushes happen when it returns.
- [ ] Every CLI command in section 5 works with and without `--json`.

**Open questions**

- Implementation language: Python (fast to build, PyGObject/AppIndicator) or Go/Rust (single binary)?
- Should a Diverged project in `ask` mode ask before rebasing, or rebase automatically?
- Should the app offer optional squashing of auto-commits before push, or leave history as is?
- Should projects be discovered automatically under a root folder (e.g. `~/projects`), or only added explicitly?

## 10. Packaging and desktop compatibility

The app ships as native packages from GitHub Releases, built by GitHub Actions; Flatpak is deferred because its sandbox fights the app's core needs (host `git`, arbitrary folders, SSH agent, systemd user unit).

### 10.1 Distribution

| Priority | Channel | Contents and notes |
| --- | --- | --- |
| 1 | GitHub Releases: `.deb`, `.rpm` | Built with `nfpm` on every version tag. Installs `gts`, the tray app, systemd user unit, XDG autostart file, icons in `hicolor`. Declares `git` and tray/notification libraries as dependencies. |
| 2 | AUR (`PKGBUILD`) | Built from the release tarball. |
| 3 | Manual install | PyPI/pipx (if Python) or a static binary (if Go/Rust). `gts setup` writes the systemd unit and autostart file. |
| Later | COPR, PPA, Flatpak | Flatpak needs host `git` via `flatpak-spawn --host`, home access, and the `org.kde.StatusNotifierWatcher` talk permission. |

- **PKG-1** The repository must contain a GitHub Actions workflow that runs tests on every push and builds release packages on every `v*` tag.
- **PKG-2** Packages must not run any per-user setup as root; the daemon unit is enabled per user on first launch of the tray or by `gts setup`.
- **PKG-3** Uninstalling must leave the user's config, state and repositories untouched.

### 10.2 Desktop compatibility

The tray uses the StatusNotifierItem/AppIndicator protocol over D-Bus, never the legacy XEmbed tray, so it works on both X11 and Wayland.

| Desktop | Tray | Notifications with actions | Requirement on user |
| --- | --- | --- | --- |
| GNOME (Ubuntu) | Yes, AppIndicator extension enabled by default | Yes | None |
| GNOME (Fedora, vanilla) | Only with AppIndicator extension | Yes | Install extension, or use fallback |
| XFCE 4.16+ | Yes, Status Tray plugin | Yes (xfce4-notifyd) | Status Tray plugin on the panel |
| KDE Plasma | Yes, native | Yes | None |

- **DC-1** At startup the tray app must check D-Bus for `org.kde.StatusNotifierWatcher`. If absent, it shows one notification explaining how to enable a tray, then runs in fallback mode: notifications, `gts ui` and the CLI give full functionality.
- **DC-2** Commit-prompt notifications carry at most three action buttons: the default preset, the next preset, and "Other…", which opens the full prompt dialog (6.4).
- **DC-3** No X11-only features: no global hotkeys, no window positioning, no XEmbed.
- **DC-4** The tray starts from an XDG autostart `.desktop` file; the daemon from a systemd user unit. Both are honoured by GNOME and XFCE.
- **DC-5** The main window uses GTK (GTK4/libadwaita preferred; GTK3 acceptable) and must follow the system light/dark preference.

### 10.3 Test matrix

Each release must pass the acceptance tests in section 9 on:

- [ ] Ubuntu LTS, GNOME, Wayland (extension enabled)
- [ ] Fedora Workstation, GNOME, Wayland, no extension (fallback mode)
- [ ] Xubuntu or Fedora XFCE spin, X11
- [ ] Headless (SSH only): daemon and CLI
