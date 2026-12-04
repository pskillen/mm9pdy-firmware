# Installing

<!-- variant-status:start -->
> **Availability by radio:** NRF, Firmware V0.27, Hardware V1.7: latest release 1.1.0. NRFB, Firmware V0.04, Hardware V1.7: latest release 1.1.0. NRFB, Firmware V0.05, Hardware V1.7: latest release 1.1.0.
<!-- variant-status:end -->

Release 1.1.0 is for the **UV-5R Mini** with Hardware `V1.7` and either Firmware `V0.27` with suffix `NRF`, or
Firmware `V0.04` or `V0.05` with suffix `NRFB`. Check **MENU > Radio Info** for Firmware and Hardware, and the hold-8 power-on screen for the suffix. Other Minis
are not supported yet.

**A radio with Firmware `V0.05` (the Mini 5): stop here.** Codeplug Studio cannot install 1.1.0 on it yet. Today's
Studio takes it for a V0.04 radio and would send it the V0.04 file, which the radio does not refuse: it erases its own
firmware and cannot start until the right file is installed. Wait for a Studio release that says it supports V0.05;
these steps will then apply to it too. Meanwhile you can get its stock firmware file ready (below).

Steps marked *Not yet checked on a radio* are a plan, not a record. Steps marked *Checked on a radio once, with test
builds* were done once, with test builds that differ from a release only in the build name. Do not rely on any of it
more than that. Steps marked *Checked on a radio with the 1.0.0 release* were performed installing 1.0.0 over
stock v0.27 through the app, and again over stock v0.04; for steps with alternatives, this marker covers the stock path only.
Steps marked *Checked on a radio with the 1.1.0 release candidate* were performed installing it with Codeplug Studio
2.14.0 over earlier MM9PDY builds, on a V0.04 and a V0.27 radio.

## What you need

