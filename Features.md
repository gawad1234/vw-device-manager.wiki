# Features

Device Manager is organized into a left sidebar of systems. Here's what each does.

## Devices
Every piece of networked gear. A device has a name, type, MAC, location, notes, and one or more **ports**. IP + VLAN live on the **port** (not the device):
- **IP address** (validated as you type)
- **Untagged VLAN** (the native network on that jack)
- **Tagged VLANs** (trunked networks)

**Switches:** flag a device as a switch and it gains **Management IP** + **Out-of-band (OOB) IP**; its ports become VLAN-only. Validation flags **duplicate IPs** and **IPs outside their subnet** automatically.

## Networking → Subnets
Your networks / VLANs — name, CIDR (e.g. `10.0.20.0/24`), VLAN tag, gateway, notes. These drive the port VLAN assignments, the IP-outside-subnet checks, and the Configs generator.

## Networking → Configs
Build a **Hyper-V VLAN trunk** for a Windows host — one untagged adapter plus one per tagged VLAN, each with its own IP. Build the list by hand or pull it from the project's subnets, then:
- **Generate script** — a ready-to-run PowerShell `.ps1`, or
- **Export JSON** — a config file for the standalone [[Host tools|Host tools]] VLAN Manager GUI.

## Cables
Cable **bundles** (name, color, from/to, length, notes) each holding **cables** (type, pulled/labeled, endpoints). Export **pull sheets**, **cable schedules**, and **cable labels** (card + wrap-flag styles) in PDF/Excel/CSV.

## Patching
Import a ConnectCAD **circuit report** and check off patching end-to-end. See **[[Patching]]**.

## Orders
Shop orders with equipment + cable line items, tracking **ordered vs. received**. Import a bill of materials from the drawing, paste from Excel, and export **pull orders** and **receiving checklists** (PDF/Excel/CSV) with change-highlighting. Export layout is customizable with saved **format templates** ("order types").

## Packing → Labels
Design reusable **case-label templates** on a freeform canvas (text, boxes, lines, your show name + logo), then print them two-up on **Uline S-19323** sheets.

## Packing → Cases
A **packing manager**: each case has a name, custom fields, and a contents list. Pick a template, check cases, set copies, and print — the template fills in `{Case}`, `{Contents}`, `{Show}` and your fields automatically.

## Settings
- **Show branding** — show name + logo stamped on exports and the `{Show}` token.
- **Network signal types** and **Cable types** — the shared library (across all projects).
- **Device categories**.
- **Updates** — automatic/manual update checks.
- **Show Server** — the LAN web server. See **[[Show Server]]**.
