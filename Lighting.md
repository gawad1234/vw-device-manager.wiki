# Lighting

*(beta)* Track a lighting rig the way Lightwright does — fixtures, channels, DMX addresses, colors, gobos and universes — and keep it in **live two-way sync with Vectorworks Spotlight**.

![Fixtures synced live with Vectorworks Spotlight](https://raw.githubusercontent.com/gawad1234/vw-device-manager/master/docs/images/lighting.jpg)

## Live sync with Vectorworks

Device Manager stands in for **Lightwright** on the data exchange file Vectorworks keeps beside the drawing (`MyShow.vwx` → `MyShow.xml`). No scripts.

1. Vectorworks: **Spotlight preferences → Lightwright** — turn on the data exchange and tick the fields to share. Tick **Fixture Mode** and **DMX Footprint** too, so each fixture's mode and real channel count come across.
2. Keep the show's project beside the drawing with the same name (`MyShow.vwdm`), or use **Choose file…** to point at another exchange file.
3. **Lighting → Fixtures** → tick **Live sync with Vectorworks**.

When the drawing opens, Vectorworks sends the whole rig (allow a few minutes). After that, edits in Vectorworks arrive in the app on their own, and edits in the app reach the drawing within a minute or two — the sync bar shows **waiting for Vectorworks** until it has.

- **The drawing decides which fixtures exist** — add and delete fixtures in Vectorworks.
- Notes stay in Device Manager; every other field goes to the drawing. The **mode** comes from Vectorworks when the drawing sends it (greyed out, *from Vectorworks*); otherwise it's set in the app.
- Accessories drawn as lighting devices (template holders — *Static Accessory* in Vectorworks) aren't counted as fixtures, listed on Universes or printed in lighting paperwork. They still sync.
- Sync runs on the computer that has the show open; computers that [[Sharing a show|join the show]] see the fixtures read-only.
- Don't run real Lightwright on the same drawing at the same time.

## Fixtures

The rig grouped by position (or **Sort by channel** for a channel hookup), with unit, type, mode, purpose, channel, universe/address (`1/101`), color, gobo, dimmer and notes. Click a fixture to edit it.

## Patch checks

The **To check** list flags overlapping addresses in a universe, fixtures that run past 512, a channel with no address (or the reverse), fixture types with no known footprint, and universes not linked to a DMX node. Several fixtures on one channel is normal and isn't flagged. A fixture's **DMX Footprint** from Vectorworks wins over the Fixture types library.

![Overlapping addresses flagged on the fixture list](https://raw.githubusercontent.com/gawad1234/vw-device-manager/master/docs/images/patch-checks.jpg)

## Universes

One card per universe: addresses used out of 512, a **grid of all 512 addresses** that fills with each fixture in its own color (its first address shows its channel; overlaps are striped red, hover for who's on an address), the fixture list with address ranges, and a picker for the **DMX node** (any device from Devices) and its port.

![The 512-address grid for a universe](https://raw.githubusercontent.com/gawad1234/vw-device-manager/master/docs/images/universes.jpg)

## Fixture types

Each instrument type's **modes** and **footprint** (DMX addresses per mode), shared by every show. The overlap check uses these; an unknown footprint counts as 1 and is flagged.

## Paperwork

Lighting reports — channel hookup, instrument schedule, patch, color and gobo pull lists — are templates on the **[[Paperwork]]** page.

More in the [User Guide → Lighting](https://github.com/gawad1234/vw-device-manager/blob/master/docs/USER-GUIDE.md#lighting).
