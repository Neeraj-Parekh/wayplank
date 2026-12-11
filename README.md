# Wayplank

A simple dock for GNOME on Wayland: a fork of [Plank](https://github.com/ricotz/plank)
that tracks running apps through a small GNOME Shell extension instead of X11.

[![ci](https://github.com/Neeraj-Parekh/wayplank/actions/workflows/ci.yml/badge.svg)](https://github.com/Neeraj-Parekh/wayplank/actions/workflows/ci.yml)
![License: GPL-3.0-or-later](https://img.shields.io/badge/license-GPL--3.0--or--later-blue)

## Why

Plank finds running windows through libwnck and BAMF, which only see X11
windows, so on a Wayland session it misses every native Wayland app.
Wayplank keeps Plank's renderer, themes, docklets and behaviour, and takes
its list of running apps from the companion extension
[wayplank-bridge](https://github.com/Neeraj-Parekh/wayplank-bridge), which
publishes them over D-Bus as `org.wayplank.Bridge`.

Without the bridge, Wayplank still runs and shows your pinned launchers, but
no running-app indicators.

## How it works

```
GNOME Shell ── wayplank-bridge extension ── D-Bus (org.wayplank.Bridge) ──> Wayplank dock
                 (running apps, focus,                                       (Plank renderer,
                  maximized/fullscreen state)                                 themes, docklets)
```

The dock window itself runs as an XWayland client (`GDK_BACKEND=x11`), which
is the configuration the bundled systemd unit uses.

## Requirements

- GNOME Shell on Wayland (developed on Ubuntu 26.04)
- The wayplank-bridge extension, enabled
- To build: Vala 0.34 or newer, GTK 3.10 or newer, GLib 2.48 or newer, plus
  the packages listed below

## Install

### Build from source (Debian and Ubuntu)

```bash
sudo apt install valac libgtk-3-dev libwnck-3-dev libbamf3-dev \
  libgee-0.8-dev libgnome-menu-3-dev libxfixes-dev libxi-dev \
  libdbusmenu-glib-dev libdbusmenu-gtk3-dev autoconf automake \
  libtool gettext autopoint gtk-doc-tools libxml2-utils

./autogen.sh
./configure --prefix=/usr
make -j"$(nproc)"
sudo make install
```

Then install and enable the bridge extension by following the
[wayplank-bridge README](https://github.com/Neeraj-Parekh/wayplank-bridge).

### Install script

`install.sh` detects Debian/Ubuntu, Fedora or Arch, installs the dock and the
bridge, copies an existing Plank dock configuration and starts the user
service. It logs to `/tmp/wayplank-install.log`.

```bash
curl -fsSL https://raw.githubusercontent.com/Neeraj-Parekh/wayplank/main/install.sh | bash
```

On Ubuntu 24.04 and newer the script installs a `.deb` from the latest GitHub
release. No release has been published yet, so on those
versions build from source for now.

### Debian package

Once a release is published, its `.deb` installs with:

```bash
sudo apt install ./wayplank_<version>_amd64.deb
```

The package also installs a systemd user unit.

## Run

```bash
wayplank
```

Or as a user service that starts with your GNOME session:

```bash
systemctl --user enable --now wayplank.service
```

## Configure

Open Preferences with Ctrl + right-click on the dock, or edit the settings
with `dconf` under `/net/launchpad/wayplank/`.

- **Position:** top, bottom, left or right.
- **Hide modes:** none, intelligent, auto-hide, or dodge maximized windows.
  On Wayland, intelligent hide uses the maximized and fullscreen state that
  the bridge reports, and the dock is revealed by watching the pointer at the
  screen edge (pointer barriers only work in an X11 session).

### Moving over from Plank

```bash
mkdir -p ~/.config/wayplank
cp -r ~/.config/plank/dock1 ~/.config/wayplank/
dconf dump /net/launchpad/plank/docks/dock1/ | dconf load /net/launchpad/wayplank/docks/dock1/
```

## Nyx docklet

The **Nyx** docklet puts [Nyx Continuity](https://github.com/Neeraj-Parekh/nyx-continuity)
in the dock:

- Your phone, with its battery and connection state in the tooltip
- A dot while the phone is connected, and a glow while the cursor has crossed
  over to the phone
- Files dropped on the icon are sent to the phone
- A click opens the Nyx Hub; the menu holds Nyx's actions (App Space, Recent
  Apps, Tab Mode, mirroring, second display, clipboard, phone music, camera,
  dock settings)

The docklet reads `$XDG_RUNTIME_DIR/nyx-status.ini`, which Nyx rewrites
whenever its state changes, and runs actions with the command that file
names, so nothing polls and nothing needs to be on `PATH`.

Add it from Preferences > Docklets, or in Nyx set *Show the dock in* to
**Wayplank** (Hub > Settings > Dock). Nyx then adds the docklet itself and
hides its own dock window while Wayplank is running.

## Troubleshooting

- **More logging:** set `WAYPLANK_LOG_LEVEL` to `verbose`, `debug`, `info`,
  `notify`, `warn`, `critical` or `error`. Command-line options take
  precedence.
- **Is the bridge running?**

  ```bash
  gdbus call --session --dest org.freedesktop.DBus --object-path /org/freedesktop/DBus \
    --method org.freedesktop.DBus.NameHasOwner org.wayplank.Bridge
  ```

- **Dock status:** the dock answers `Hidden`, `MatcherOk`, `RunningApps` and
  `TrackedApps` on `org.wayplank.Status`, for example:

  ```bash
  gdbus call --session --dest org.wayplank.Dock --object-path /org/wayplank/Status \
    --method org.wayplank.Status.RunningApps
  ```

- Fixed and known defects are tracked in
  [docs/DOCK_DEFECTS_2026-11-14.md](docs/DOCK_DEFECTS_2026-11-14.md).

## Project layout

| Path | What it holds |
|------|---------------|
| `lib/` | The dock library: renderer, hide manager, items, services |
| `src/` | The `wayplank` executable |
| `docklets/` | Built-in docklets (Applications, Battery, Clock, CPU monitor, Nyx, Trash and more) |
| `data/` | GSettings schema, desktop file, icons, themes |
| `debian/` | Debian packaging |
| `systemd/` | The user service unit |
| `install.sh` | Distro-detecting installer |
| `tests/` | Upstream Plank test suite |

## Credits and licence

Wayplank is a fork of [Plank](https://github.com/ricotz/plank) by Rico
Tzschichholz and contributors, and keeps Plank's full commit history. See
`AUTHORS` and `COPYRIGHT` for the upstream contributors.

Licensed under the GNU General Public License, version 3 or later, as
upstream. See [COPYING](COPYING).
