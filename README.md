# pc1-services

Session daemons for PC1: a PipeWire audio manager and a D-Bus notification server
that keeps a persistent inbox for the controller shell.

## What it is

PC1 is a controller-only console OS (see
[MarwanOS](https://github.com/MarwanSummakieh/MarwanOS)). The shell cannot talk to
PipeWire or D-Bus itself, so these two user services do it and exchange small state
and request files with the shell. The Godot screens that render them live in
[pc1-shell](https://github.com/MarwanSummakieh/pc1-shell).

MarwanOS carries a pinned copy of these files at the same paths, recorded in its
`pc1-components.json`. That is why the source lives under `os/files/...`.

## Features

- **Audio manager** (`marwanos-audio.service`): output and microphone device
  selection, ports (including HDMI), master and per-application volume and mute,
  all through `pactl`. Volumes are limited to 0-100%. See
  [docs/audio-manager.md](docs/audio-manager.md).
- **Notification inbox** (`marwanos-notifications.service`): implements
  `org.freedesktop.Notifications` for Linux apps, and also picks up `fdm-*.json` event
  files that the [pc1-fdm](https://github.com/MarwanSummakieh/pc1-fdm) download
  manager writes from inside Proton to a spool folder in the player's home (Proton
  hides most of `/run`). Keeps the last 50 entries in a private JSON file for the shell.
- systemd user units and a D-Bus activation file for both.

## Tech stack

Python 3, PipeWire / pipewire-pulse / WirePlumber (`pactl`), dbus-python, PyGObject,
systemd user services.

## Project layout

| Path | Purpose |
|---|---|
| `os/files/usr/lib/marwanos/audio/manager.py` | Audio manager |
| `os/files/usr/lib/marwanos/notifications/server.py` | Notification server and inbox |
| `os/files/usr/lib/systemd/user/` | User service units |
| `os/files/usr/share/dbus-1/services/` | D-Bus activation for `org.freedesktop.Notifications` |
| `tests/` | Unit tests, an isolated PipeWire integration test, and notification tests |

## Running the tests

On Linux. The CI installs `python3-dbus python3-gi pipewire pipewire-pulse
wireplumber pulseaudio-utils dbus-daemon` on Ubuntu, then runs:

```bash
python3 -m unittest discover -s tests -v
```

The PipeWire integration test starts its own isolated audio server and never
connects to the user's.

## Status

Part of the [PC1 project](https://github.com/users/MarwanSummakieh/projects/3).
Split out of MarwanOS on 2026-10-06; the exported implementation includes the
2026-10-05 work from MarwanOS commit `a634e6ce3001f197524daa8cf357b160383890db`.

## License

MIT. See [LICENSE](LICENSE).
