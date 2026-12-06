---
version: 1.1.2
channel: final
stock: v0.04 (NRFB)
base: nrfb-v0.04
published: 2026-12-06
summary: MM9PDY 1.1.2 for the UV-5R Mini, hardware V1.7, NRF with firmware V0.27, or NRFB with firmware V0.04 or V0.05 (the Mini 5). A live receive signal graph, opened from Quick Access.
verify: After the radio restarts, Menu > Radio Info shows "MM9PDY mod" then "v0.27-NRF-1.1.2" (on a V0.04 radio, "v0.04-NRFB-1.1.2"; on a V0.05 radio, "v0.05-NRFB-1.1.2").
---

There are three files. `v0.27-NRF-1.1.2` is for radios that show `5RMINI NRF` on the hold-8 power-on screen and `Firmware:V0.27` and `Hardware:V1.7` in Radio Info. `v0.04-NRFB-1.1.2` is for radios that show `5RMINI NRFB`, `Firmware:V0.04` and `Hardware:V1.7`. `v0.05-NRFB-1.1.2` is for radios that show `5RMINI NRFB`, `Firmware:V0.05` and `Hardware:V1.7`, sold as the Mini 5. All three files do the same things. Install with Codeplug Studio 2.24.0 or later; earlier versions take a V0.05 radio for a V0.04 one.

**What's new**

- **Signal graph:** a new **Signal graph** row in Quick Access opens a live graph of the last ten seconds of receive strength for the selected side, in approximate dBm, drawn in the current colour theme. **UP** pauses and resumes it, **DOWN** clears it and **EXIT** goes back to the watch screen. It stays open while you transmit and marks the transmission on the graph.
- While the graph is open the receiver stays awake and the backlight stays on, so it uses more battery. Power Save and the backlight timeout come back when you leave it.
- Nothing else changes: zones, scanning, the centre button, the watch modes and themes work as in 1.1.1.

**How far it has been checked:** everything passes in an emulator, on all three firmware versions. On a radio, test builds with the same features were installed on a V0.05 radio with the project's own bench tool, not Codeplug Studio, and the graph was used, including transmitting with it open. Not checked on a V0.04 or V0.27 radio with this release, and not checked on a radio: installing with Codeplug Studio, back to stock and recovery.

**Checking it worked:** after the radio restarts, Menu > Radio Info shows `MM9PDY mod` then `v0.27-NRF-1.1.2` (on a V0.04 radio, `v0.04-NRFB-1.1.2`; on a V0.05 radio, `v0.05-NRFB-1.1.2`). The Firmware and Hardware rows are unchanged.

**Going back to stock:** use **Back to stock** in Codeplug Studio's firmware flasher, with the to-stock file published with this release and your stock firmware file. It is meant for emergencies. If you put the maker's firmware back, a radio left in Single watch shows Dual Watch.

**Stock firmware file for V0.05 radios:** `stock-nrfb-v0.05.ufw`. Baofeng does not publish it; the install page links an unofficial copy shared by a third party. Keep it: you will need it to install this release and to go back to stock.
