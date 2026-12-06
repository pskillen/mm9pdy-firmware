# Watch modes

<!-- variant-status:start -->
> **Availability by radio:** NRF, Firmware V0.27, Hardware V1.7: latest release 1.1.1. NRFB, Firmware V0.04, Hardware V1.7: latest release 1.1.1. NRFB, Firmware V0.05, Hardware V1.7: latest release 1.1.0.
<!-- variant-status:end -->

The radio has two sides, A and B. The watch mode decides how many of them you see and hear:

| Mode | You see | You hear | The PTT buttons |
|---|---|---|---|
| **Single** | One channel, with its zone above and frequency below | That channel only | Both transmit on the channel you see |
| **Dual Watch** | Both sides; the one not in use is dimmed, with a crossed-out speaker | The side in use only | Each transmits on its own side, as before |
| **Dual Monitor** | Both sides, with the dual-watch icon at the top | Both sides, in turn | Each transmits on its own side, as before |

Dual Watch and Dual Monitor listen in the same way as the maker's Dual Watch OFF and ON.

This needs a MM9PDY release that lists the watch modes in its notes, on one of the supported radios (see
[the first page](README.md#read-this-first)).

The themed screens were checked on a V0.05 radio with test builds of 1.1.1; on V0.04 and V0.27 radios they are checked in the emulator only.

## Choosing the mode

- **From the menu:** **MENU**, **Radio Set**, then **Watch Mode** (where Dual Watch used to be). The mode in use is
  highlighted. Pick one and press **MENU**; the radio says "Save OK".
- **From Quick Access:** the last row shows the mode in use (**Single watch**, **Dual watch** or **Dual monitor**).
  Press **MENU** on it, pick a mode and press **MENU**: you are back in Quick Access with the new mode shown. **EXIT**
  goes back without changing it. See [quick-access.md](quick-access.md).

The mode is kept when the radio is switched off. The labels are in English when the menu is in Chinese too.

## Theme

The watch screens have six colour themes: **Slate**, **Amber**, **Paper**, **Signal**, **Cards** and **Thread**. A new
radio uses Amber.

**MENU**, then **Theme** (after Zones, before Quick Access). The theme in use is highlighted. Pick one and press
**MENU**; the radio says "Save OK" and the screen changes. **EXIT** leaves the theme as it was. The choice is kept
when the radio is switched off. The names are in English when the menu is in Chinese too.

The theme applies to all three watch modes. Dual Watch dims the inactive side; Dual Monitor shows both sides in full colour. Each side has its zone, channel name, frequency and a small set of receive or transmit steps. In VFO mode its frequency appears in the name box.

## Single watch

- **A/B** switches which side you see. **UP**, **DOWN**, **V/M**, scanning and zones work on it as usual. The zone
  name sits in a band at the top, and the channel name sits in a box under it. A name that fits in the box with a
  small gap at each side appears in larger letters; a longer name uses the normal text size, still inside the box.
- The channel frequency appears under the name. In VFO mode the frequency is the main readout, in the name's box,
  in the theme's text colour on the box's own colour.
- Steps in a well at the bottom show receive strength roughly. On Slate, Amber, Paper and Signal the well is the
  same colour as the screen. Cards and Thread keep a well of their own. While transmitting, two steps show the selected
  power setting: one for low and both for high. Scanning lights the steps in the theme's scan colour.
- Either PTT transmits on the channel you see.
- Only that channel is received.

If you put the maker's firmware back, a radio left in Single shows Dual Watch.
