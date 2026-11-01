# Lighting

*(beta)* Track a lighting rig the way Lightwright does — fixtures, channels, DMX addresses, colors, gobos and universes — and keep it in **live two-way sync with Vectorworks Spotlight**.

## Live sync with Vectorworks

Device Manager stands in for **Lightwright** on the data exchange file Vectorworks keeps beside the drawing (`MyShow.vwx` → `MyShow.xml`). No scripts.

1. Vectorworks: **Spotlight preferences → Lightwright** — turn on the data exchange and tick the fields to share.
2. Keep the show's project beside the drawing with the same name (`MyShow.vwdm`), or use **Choose file…** to point at another exchange file.
3. **Lighting → Fixtures** → tick **Live sync with Vectorworks**.

When the drawing opens, Vectorworks sends the whole rig (allow a few minutes). After that, edits in Vectorworks arrive in the app on their own, and edits in the app reach the drawing within a minute or two — the sync bar shows **waiting for Vectorworks** until it has.

- **The drawing decides which fixtures exist** — add and delete fixtures in Vectorworks.
- Notes and DMX mode stay in Device Manager; every other field goes to the drawing.
- Sync runs on the computer that has the show open; computers that [[Sharing a show|join the show]] see the fixtures read-only.
- Don't run real Lightwright on the same drawing at the same time.

## Fixtures

The rig grouped by position (or **Sort by channel** for a channel hookup), with unit, type, mode, purpose, channel, universe/address (`1/101`), color, gobo, dimmer and notes. Click a fixture to edit it.

## Patch checks

The **To check** list flags overlapping addresses in a universe, fixtures that run past 512, a channel with no address (or the reverse), fixture types with no known footprint, and universes not linked to a DMX node. Several fixtures on one channel is normal and isn't flagged.

## Universes

One card per universe: addresses used out of 512, a **grid of all 512 addresses** that fills with each fixture in its own color (its first address shows its channel; overlaps are striped red, hover for who's on an address), the fixture list with address ranges, and a picker for the **DMX node** (any device from Devices) and its port.

## Fixture types

Each instrument type's **modes** and **footprint** (DMX addresses per mode), shared by every show. The overlap check uses these; an unknown footprint counts as 1 and is flagged.

## Paperwork

Lighting paperwork from templates you design, shared by every show. Starters: **Channel hookup**, **Instrument schedule** (a section per position), **Patch (by address)**, **Color schedule** and **Gobo pull list**.

- **Columns:** **+ Column**, then click a heading to choose what it shows (any fixture field, or a blank write-in column), rename it, move it or remove it. **Drag any column edge** — in the heading or down the table — to resize; the PDF keeps the proportions.
- **Rows:** one per fixture, or **Count** (one row per combination, e.g. color + type, with how many).
- **Section by** any field, two sort levels, portrait/landscape, text size.
- Export **PDF**, **Excel** (with your column widths) or **CSV**. Tables use your **Table style** (Settings).

More in the [User Guide → Lighting](https://github.com/gawad1234/vw-device-manager/blob/master/docs/USER-GUIDE.md#lighting).
