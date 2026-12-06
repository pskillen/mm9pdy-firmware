---
version: 1.1.1
channel: final
stock: v0.04 (NRFB)
base: nrfb-v0.04
published: 2026-12-06
summary: MM9PDY 1.1.1 for the UV-5R Mini, hardware V1.7, NRF with firmware V0.27, or NRFB with firmware V0.04 or V0.05 (the Mini 5). A new Single watch screen and six colour themes for all three watch modes, chosen from a new Theme menu item.
verify: After the radio restarts, Menu > Radio Info shows "MM9PDY mod" then "v0.27-NRF-1.1.1" (on a V0.04 radio, "v0.04-NRFB-1.1.1"; on a V0.05 radio, "v0.05-NRFB-1.1.1").
---

There are three files. `v0.27-NRF-1.1.1` is for radios that show `5RMINI NRF` on the hold-8 power-on screen and `Firmware:V0.27` and `Hardware:V1.7` in Radio Info. `v0.04-NRFB-1.1.1` is for radios that show `5RMINI NRFB`, `Firmware:V0.04` and `Hardware:V1.7`. `v0.05-NRFB-1.1.1` is for radios that show `5RMINI NRFB`, `Firmware:V0.05` and `Hardware:V1.7`, sold as the Mini 5. All three files do the same things. Install with Codeplug Studio 2.24.0 or later; earlier versions take a V0.05 radio for a V0.04 one.

**What's new**

- **A new Single watch screen:** the zone sits in a band at the top, the channel name in a box under it in large letters (a long name uses the normal size, still inside the box), and the frequency below. In VFO mode the frequency is the main readout, in the name's box. A small set of steps at the bottom shows receive strength roughly, and while transmitting shows the power setting: one step for low, two for high.
- **Six colour themes:** Slate, Amber, Paper, Signal, Cards and Thread. Choose one from **Theme** in the menu, after Zones and before Quick Access. A new radio uses Amber, and the choice is kept when the radio is switched off.
- **Themed Dual Watch and Dual Monitor:** both sides use the theme too, each with its zone, name, frequency and steps. Dual Watch dims the side not in use; Dual Monitor shows both in full colour.
- Nothing else changes: zones, scanning, the centre button, Quick Access and the PTT buttons work as in 1.1.0.

**How far it has been checked:** everything passes in an emulator, on all three firmware versions. On a radio, test builds with the same features were installed on a V0.05 radio with the project's own bench tool, not Codeplug Studio, and the new screens and themes were used, including transmitting in VFO and channel mode on both sides. Not checked on a V0.04 or V0.27 radio with this release, and not checked on a radio: installing with Codeplug Studio, back to stock and recovery.

**Checking it worked:** after the radio restarts, Menu > Radio Info shows `MM9PDY mod` then `v0.27-NRF-1.1.1` (on a V0.04 radio, `v0.04-NRFB-1.1.1`; on a V0.05 radio, `v0.05-NRFB-1.1.1`). The Firmware and Hardware rows are unchanged.

**Going back to stock:** use **Back to stock** in Codeplug Studio's firmware flasher, with the to-stock file published with this release and your stock firmware file. It is meant for emergencies. If you put the maker's firmware back, a radio left in Single watch shows Dual Watch.

**Stock firmware file for V0.05 radios:** `stock-nrfb-v0.05.ufw`. Baofeng does not publish it; the install page links an unofficial copy shared by a third party. Keep it: you will need it to install this release and to go back to stock.
