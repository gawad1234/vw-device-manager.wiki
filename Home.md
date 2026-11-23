# Device Manager

**A desktop control app for AV / broadcast show production.** Track every network device, VLAN, cable and shop order for a Vectorworks ConnectCAD show, patch the whole rig end-to-end from the drawing's circuit report, set up projectors and show computers, schedule crew and trucks, and serve the show over the local WiFi so the crew can work from their phones.

> ⚡ Built for the show floor — lighting, video, and audio, on one console.

- **Download:** [latest release »](https://github.com/gawad1234/vw-device-manager/releases/latest)
- **Report a bug / idea:** [open an issue »](https://github.com/gawad1234/vw-device-manager/issues/new)

---

## Install

Grab the installer for your machine from the [Releases page](https://github.com/gawad1234/vw-device-manager/releases/latest). The app is unsigned (free beta), so your OS warns you the first time — this is expected:

- **macOS (Apple Silicon):** open the `.dmg`, drag **Device Manager** to Applications, then **right-click → Open**. If it says *"damaged,"* run once in Terminal:
  ```bash
  xattr -dr com.apple.quarantine "/Applications/Device Manager.app"
  ```
  then right-click → Open.
- **Windows (x64):** run the `-setup.exe`; on the SmartScreen prompt click **More info → Run anyway**.

Updates are automatic from the GitHub releases feed (**Settings → Updates**).

---

## Projects

Everything lives in **projects** — one `.vwdm` file per show (a plain SQLite database). Keep each project **beside its `.vwx` drawing with a matching name** (`Gala.vwx` ↔ `Gala.vwdm`) so the Vectorworks sync scripts find it automatically. Use the project menu (top-left) for **New / Open / Recent / Save a Copy As**. Projects travel between your computers over Dropbox.

> Don't edit the same project on two machines at once. The app *can* stay open while a Vectorworks sync script runs — it refreshes when the script writes.

---

## What it does (by tab)

| Tab | What it's for |
|---|---|
| **Devices** | Every device, its ports, IPs, VLANs, MAC, type and location (Details / Ports / Connections tabs). Switches get management/OOB IPs, VLAN-only ports, LAGs and a generated NETGEAR config. Warns on duplicate IPs and IPs outside their subnet. **IP sheet** edits every IP and VLAN like a spreadsheet. **Import ShowSandbox…** brings in a show planned in ShowSandbox. **Provisioning checklists** print a setup sheet per device with only the steps that apply to it. |
| **Network → Projectors** | Panasonic PT-RZ / PT-RQ setup — command list for Multi Monitoring & Control + a setup sheet per projector. *(beta)* See **[[Projectors]]**. |
| **Network → Wallpapers** | Branded desktop wallpapers per show computer. |
| **Network → Software** | Windows installer library → a USB install kit per computer with a one-click silent `Install.bat`. *(beta)* See **[[Software kits]]**. |
| **Network → Subnets** | Your networks/VLANs (name, CIDR, VLAN tag, gateway). |
| **Network → Configs** | Generate a Hyper-V VLAN trunk — a ready-to-run PowerShell script, or JSON for the standalone **VLAN Manager** host tool, which **Save VLAN Manager…** writes to a folder for you. |
| **Schedule → Crew** | Crew directory, per-show date grid (working/off, call times, phases), day-rate or hourly + OT costs. *(beta)* See **[[Schedule]]**. |
| **Schedule → Trucking** | Trucks and trips (addresses, dock slots, on-arrival contact, cases on board) + printable **truck load sheets**. *(beta)* See **[[Schedule]]**. |
| **Cables → Loom labels** | Import a sticker sheet template (Word / PDF), design the sticker, print one for each end of every cable in a loom. See **[[Loom labels]]**. |
| **Cables** | Cable bundles + individual cables (type, color, length, endpoints, pulled/labeled). Export pull sheets, schedules, and cable labels. |
| **Lighting** | Fixtures, universes and fixture types, Lightwright-style, with **live two-way sync with Vectorworks Spotlight**, patch checks (overlaps, past 512, unlinked universes), and a 512-address grid per universe. *(beta)* See **[[Lighting]]**. |
| **Program → Timecode** | Place Eos cues on a song's waveform; playing it fires them on the console over OSC. *(beta)* See **[[Program and Show]]**. |
| **Program → sACN** | Listen to the lighting network: who's sending which universes, and live 512-channel levels. Choose the network adapter. See **[[Program and Show]]**. |
| **Show → Status** | Pings every device every 30 s so you can see what's missing. |
| **Paperwork** | Every table-style export (pull sheet, IP schedule, device list, patch sheet, load sheet, lighting reports) laid out by templates you control — your columns, drag to resize — plus your own templates. See **[[Paperwork]]**. |
| **Patching** | Import a ConnectCAD **circuit report** (or start from a ShowSandbox show) and track patching **per end** (From ✓ / To ✓) plus **Tested**, for the whole show or per device, and print a **patch sheet** per device. |
| **Orders** | Shop orders with equipment + cables, tracking ordered vs. received, with pull-order and receiving-checklist exports (customizable formats: columns, header text, drag-to-resize widths, text size, and a ready-made **Equipment list** layout with Old/New qty and Balance). |
| **Packing → Case labels** | Design reusable case-label templates (freeform canvas, show name + logo) and print two-up on Uline S-19323 sheets. |
| **Packing → Cases** | A packing manager: list what's in each case and print labels from a template. |
| **Settings** | Company + show branding, the **paperwork header** and **table style** for every export, the shared libraries, auto-add kits, the switch-config template, updates, and the **Show Server** — which also lets other computers **join** the show. See **[[Sharing a show]]**. |

See **[[Features]]** for the details on each.

---

## Big features

- **[[Lighting]]** — the lighting rig synced live with Vectorworks Spotlight (standing in for Lightwright), universes linked to DMX nodes, overlap checks.
- **[[Program and Show]]** — Prep / Program / Show modes, Eos Timecode, the sACN monitor and Show status.
- **[[Patching]]** — import the drawing's circuit report; check off patching end-to-end as you wire the show.
- **[[ShowSandbox import]]** — bring a show planned in ShowSandbox in: devices, ports and IPs, cables, patching circuits.
- **[[Show Server]]** — serve the open show over the production WiFi; crew receive gear and patch from their phones (QR codes on equipment).
- **[[Vectorworks sync]]** — link ConnectCAD devices to the app and push data onto the drawing.
- **[[Host tools]]** — a standalone Windows **VLAN Manager** GUI for Hyper-V hosts.
- **[[Projectors]]** — Panasonic projector configs and setup sheets.
- **[[Software kits]]** — one-click silent installs for show computers.
- **[[Schedule]]** — crew calendar with costs, trucking and load sheets.
- **[[Loom labels]]** — cable stickers on manufacturer sticker sheets.
- **[[Sharing a show]]** — other computers join the show open on the host and see it live (beta, view-only).

---

## Documentation

The full guides live in the repo and are the source of truth:

- [Quick Start](https://github.com/gawad1234/vw-device-manager/blob/master/docs/QUICK-START.md)
- [User Guide](https://github.com/gawad1234/vw-device-manager/blob/master/docs/USER-GUIDE.md)
- [Vectorworks sync](https://github.com/gawad1234/vw-device-manager/blob/master/vectorworks-scripts/README.md)
- [Host tools (VLAN Manager)](https://github.com/gawad1234/vw-device-manager/blob/master/host-tools/README.md)
- [Privacy Policy](https://github.com/gawad1234/vw-device-manager/blob/master/docs/PRIVACY.md)
- [Terms of Service](https://github.com/gawad1234/vw-device-manager/blob/master/docs/TERMS.md)

---

## Troubleshooting

- **macOS "damaged and can't be opened"** — unsigned + quarantined. Run the `xattr -dr com.apple.quarantine …` command above, then right-click → Open.
- **Windows SmartScreen blocks the installer** — **More info → Run anyway** (expected for an unsigned beta).
- **Changes not showing on my other computer** — let Dropbox finish syncing and make the project folder **available offline**; never open the same project on two machines at once.
- **An export looks off** — check which **export format** is selected in the Export menu (switch to Default, or edit formats).
- **An install kit says an installer wasn't found** — build kits on the computer where you added the installers (the library remembers their location on that machine).

- **Lighting sync isn't picking anything up** — turn on Lightwright data exchange in Vectorworks' Spotlight preferences and open the drawing; the sync bar on **Lighting → Fixtures** shows the file it's watching.

More in the [User Guide → Troubleshooting](https://github.com/gawad1234/vw-device-manager/blob/master/docs/USER-GUIDE.md#troubleshooting).
