# XFCE Desktop for Anbernic RG353V (dArkOS / ArkOS)

Self-contained installer for a lightweight XFCE desktop on the **Anbernic RG353V**
(Debian 13, aarch64). It adds a **launch script in the Ports folder**, so the
desktop can be started straight from EmulationStation.

Other languages: [Українська](README.ua.md), [Русский](README.ru.md).
GitHub description: [GITHUB_DESCRIPTION.md](GITHUB_DESCRIPTION.md).

## Contents

- `install.sh` — the only file you need. All configs, scripts, layouts, icons and
  desktop shortcuts are embedded inside it (base64).
- `screenshots/` — screenshots of the resulting desktop.

## Installation

Copy the installer to the console and run it:

```bash
scp install.sh ark@172.20.10.2:~/
ssh ark@172.20.10.2
bash install.sh
```

The script re-executes itself with `sudo` and installs missing packages via `apt`
(network access is required on first run).

What it does:

1. Checks for `xfce4`, `xfce4-terminal`, `xorg`, `xinit`, `dbus-run-session`,
   `python3`, `qjoypad`, `onboard`, `pulseaudio`, `pavucontrol`, `netsurf-gtk`.
2. Creates timestamped backups (`*.bak.<date>`) of every file it touches. Backup
   files on the desktop are hidden so they do not appear as icons.
3. Writes a valid `/etc/X11/xorg.conf.d/20-modesetting.conf`. The original file
   on the device contained shell commands instead of an Xorg config, which made
   Xorg fail with `no screens found`.
4. Installs:
   - `/usr/local/bin/xfce-desktop-session.sh` — the XFCE session helper;
   - `/etc/systemd/system/xfce-desktop.service` — a systemd unit, so the session
     is not killed when EmulationStation is stopped;
   - **`/roms/ports/XFCE.sh` — the Ports launch script**;
   - `/roms/ports/images/XFCE-image.png` — its icon;
   - an `XFCE Desktop` entry in `/roms/ports/gamelist.xml` (existing entries are
     preserved);
   - the QJoyPad layout `~/.qjoypad3/XFCE.lyt`;
   - desktop shortcuts `Terminal.desktop`, `Keyboard.desktop`, `Volume.desktop`,
     `Browser.desktop`;
   - `~/.config/pulse/client.conf` with `autospawn = no`.
5. Runs `systemctl daemon-reload`.

## Ports launcher

After installation the following launch script is present:

```bash
/roms/ports/XFCE.sh
```

It is registered in `/roms/ports/gamelist.xml` as **XFCE Desktop**, so it shows up
in **EmulationStation → Ports**. The script simply starts the
`xfce-desktop.service` systemd unit and exits; the actual session runs outside
EmulationStation's service group.

## Usage

Open **EmulationStation → Ports → XFCE Desktop**.

EmulationStation must be stopped because it holds the DRM master (`/dev/dri/card0`).
When you log out of XFCE (menu → **Log Out**), the helper stops QJoyPad and
PulseAudio, kills Xorg and starts EmulationStation again.

Screen resolution is 640x480 — the mode reported by the built-in DSI panel.

## Gamepad controls (QJoyPad 4.3)

Both sticks move the mouse cursor, at different speeds:

| Input | Action |
| --- | --- |
| Left stick | cursor, **fast** (`maxSpeed 12`) |
| Right stick | cursor, **slow** (`maxSpeed 3`) |
| L2 / A | **right** mouse button |
| R2 / B | **left** mouse button |
| D-pad | arrow keys |
| Start / Back | Enter / Esc |
| X / Y | Space / Esc |
| L1 / R1 | Ctrl / Shift |

Mouse buttons are swapped intentionally: L2/A = right click, R2/B = left click.
Stick speed is set by `maxSpeed` in `~/.qjoypad3/XFCE.lyt` (higher = faster).
Restart XFCE after editing.

Desktop shortcuts: **Terminal** (`xfce4-terminal`), **On-Screen Keyboard**
(`onboard`), **Volume Control** (`pavucontrol`) and **Web Browser** (`netsurf`).
QJoyPad displays a small floating gamepad icon; it can be used to change the
layout or quit the mapper.

## Check and uninstall

```bash
bash install.sh check      # show OK / Missing for every installed item
bash install.sh uninstall  # remove the port and restore the Xorg config
```

Re-running `bash install.sh` is safe: the gamelist entry is updated, not
duplicated, and old files are saved as `*.bak.<date>`.

## Logs

- `~/.local/share/xfce-desktop.log` — session start/stop
- `~/.local/share/Xorg.0.log` — X server log
- `~/.local/share/qjoypad.log` — QJoyPad log

## Notes

- Only one desktop session should run at a time.
- QJoyPad's floating icon is intentional: XFCE's default panel has no system
  tray, so `--notray` is used.
- Paths can be overridden for other firmwares:

```bash
TARGET_USER=ark PORTS_DIR=/roms/ports bash install.sh
```
