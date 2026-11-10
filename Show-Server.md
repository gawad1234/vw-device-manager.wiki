# Show Server

Serve the open show over your **local production WiFi** so anyone helping with the build can use it from their own phone or laptop — no install on their end, just a browser.

## Turn it on

**Settings → Show Server:**

1. Toggle the server on.
2. Pick a **port** (default 8787).
3. Set a **crew PIN** and/or a **manager PIN**.
4. Hand out the address (shown with a QR code).

The on/off switch and port are **per-computer** (they say *which machine* is the server); the PINs are saved **with the show** (the project file).

> The first time it starts, your OS asks to **allow incoming connections** — say yes (choose *Private network* on Windows). It's plain HTTP on your trusted production LAN.

## On a phone

The site is a phone app: **Home**, **Receive**, **Devices** and **Patch** tabs along the bottom. **Home → Add to Home Screen** shows how to give it its own icon and full-screen view (no App Store). It still needs the show WiFi; scan device QR codes with the phone's Camera app.

## What crew can do

- **Receiving** — open an order, enter how many of each item actually arrived and any notes; it writes back to the project and the desktop updates live.
- **Paperwork** — the IP schedule and device list.
- **Devices** — a page per device (ports → VLANs, switch mgmt/OOB IPs, notes), each with its own **QR code**. Switch pages include the generated **switch config** with Copy and Download .cfg.
- **Patching** — tick off a device's connections as they're wired (see [[Patching]]).
- **Cable labels** — **🏷 Print label** on a cable on the Patch tab sends that cable's labels (both ends) to **VectorLabel** on the host: Device Manager drops a CSV into VectorLabel's watch folder (`Exports/<show>/`) and its Auto Print picks it up. Set the folder per computer in Settings → Show Server → Cable labels (default `Documents/VectorLabel`); the button only shows when the folder exists.
- **Case labels** — view and print from a browser.
- **Managers** get a printable **QR sheet** — stick a code on each piece of gear; scanning it opens that device's page.

## Access roles

- A **blank crew PIN** leaves the site open to anyone on the WiFi.
- Set a **crew PIN** to lock the site to people you give it to.
- The **manager PIN** gates the admin / QR-sheet tools.
- Crew schedules, rates and contact details are **never** served.

It serves whatever project is currently open in the desktop app, and writes made from phones refresh the desktop in real time.
