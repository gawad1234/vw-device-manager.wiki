# Device Manager

**A desktop control app for AV / broadcast show production.** Track every network device, VLAN, cable and shop order for a Vectorworks ConnectCAD show, patch the whole rig end-to-end from the drawing's circuit report, and serve the show over the local WiFi so the crew can work from their phones.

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

> Two rules: don't edit the same project on two machines at once, and never run the app and a Vectorworks sync script on the same project at the same time.

---

## What it does (by tab)

| Tab | What it's for |
|---|---|
| **Devices** | Every device, its ports, IPs, VLANs, MAC, type and location. Switches get management/OOB IPs and VLAN-only ports. Warns on duplicate IPs and IPs outside their subnet. |
| **Networking → Subnets** | Your networks/VLANs (name, CIDR, VLAN tag, gateway). |
| **Networking → Configs** | Generate a Hyper-V VLAN trunk — a ready-to-run PowerShell script, or JSON for the standalone **VLAN Manager** host tool. |
| **Cables** | Cable bundles + individual cables (type, color, length, endpoints, pulled/labeled). Export pull sheets, schedules, and cable labels. |
| **Patching** | Import a ConnectCAD **circuit report** and track patching **per end** (From ✓ / To ✓) plus **Tested**, for the whole show or per device. |
| **Orders** | Shop orders with equipment + cables, tracking ordered vs. received, with pull-order and receiving-checklist exports (customizable formats). |
| **Packing → Labels** | Design reusable case-label templates (freeform canvas, show name + logo) and print two-up on Uline S-19323 sheets. |
| **Packing → Cases** | A packing manager: list what's in each case and print labels from a template. |
| **Settings** | Show branding, the shared signal/cable-type library, device categories, updates, and the **Show Server**. |

See **[[Features]]** for the details on each.

---

## Big features

- **[[Patching]]** — import the drawing's circuit report; check off patching end-to-end as you wire the show.
- **[[Show Server]]** — serve the open show over the production WiFi; crew receive gear and patch from their phones (QR codes on equipment).
- **[[Vectorworks sync]]** — link ConnectCAD devices to the app and push data onto the drawing.
- **[[Host tools]]** — a standalone Windows **VLAN Manager** GUI for Hyper-V hosts.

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

More in the [User Guide → Troubleshooting](https://github.com/gawad1234/vw-device-manager/blob/master/docs/USER-GUIDE.md#troubleshooting).
