# GameBoost for Deepin

A small, reversible gaming performance profile manager for Deepin Linux (Debian-based), packaged for amd64.

## Features

- GTK 3 desktop interface with **Enable Gaming Mode** and **Restore** actions.
- Requests administrator authorization through PolicyKit (`pkexec`).
- Switches CPU scaling governors to `performance` where the kernel exposes it.
- Switches the system power profile to `performance` when `powerprofilesctl` is available.
- Saves previous settings and restores them when Gaming Mode is disabled.
- Does **not** kill processes, stop services, or disable desktop/network/audio components.

## Install

Download `gameboost-deepin_1.0.0_amd64.deb` from this repository and install:

```bash
sudo apt install ./gameboost-deepin_1.0.0_amd64.deb
```

Launch **GameBoost** from the application menu, or run:

```bash
gameboost-deepin
```

## Requirements

- Deepin Linux / Debian-based amd64 system
- Python 3
- GTK 3 Python bindings (`python3-gi`, `gir1.2-gtk-3.0`)
- PolicyKit (`policykit-1`)
- Optional: `power-profiles-daemon` / `powerprofilesctl`

## Source layout

- `src/gameboost-deepin`: GTK 3 desktop application
- `src/gameboostctl`: privileged profile controller
- `dist/gameboost-deepin_1.0.0_amd64.deb`: installable Debian package

## Safety notes

This tool only requests performance settings supported by the running system. Availability and effectiveness depend on kernel drivers, firmware, power-management services, and hardware. Performance mode may increase power consumption, heat, and fan noise. Use **Restore** to return to the settings captured when Gaming Mode was enabled.

## License

MIT
