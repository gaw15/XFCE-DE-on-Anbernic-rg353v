# XFCE Desktop for Anbernic RG353V

A self-contained installer that turns an **Anbernic RG353V** running **dArkOS / ArkOS
(Debian 13, aarch64)** into a lightweight X11 desktop, with a launch entry directly
in **EmulationStation → Ports**.

Readme: [English](README.md), [Українська](README.ua.md), [Русский](README.ru.md).

The desktop runs on its own systemd unit. EmulationStation holds the DRM master
while it is active, so the session temporarily stops it, starts Xorg on `vt1`, and
starts EmulationStation again when you log out of XFCE.

## Screenshots

| | |
| --- | --- |
| ![XFCE desktop](screenshots/01-desktop.png) | Clean desktop with Terminal, Browser, Volume Control and On-Screen Keyboard launchers |
| ![Terminal and NetSurf](screenshots/02-terminal-netsurf.png) | XFCE Terminal and the NetSurf web browser |
| ![NetSurf and Onboard](screenshots/03-netsurf-onboard.png) | NetSurf with the Onboard virtual keyboard open |

## Features

- XFCE 4.20 desktop at the native **640x480** DSI panel resolution.
- **QJoyPad 4.3** gamepad mapping with two independent stick speeds:
  - left stick — fast cursor (`maxSpeed 12`);
  - right stick — slow, precise cursor (`maxSpeed 3`).
- Mouse buttons swapped on purpose: **L2 / A = right click**, **R2 / B = left click**.
- D-pad as arrow keys, Start/Back as Enter/Esc, X/Y as Space/Esc, L1/R1 as Ctrl/Shift.
- **PulseAudio** started only for the desktop session, with `autospawn = no` so it
  does not leak back into EmulationStation.
- Desktop launchers for:
  - `xfce4-terminal`
  - `onboard` (on-screen keyboard)
  - `pavucontrol` (volume control)
  - `netsurf` (lightweight web browser)
- Proper Xorg `modesetting` configuration (the original file on the device contained
  shell commands instead of a valid Xorg config and caused `no screens found`).
- Idempotent installer with timestamped backups and an `uninstall` mode.

## Installation

Copy the single file to the console and run it:

```bash
scp install.sh ark@172.20.10.2:~/
ssh ark@172.20.10.2
bash install.sh
```

The script re-executes itself with `sudo` and installs any missing packages via
`apt` (network connection required on first run).

## Usage

Open **EmulationStation → Ports → XFCE Desktop**.

To return to EmulationStation, use the XFCE menu → **Log Out**. The session helper
stops QJoyPad and PulseAudio, kills Xorg, and restarts EmulationStation
automatically. QJoyPad shows a small floating gamepad icon; it can be used to
change the layout or quit the mapper.

## Controls

| Input | Action |
| --- | --- |
| Left stick | Mouse cursor, fast |
| Right stick | Mouse cursor, slow |
| L2 / A | Right mouse button |
| R2 / B | Left mouse button |
| D-pad | Arrow keys |
| Start / Back | Enter / Esc |
| X / Y | Space / Esc |
| L1 / R1 | Ctrl / Shift |

The stick speeds are configured in `~/.qjoypad3/XFCE.lyt` via the `maxSpeed`
values. Higher values move the cursor faster. Restart XFCE after editing.

## Maintenance

```bash
bash install.sh check      # verify installed files and entries
bash install.sh uninstall  # remove the port and restore the Xorg config
```

Logs: `~/.local/share/xfce-desktop.log`, `~/.local/share/Xorg.0.log`,
`~/.local/share/qjoypad.log`.

## Notes

- Only one desktop session should run at a time.
- The floating QJoyPad icon is intentional — XFCE's default panel has no system
  tray, so `--notray` is used.
- Tested on dArkOS with kernel 5.10 and the `retrogame_joypad` input device
  (2 analog sticks, 17 buttons).
