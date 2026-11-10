# Patching

Track the patching of cables on devices by importing a Vectorworks **ConnectCAD circuit report**.

## Import

In Vectorworks/ConnectCAD, export an **All Layers Circuit Report** to CSV. On the **Patching** tab, click **Import circuit report…** and pick the file. Each row becomes a **circuit** — a run from a source device/socket to a destination device/socket, with its signal type, cable number, connector, and rack/U/slot.

**Re-importing** re-syncs from the drawing and **keeps your checkmarks**: it adds new circuits, updates existing ones, and removes circuits that are no longer in the report (the drawing is the source of truth for which circuits exist). If the file you pick has no circuits in it (the wrong file), nothing is removed. Patch status lives only in the app — nothing is written back to Vectorworks.

**From ShowSandbox:** the [[ShowSandbox import]] also creates circuits, one per connection. It only *adds* circuits that aren't there yet — it never changes or removes circuits from the drawing's report, or their checkmarks.

## Per-end tracking

Patching is tracked for **each end separately**:

- Check **From ✓** or **To ✓** to mark *that end* patched — so a run that's only plugged in on one side shows as "one end only."
- Check **Tested** to confirm the signal end-to-end. Marking tested **flips both ends to patched** (you can't test an unpatched run).
- **Un-patching** either end automatically clears **Tested**.

Each circuit also has a free-text **note**.

## Two views

- **Patching tab** — the whole-show list. Filter by device / rack / signal / status, group by rack, device, or signal, and watch the live totals (fully patched, one-end-only, tested).
- **Devices tab** — each device's **Connections** tab shows its own circuits, with this-end checkboxes and a badge for whether the far end is done.

## Patch sheets

Paper for anyone patching without the app. On the **Patching** tab click **Patch sheets…**, tick the devices (search, **Select all**) and choose **PDF**, **Excel** or **CSV**. Each device gets its own page (or Excel sheet): its **Inputs**, then its **Outputs**, each line reading source → destination, e.g. `MEDIA-01 › OUT 1` → `MTX-1 › IN 1` on a video matrix's sheet, with the signal, cable number and a Patched box to tick.

A device's **Connections** tab has **Print patch sheet** for that one device. **Edit layout…** opens the *Patch sheet* template in [[Paperwork]] to change the columns.

## From a phone

With the [[Show Server]] running, crew can patch from their phones — open a device (or scan its QR code) and tick off its connections as they wire them.

> Circuits link to app devices by **name**. Endpoints that aren't app devices (patch panels, projectors, KVM units, power) still show by their report name.
