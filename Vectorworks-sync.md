# Vectorworks sync

Device Manager is the **database**; a set of Python scripts run **inside Vectorworks** (Script Palette) to link ConnectCAD devices to rows in the app and push the data onto the drawing.

**Menu commands (v2.14.0+):** *Link Selected* and *Sync to Drawing* can be installed as Vectorworks menu commands (**Tools › Partner Products › Device Manager**; *Third-party* before VW 2027) instead of running from the Script Palette, and the scripts now create the `VWDM Sync` / `VWDM Port` record formats themselves.

The sync is one-directional: the app is the source of truth for the `vwdm_*` fields, and the device *name* is the one field read back from Vectorworks (once, at link time).

**Full setup and workflow** — including the one-time `VWDM Sync` / `VWDM Port` record formats and the link → sync steps — live in the repo:

👉 **[vectorworks-scripts/README.md](https://github.com/gawad1234/vw-device-manager/blob/master/vectorworks-scripts/README.md)**

## Running alongside the app

The project file is a real database, so the app **can stay open** while a sync script runs — they don't overwrite each other, and the app refreshes when the script writes. Keep a project you're actively working on somewhere Dropbox isn't busy re-syncing.

## Project naming

Keep each project's `.vwdm` database **beside its `.vwx` drawing with a matching name** (`Foo.vwx` ↔ `Foo.vwdm`) so the scripts find it automatically from the active drawing's path.
