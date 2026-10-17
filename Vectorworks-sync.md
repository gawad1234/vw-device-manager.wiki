# Vectorworks sync

Device Manager is the **database**; a set of Python scripts run **inside Vectorworks** (Script Palette) to link ConnectCAD devices to rows in the app and push the data onto the drawing.

The sync is one-directional: the app is the source of truth for the `vwdm_*` fields, and the device *name* is the one field read back from Vectorworks (once, at link time).

**Full setup and workflow** — including the one-time `VWDM Sync` / `VWDM Port` record formats and the link → sync steps — live in the repo:

👉 **[vectorworks-scripts/README.md](https://github.com/gawad1234/vw-device-manager/blob/master/vectorworks-scripts/README.md)**

## The golden rule

> ⚠️ **Never run the app and a sync script at the same time** on the same project. Close one before starting the other, or they can clobber each other's writes.

## Project naming

Keep each project's `.vwdm` database **beside its `.vwx` drawing with a matching name** (`Foo.vwx` ↔ `Foo.vwdm`) so the scripts find it automatically from the active drawing's path.
