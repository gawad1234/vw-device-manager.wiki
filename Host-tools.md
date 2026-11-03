# Host tools — VLAN Manager

A small **GUI for managing a Hyper-V host's VLAN adapters** — see the VLANs that are there, add/edit/remove them, and apply the changes live. It's a friendly front-end to the same setup logic the **Configs** tab generates.

> Windows only. Needs Windows 10/11 **Pro / Enterprise / Education** with Hyper-V enabled, and administrator rights. Runs on built-in Windows PowerShell — no install.

**Get it from the app:** in Device Manager open **Networking → Configs** and click **Save VLAN Manager…** — it writes a `VLAN Manager` folder with both files. Copy that folder to the Windows host. (The same files are in the repo's **[`host-tools/`](https://github.com/gawad1234/vw-device-manager/tree/master/host-tools)** folder.) Keep the two files together:

| File | What it is |
|---|---|
| `VlanManager.ps1` | The GUI — the one you run. |
| `Apply-VlanConfig.ps1` | The engine it calls to make the changes (idempotent, retried). |

## Using it

1. Right-click `VlanManager.ps1` → **Run with PowerShell** (it relaunches as admin).
2. **Read host** — lists the VLAN adapters currently on the host.
3. **Add / Edit / Remove** entries (name, tagged/untagged + VLAN ID, DHCP or static IP).
4. **Preview** the exact changes (dry run), then **Apply** them live.
5. **Teardown** removes the switch + adapters.

## Working with Device Manager

In **Configs**, build your VLAN list (or pull it from the project's subnets) and click **Export JSON…**. In the tool, **Load config…** that file, then Preview and Apply.

Full instructions: **[host-tools/README.md](https://github.com/gawad1234/vw-device-manager/blob/master/host-tools/README.md)**.

> ⚠️ This is a newer, experimental tool — try it on a non-critical machine first, and always **Preview before Apply**.
