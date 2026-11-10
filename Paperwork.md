# Paperwork

**Paperwork** (in the sidebar) lays out every table-style export from templates you control, and lets you build your own. Templates are shared by every show and save as you edit.

![A channel hookup PDF with the company letterhead and logo watermark](https://raw.githubusercontent.com/gawad1234/vw-device-manager/master/docs/images/lighting-paperwork.jpg)

| Area | Built-in templates | Used by |
|---|---|---|
| Cables | Pull sheet, Cable schedule | Cables → Export |
| Devices & network | Device list; IP schedule — switches + IP schedule — devices (printed together) | Devices → Export |
| Cables | Patch sheet (one device) | Patching → Patch sheets |
| Trucking | Truck load sheet (case list) | each load sheet's case table |
| Lighting | Channel hookup, Instrument schedule, Patch, Color schedule, Gobo pull list | exported from Paperwork |

Change a built-in template and its export changes everywhere — PDF, Excel and CSV. **Edit layout…** in each Export menu jumps to its template; **Reset to default** puts it back.

## Editing a template

- **Columns:** **+ Column**, then click a heading to choose what it shows (any field of that template's rows — for cases, any case field such as Weight — or a blank write-in column), rename it, move it or remove it.
- **Drag any column edge** — in the heading or anywhere down the table — to resize. The PDF keeps the proportions; Excel gets the widths.
- **Rows:** one per row, or **Count** (one row per combination, e.g. color + type, with how many).
- **Section by** any field (a bundle with its color and route, a device category, a hanging position), up to three sort levels.
- **Merge repeats** in the first N columns — how the IP schedule shows each device once beside its ports.
- Portrait/landscape and text size. Colors, stripes and lines come from **Settings → Table style**.

## Header

**Settings → Paperwork header** sets what prints at the top of every PDF and where: company logo, company name, show name, document title, a line of your own (e.g. the production office number), the date printed and the show logo can each go **left**, **center**, **right** or be **hidden**, plus the logo height, a line under the header and a **Company logo watermark** (your company logo large and faint behind every page of every PDF). A live preview uses the open show's names and logos. One layout for all shows; **Reset** puts back the standard look. (The Equipment-list order layout keeps its own title band.)

## Your own templates

**+ New template for…** starts one from cables, devices, switch ports, device ports (IPs), cases on trucks or lighting fixtures. Export it from the Paperwork page as PDF, Excel or CSV.

Not templated: cable labels, projector setup sheets (not tables), and pull orders / receiving checklists, which keep their own **export formats** on the Orders page.

More in the [User Guide → Paperwork](https://github.com/gawad1234/vw-device-manager/blob/master/docs/USER-GUIDE.md#paperwork).
