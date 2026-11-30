# GitTray Sync

A small Linux desktop app that keeps your project folders in sync with their Git remotes — a Git-backed replacement for cloud-sync folders.

- Background daemon watches many repositories for local changes and remote updates.
- Commits automatically, or asks you first with a list of preset commit messages.
- Pulls with rebase, pushes without force, and stops to tell you on conflicts.
- Terminal CLI (`gts`) plus a system-tray icon (GNOME, XFCE, KDE) that opens a small UI.
- Works on whatever branch is checked out; switch branches with plain `git`.

**Status:** design stage. No code yet.

## Documents

- [Functional specification](docs/functional-spec.md)

## Planned usage

```sh
gts add ~/projects/thesis --mode ask
gts list
gts sync
gts commit thesis --preset "End of day {date}"
```

## License

To be decided.
