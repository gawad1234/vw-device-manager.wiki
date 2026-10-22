# Projectors (Panasonic)

**Devices → Projectors** helps set up **Panasonic PT-RZ / PT-RQ** laser projectors. *Beta — the commands haven't been tested on a real projector yet.*

## Set one up

1. **+ Add projector…** and pick the device; choose its **Model**.
2. Tick the settings you want changed and pick values:
   - **Network Settings** — projector name, projector ID
   - **Signal Settings** — input, startup input, backup input, auto switch, startup logo, back color
   - **Installation & Lens** — projection method, lens model, position in the array, lens-memory names
   - **Light Settings** — operating mode, light output, standby mode, brightness control
   - **Picture**, **Shutter** and **Edge Blending** settings
3. **Save command list…** writes a CSV for Panasonic's free **Multi Monitoring & Control Software** — load it with *Create command list → Read file* and send it to the projector.

✋ marks settings Panasonic has **no command** for: the **IP address, subnet, gateway and projector name** are set at the projector menu or with Panasonic's *Projector Network Setup Software*.

## Setup sheet

**Projectors → Export ▾ → Projector setup sheet** (PDF / Excel / CSV): **one page per projector** — model and name on top, a **Network Settings** table (IP address, subnet, router, projector ID, from the device's ports), then a table for each other section you used. Excel gives each projector its own worksheet.

> Commands come from Panasonic's PT-RQ32K / RQ22K / RQ13K-family command list; not every option exists on every model. Try a command list on one projector before a show.
