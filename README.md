# DTX700 kit builder

An open-source editor and sample loader for Yamaha's DTX700 drum module, in one web page.

- `app.html` is the whole tool. Open it in Chrome or Edge on a computer with the drums plugged into USB.
- `changes.json` holds ready-made settings the page offers to put on the drums.

What it does:

- Edits kits live over USB, with a slider for each pad, layers, tuning and pad response.
- Loads your own multi-layer samples through a USB stick.
- Copies a kit from drum software you own: it writes a MIDI file, you record it, and it cuts the recording into pads. Everything stays on your computer. Check your software's licence first.

The hosted page loads `app.html` from this branch. This branch is separate from SURF and shares no code with it.
