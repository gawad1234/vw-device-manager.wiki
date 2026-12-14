# Features

Device Manager is organized into a left sidebar of systems. Here's what each does.

## Devices
Every piece of networked gear. A device has a name, type, MAC, location, notes, and one or more **ports**. IP + VLAN live on the **port** (not the device):
- **IP address** (validated as you type)
- **Untagged VLAN** (the native network on that jack)
- **Tagged VLANs** (trunked networks)

The device window has **Details / Ports / Connections** tabs.

**Switches:** flag a device as a switch and it gains **Management IP** + **Out-of-band (OOB) IP**; its ports become VLAN-only and show what's patched into them. Ports with the same **LAG** name become one combined interface. A full **NETGEAR M4350 config** per switch is generated from your house template (*Settings → Switch config generator*) and downloadable from the switch's Show Server page. Validation flags **duplicate IPs** and **IPs outside their subnet** automatically.

**IP sheet:** switch Devices from **List** to **IP sheet** to edit every port's IP and VLAN (plus switch Mgmt/OOB IPs) in one spreadsheet — type, use Enter/arrows, or paste a column from Excel. Same duplicate / outside-subnet checks as the device window.

**Import ShowSandbox…** brings in a show planned in ShowSandbox — devices, network ports and IPs, cables and patching circuits — and can be re-run safely. See **[[ShowSandbox import]]**.

**Provisioning checklists** (Devices ⋯ → Provisioning checklists…) print a setup sheet per device with only the steps that apply to it — IPs per port, software, rack position. Edit the steps in Settings → Checklist.

**Exports:** device list and IP schedule (PDF / Excel / CSV).

## Network → Projectors
Panasonic PT-RZ / PT-RQ setup: tick settings, save a command list for Panasonic's Multi Monitoring & Control, print a setup sheet (one page per projector). See **[[Projectors]]**.

## Network → Wallpapers
Branded desktop wallpapers per show computer — show logo, computer name and company logo on the computer's color; one PNG per display or one spanning image.

## Network → Software
A library of Windows installers with silent switches; tick what each computer needs and build a USB kit with a one-click `Install.bat`. See **[[Software kits]]**.

## Network → Subnets
Your networks / VLANs — name, CIDR (e.g. `10.0.20.0/24`), VLAN tag, gateway, notes. These drive the port VLAN assignments, the IP-outside-subnet checks, and the Configs generator.

## Network → Configs
Build a **Hyper-V VLAN trunk** for a Windows host — one untagged adapter plus one per tagged VLAN, each with its own IP. Build the list by hand or pull it from the project's subnets, then:
- **Generate script** — a ready-to-run PowerShell `.ps1`, or
- **Export JSON** — a config file for the standalone [[Host tools|Host tools]] VLAN Manager GUI.
- **Save VLAN Manager…** — writes that GUI (two PowerShell files) to a folder, ready to copy to the host.

## Schedule → Crew
A shared crew directory (kept only in your own files) and a per-show date grid: working / off, call and end times, a phase per day, and day-rate or hourly + overtime costs with show totals. See **[[Schedule]]**.

## Schedule → Trucking
Trucks and trips — addresses, depart/arrive, dock slot, driver, on-arrival contact, status and the packed cases on board — with printable **truck load sheets** for the shop. See **[[Schedule]]**.

## Cables
Cable **bundles** (name, color, from/to, length, notes) each holding **cables** (type, pulled/labeled, endpoints). Export **pull sheets**, **cable schedules**, and **cable labels** (card + wrap-flag styles) in PDF/Excel/CSV.

## Cables → Loom labels
Import a manufacturer sticker template (Word .docx or PDF — OnlineLabels, Avery…), design the sticker in the freeform designer (cable name, this end → other end, type, length, bundle color…), and print one sticker for each end of every cable in the looms you pick — starting on any sticker, with a per-sheet printer nudge and an alignment test page. See **[[Loom labels]]**.

