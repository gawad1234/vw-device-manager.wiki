# ShowSandbox import

Planned the rig in **ShowSandbox**? Bring the whole plan into Device Manager instead of typing it again.

On **Devices**, click **Import ShowSandbox…** and pick the show's `.json` file. ShowSandbox keeps its shows in `~/Library/Application Support/ShowSandbox/shows/` (in the file picker press ⌘⇧G and paste that path).

## What comes in

| From ShowSandbox | Becomes |
|---|---|
| Each device | A **device** named by its ident (SW1, CON1…), or its label if it has none; type = make + model; location = its rack, or its position. Category containing *switch* → a switch. |
| RJ45 / etherCON jacks (or any jack with an IP) | **Ports**, with the IP ShowSandbox assigned |
| VLAN subnets you changed in Show settings | **Subnets**, with their VLAN tags |
| Each connection | A **cable**, in a bundle named after its loom (*FOH-STAGE LOOM*), or *<rack> INBOARD* for a cable that stays in its rack. Non-network jacks go in the cable notes (*From: OUT 1 · To: IN A*). |
| Each connection | A **[[Patching]] circuit**: cable number, signal, and each end's device, socket, connector, rack and U. A cable drawn backwards (input → output) is turned round so the output is the source. |

## Importing again

Safe to repeat whenever the plan changes. Everything is matched by **name**; an existing row only has its **empty** fields filled. MACs, IPs, notes and pulled / labeled / patched ticks you've entered are never overwritten, and nothing is deleted.

Circuits are **add-only**: a ShowSandbox import never changes or removes circuits that came from the drawing's circuit report, or their checkmarks. Once the drawing exists, its report is the authority.

## With the Vectorworks drawing

Name the ConnectCAD devices like the ShowSandbox idents. **Link Selected** ([[Vectorworks sync]]) then adopts the imported devices and ports by name instead of creating duplicates.

## Not carried over (yet)

- IPs on ShowSandbox's built-in default subnets come in without a VLAN, unless the project already has a matching subnet.
- Cable lengths only when set by hand in ShowSandbox (not its estimates); card slot numbers.
