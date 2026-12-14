# Program and Show modes

A **Prep / Program / Show** filter at the top of the sidebar picks which pages you see. **Prep** lists everything you need to build the show. **Program** is for the lighting desk, and **Show** is for running live. The app remembers your choice.

## Program

- **Timecode** *(beta)* — for an ETC Eos console. Drop in a song, see its waveform and place a flag where each cue goes. Playing the song in the app fires each cue on the console over OSC (TCP 3032), and each flag's timecode is sent to the console. **+ Create cue** makes an empty cue on the console, with an optional name. The app then reads the cue list back to check the timecode took. Type a timecode into the clock to jump there, or into a flag's row to move it (undoable, and the console follows). **+ Add note** places a note flag that's never sent to the console. The **Scene** column sets a cue's Scene on the console. Pinch to zoom on a trackpad; the waveform stays in view while you scroll the cue table, and the page keeps its song, zoom and undo when you switch pages. *Create cue hasn't been tested end to end on a real console yet.*
- **Fixtures** and **Universes** — see [[Lighting]].
- **sACN** *(new in 2.17)* — a listen-only monitor for the lighting network:
  - **Sources**: every system sending sACN, with its name, its IP, the device from Devices that has that IP, and the universes it's sending and announcing (sACN universe discovery).
  - **Universes**: a list on the left with each universe, who's sending it and how many channels are up. Universes nobody is sending show as *silent*. Click one to see its sources (priority, packets per second, which one is *in control*) and a live grid of all 512 channel levels, in % or 0–255.
  - **Network adapter**: choose which network connection to listen on, or all of them.
  - It automatically listens to every universe patched in the show and any universe a console announces. Type other universes in yourself, e.g. `1-8, 20`. It never sends anything.

## Show

- **Status** — pings every device about every 30 seconds so you can see what's missing.
- **Devices**, **Configs** and **Patching** — the same pages as in Prep.

See the [User Guide](https://github.com/gawad1234/vw-device-manager/blob/master/docs/USER-GUIDE.md#the-sidebar-and-modes) for details.
