# Sharing a show

*(beta, v2.7.0 — view-only for now)*

Several computers can look at the same show at once over the show network. One computer — the **host**, usually the Vectorworks machine — keeps the `.vwdm` file; the others **join** it through the host's [[Show Server]].

![Join a show: shows on this network are listed](https://raw.githubusercontent.com/gawad1234/vw-device-manager/master/docs/images/join-show.jpg)

## Set up the host
1. Open the show on the computer that has the `.vwdm` (don't move it to a shared folder or NAS — SQLite isn't safe there).
2. **Settings → Show Server**: turn it on and set a **manager PIN**. Joining is refused until a manager PIN is set, because joined computers can read the crew directory.
3. That's it — the host now announces the show on the local network. (Its address, e.g. `192.168.1.20:8787`, is shown there too, in case another computer can't see the announcement.)

## Join from another computer
1. Install the **same version** of Device Manager.
2. Top-left project menu → **Join a show on the network…**. Shows on the network appear under **On this network** (v2.14.0+) — click one, enter the manager PIN → **Join**. Not listed? Type the host's address instead.
3. The project button reads **"Show · on HOST"** and a blue strip says you're viewing a shared show.

Changes on the host — and Vectorworks script syncs — show up within a few seconds (1.5 s with the window in front, about 4.5 s behind other windows). **Leave** goes back to your own project.

## What a joined computer can't do yet
- Save changes (refused with a message) — editing from several computers is the next step.
- Exports, printing, install kits, circuit import — do those on the host.

## If something goes wrong
- **The show isn't listed** — discovery is a broadcast on UDP port 8786, so it doesn't cross VLANs/routers and some guest or venue Wi-Fi blocks it. Allow the app through the firewall when asked (*Private networks* on Windows), or type the address.
- **"Set a Manager PIN on the host"** — set one under Settings → Show Server on the host.
- **"That isn't the host's Manager PIN"** — check the PIN.
- **Version message** — update both computers to the same version.
- **"Couldn't reach …"** — check the address, that the Show Server is on, and that both computers are on the same network. The first time, Windows may ask to allow the app through the firewall (choose *Private networks*), and macOS may ask to allow local network access — say yes.
- **Amber strip "Can't reach HOST — retrying"** — the host went to sleep or left the network; it reconnects by itself.

See also the [User Guide section](https://github.com/gawad1234/vw-device-manager/blob/master/docs/USER-GUIDE.md#sharing-a-show-with-other-computers).
