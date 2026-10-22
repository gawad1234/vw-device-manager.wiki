# Software install kits (Windows)

**Devices → Software** builds a USB-ready install kit per show computer: plug it in, double-click **Install.bat**, walk away. *Windows only for now; beta.*

## 1. Build the software library

**Software library…** — add each Windows installer (`.exe` / `.msi`):
- **Browse…** to the installer — the name fills in from the file.
- **Silent install switches** start from a guess (`/qn /norestart` for an .msi, `/S` for an .exe). The **Presets** menu has MSI, Inno Setup, NSIS, InstallShield and generic `/quiet`.

The library is shared by every show.

## 2. Tick software per computer

**+ Add computer…**, then tick what that machine needs.

## 3. Build the kit

**Build install kit…** → pick a folder (e.g. a USB stick). You get `<Computer> Setup/`:

| File | What it is |
|---|---|
| `installers\` | Just that computer's installers |
| `Install.bat` | **Double-click this** on the computer |
| `Install.ps1` | What it runs: asks for admin once, installs each program silently in order, logs to `install-log.txt` and shows an OK / restart needed / FAILED summary |

## Tips

- Silent switches aren't standard — check each installer on a spare machine before the show. Some programs need a license key or have no silent mode.
- The library remembers **where each installer is on the computer you added it from** — build kits on that machine. If a file is missing, nothing is copied and the app lists what's missing.