- A UV-5R Mini with a combination on [the first page](README.md#read-this-first): suffix `NRF` with Firmware `V0.27`,
  or suffix `NRFB` with Firmware `V0.04` (Firmware `V0.05`: not with today's Studio, see above), and Hardware `V1.7`.
  Note all three down before you start.
- A fully charged battery. The update takes about 3 minutes, and the battery must not run out or be moved during it.
- The radio's programming cable.
- A computer with Chrome or Edge, which can talk to the cable from a web page.
- The stock firmware file for your radio: `stock-nrf-v0.27.ufw` for a V0.27 radio, `stock-nrfb-v0.04.ufw` for a
  V0.04 radio, `stock-nrfb-v0.05.ufw` for a V0.05 radio.
  Baofeng does not publish the Mini's stock firmware, and this project does not host it. Codeplug Studio's stock
  file step links to an unofficial copy shared by a third party. Whichever copy you use, Studio checks it against the
  exact file it expects and refuses anything else. Until Studio supports V0.05 radios, the V0.05 file is here:
  [stock-nrfb-v0.05.ufw](https://mega.nz/file/RlNzWSRL#QL3ljcDdDuRnRi1a9hWwPLThwAUftjXgWS6pbFAkMgg), an unofficial
  copy shared by a third party on Mega, not by Baofeng or this project. Its SHA-256 is
  `054bddccd181b615b6f367179fada95f67b4f1b8611153e4f3d2836b86222772` (504,832 bytes).
- Time to do it without being interrupted.

## 1. Before you start

1. **Not yet checked on a radio.** Make a backup of the codeplug with Codeplug Studio (Read, then save).
2. **Not yet checked on a radio.** Keep the stock firmware file somewhere you can find it again: you need it to go
   back to stock or to repair an update ([back-to-stock.md](back-to-stock.md), [recovery.md](recovery.md)).

## 2. Write it with Codeplug Studio

1. **Checked on a radio with the 1.0.0 release.**
   Open [Codeplug Studio](https://codeplug.mm9pdy.net), go to the
   *Firmware flasher*, and pick the UV-5R Mini.
2. **Checked on a radio with the 1.0.0 release.**
   Choose the release. Studio offers final releases; release candidates are shown
   only when you ask for them.
3. **Checked on a radio with the 1.0.0 release.**
   Drop in your stock firmware file. Studio checks it and refuses a
   file it does not know.
4. **Checked on a radio with the 1.0.0 release.**
   With the radio switched on as normal and the cable in, let Studio read the radio.
   - A radio already running an MM9PDY build tells Studio which build it has, and Studio asks nothing.
   - A stock radio can't tell Studio what it is, so Studio asks: pick the **suffix** from the hold-8 screen and the
     **Hardware** line from Radio Info. Studio stops if they are not one of the combinations on
     [the first page](README.md#read-this-first). **Checked once, with 1.0.0:** Studio stopped for unsupported answers.
     **Not yet checked on a radio with 1.1.0:** Studio no longer asks for the Firmware line. It may send the file for
     the other firmware version first; the radio refuses that before installing anything and keeps its settings, and
     Studio offers the other file. Put the radio back into update mode and press **Connect and flash** again. If
     Studio asks for the other stock file as well, add it.
5. **Checked on a radio with the 1.0.0 release.**
   Put the radio into update mode: switch it off, hold **PTT-A** and
   **=** together, and switch it on. Let go when the screen shows a computer picture and `UPDATE...`.
   If the normal screen appears instead, switch the radio off at once and try again: with **PTT-A** held, a radio
   that starts normally can transmit.
6. **Checked on a radio with the 1.0.0 release.**
   Press **Connect and flash** in Studio and choose the cable's port.
   The radio drives the update from here: it takes about 3 minutes. Do not touch the radio, the cable or the battery
   until Studio says it has finished and the radio shows its normal screen. The red light may come on during the
   update; that is normal while the screen shows `UPDATE...`, so leave the radio alone.

If the update is cut part way (the cable comes out, the battery runs down), see [recovery.md](recovery.md): you can
carry on with the same files.

If Studio was given the file for another kind of UV-5R Mini, the radio refuses it before anything is installed, and
nothing on the radio changes. (With releases up to 1.0.0, its FM radio presets and volume could be reset.) A file that does not match this radio's own key is
refused before anything is written ("not for this radio's key").

## 3. Check it worked

1. **Checked on a radio with the 1.0.0 release and the 1.1.0 release candidate.**
   The radio restarts by itself and shows its normal screen.
2. **Checked on a radio with the 1.0.0 release and the 1.1.0 release candidate.** On a V0.27 radio, 1.0.0 shows the build name alone, without the
   `MM9PDY mod` line.
   Switch the radio off and on again. The bottom of the power-on screen shows `MM9PDY mod` and under it the
   build name, for example `v0.27-NRF-1.1.0`, `v0.04-NRFB-1.1.0` or `v0.05-NRFB-1.1.0`.
3. **Checked on a radio with the 1.0.0 release and the 1.1.0 release candidate.** On a V0.27 radio, 1.0.0 shows the build name alone, without the
   `MM9PDY mod` line.
   Press **MENU**, then **UP** to **Radio Info**, then **MENU**. Under the stock lines, `MM9PDY mod` and the same
   build name show in small text. The Firmware and Hardware lines are unchanged.
4. **Checked on a radio with the 1.0.0 release.**
   Your channels and settings are as they were. Zones are written separately, as part
   of the codeplug ([zones.md](zones.md#setting-up-zones)).

![Radio Info after the install: MM9PDY mod and mm9pdy-L2-1.0.0 under the stock lines](images/mm9pdy-radio-info.png)

If anything is different or the radio does not start, go to [recovery.md](recovery.md).

## Writing the same build again

Writing the build the radio already has is a repair, for example after something went wrong. **Not yet checked on a
radio.** Studio sees that the radio already runs this build and asks you to tick *Write it again anyway* before it
goes on. The steps are then the same as above.