## Lighting
The lighting rig, Lightwright-style: **Fixtures** (position, unit, type, mode, purpose, channel, universe/address, color, gobos, dimmer, circuit, user fields, notes), **Universes** (a 512-address grid per universe, overlaps in red, linked to a DMX node from Devices), **Fixture types** (modes + footprints, shared by every show) and lighting paperwork through **[[Paperwork]]**. **Live two-way sync with Vectorworks Spotlight** through its Lightwright exchange file. *(beta)* See **[[Lighting]]**.

## Program → Timecode and sACN
Timecode places Eos cues on a song's waveform and fires them over OSC. **+ Create cue** can name the new cue, and the app reads the list back to confirm the timecode took. You can type timecodes to jump or move flags, add note flags (never sent to the console), set each cue's Scene, and pinch to zoom. sACN is a listen-only monitor: sources (name, IP, matching device), the universes they send and announce, a universe list, live 512-channel levels, and a network adapter picker. See **[[Program and Show]]**.

## Show → Status
Pings every device about every 30 seconds and shows which ones answer.

## Patching
Import a ConnectCAD **circuit report** (or start from a [[ShowSandbox import]]), check off patching end-to-end, and print a **patch sheet** per device (what feeds each input, where each output goes) for anyone patching without the app. See **[[Patching]]**.

## Orders
Shop orders with equipment + cable line items, tracking **ordered vs. received**. Import a bill of materials from the drawing, paste from Excel, and export **pull orders** and **receiving checklists** (PDF/Excel/CSV) with change-highlighting. Export layout is customizable with saved **format templates** ("order types"): columns, your own header text, widths (type them or drag column edges in a live preview), grouping, sort, orientation, text size and **layout** — *Standard table* or *Equipment list* (title band, a band per category with its headings, row lines, an amber **Balance** pill, notes under the item; **+ Equipment list** adds a ready-made one). An **Old qty** column shows each item's quantity on the previous export. **Auto-add kits** (*Settings → Manage kits*) add companion items automatically — triggers match name, model or manufacturer and support `*` wildcards. Companions follow the item's quantity (up, down, or off when the item is deleted) and also apply on import and paste.

## Packing → Labels
Design reusable **case-label templates** on a freeform canvas (text, boxes, lines, your show name + logo), then print them two-up on **Uline S-19323** sheets.

## Packing → Cases
A **packing manager**: each case has a name, custom fields, and a contents list. Pick a template, check cases, set copies (2 each by default), and print — the template fills in `{Case}`, `{Contents}`, `{Show}` and your fields automatically.

## Paperwork
Every table-style export — pull sheet, cable schedule, device list, IP schedule, patch sheet, the load sheet's case list and the lighting reports — is laid out by a template you can change: pick and rename columns, drag edges to resize, section, sort, count, merge repeats. Changes flow into the normal Export menus, and you can build your own templates from cables, devices, ports, cases or fixtures. See **[[Paperwork]]**.

## Settings
- **Company branding** — your company name + logo as a letterhead on all paperwork (shared across shows).
- **Show branding** — show name + logo stamped on exports and the `{Show}` token.
- **Paperwork header** — where the logos, names, document title, date and a line of your own sit at the top of every PDF (left / center / right / hidden), plus an optional company-logo watermark on every page.
- **Table style** — one look for every Excel and PDF table: font, header colors / size / bold / capitals, alternating row colors, lines and padding, from presets or your own choices.
- **Network signal types** and **Cable types** — the shared library (across all projects).
- **Device categories** and **Manage kits**.
- **Switch config generator** — house base template + admin login for switch configs, plus **monitoring** (syslog servers per show, SNMP community). The admin password and SNMP community stay on each computer and never sync.
- **Shared library** — pick the folder the shared library lives in (e.g. one in Dropbox) so every computer uses the same crew, kits and templates.
- **Updates** — automatic/manual update checks.
- **Show Server** — the LAN web server. See **[[Show Server]]**.
- **Sharing a show** *(beta, view-only)* — other computers running Device Manager join the show open on the host (project menu → *Join a show on the network…* lists the shows it finds — pick one, enter the manager PIN) and see it update live. See **[[Sharing a show]]**.
