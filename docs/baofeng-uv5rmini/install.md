# Installing

<!-- variant-status:start -->
> **Availability by radio:** NRF, Firmware V0.27, Hardware V1.7: latest release 1.1.1. NRFB, Firmware V0.04, Hardware V1.7: latest release 1.1.1. NRFB, Firmware V0.05, Hardware V1.7: latest release 1.1.0.
<!-- variant-status:end -->

Release 1.1.1 is for the **UV-5R Mini** with Hardware `V1.7` and either Firmware `V0.27` with suffix `NRF`, or
Firmware `V0.04` or `V0.05` with suffix `NRFB`. Check **MENU > Radio Info** for Firmware and Hardware, and the hold-8 power-on screen for the suffix. Other Minis
are not supported yet.

A radio with Firmware `V0.05` (the Mini 5) needs Codeplug Studio 2.24.0 or later. Studio works out which of the
three kinds of radio you have and sends it only its own file.

Steps marked *Not yet checked on a radio* are a plan, not a record. Steps marked *Checked on a radio once, with test
builds* were done once, with test builds that differ from a release only in the build name. Do not rely on any of it
more than that. Steps marked *Checked on a radio with the 1.0.0 release* were performed installing 1.0.0 over
stock v0.27 through the app, and again over stock v0.04; for steps with alternatives, this marker covers the stock path only.
Steps marked *Checked on a radio with the 1.1.0 release candidate* were performed installing it with Codeplug Studio
2.14.0 over earlier MM9PDY builds, on a V0.04 and a V0.27 radio.
Nothing in Codeplug Studio 2.24.0, the first version that supports V0.05 radios, has been checked on a radio yet.

## What you need

- A UV-5R Mini with a combination on [the first page](README.md#read-this-first): suffix `NRF` with Firmware `V0.27`,
  or suffix `NRFB` with Firmware `V0.04` or `V0.05`, and Hardware `V1.7`.
  Note all three down before you start.
- A fully charged battery. The update takes about 3 minutes, and the battery must not run out or be moved during it.
- The radio's programming cable.
- A computer with Chrome or Edge, which can talk to the cable from a web page.
- The stock firmware file for your radio: `stock-nrf-v0.27.ufw` for a V0.27 radio, `stock-nrfb-v0.04.ufw` for a
  V0.04 radio, `stock-nrfb-v0.05.ufw` for a V0.05 radio. Studio asks for the one file that matches your radio.
  Baofeng does not publish the Mini's stock firmware, and this project does not host it. Codeplug Studio's stock
  file step links to an unofficial copy of your radio's file, shared by a third party and not by Baofeng or this
  project. Whichever copy you use, Studio checks it against the exact file it expects and refuses anything else.
- Time to do it without being interrupted.

## 1. Before you start

1. **Not yet checked on a radio.** Make a backup of the codeplug with Codeplug Studio (Read, then save).
2. **Not yet checked on a radio.** Keep the stock firmware file somewhere you can find it again: you need it to go
   back to stock or to repair an update ([back-to-stock.md](back-to-stock.md), [recovery.md](recovery.md)).

## 2. Write it with Codeplug Studio

1. **Not yet checked on a radio with Studio 2.24.0.**
   Open [Codeplug Studio](https://codeplug.mm9pdy.net), go to the *Firmware flasher*, and pick the UV-5R Mini. The
   first step shows a table of the radios Studio supports: model, suffix, Hardware, original Firmware, and the
   release for each. Check that your radio's three details are in it.
2. **Not yet checked on a radio with Studio 2.24.0.**
   On **Your radio**, tell Studio which radio you have. Studio uses this to pick the one file that fits it, and it
   marks your row in the table once it knows.
   - With the radio switched on as normal and the cable in, press **Read the radio** and choose the cable's port.
     The read writes nothing. A radio already running an MM9PDY build tells Studio which kind of radio it is, and
     Studio asks nothing more.
   - A stock radio can't tell Studio what it is. Studio then asks for all three details: the **suffix** from the
     hold-8 screen, and the **Firmware** and **Hardware** lines from Radio Info. Read them off the radio; never
     guess. Studio stops, before it fetches or sends anything, if they are not one of the combinations on
     [the first page](README.md#read-this-first). When they are, it says it can update this radio.
3. **Not yet checked on a radio with Studio 2.24.0.**
   Choose the release. Studio lists only the releases built for your radio's firmware, and offers final releases;
   release candidates are shown only when you ask for them.
4. **Not yet checked on a radio with Studio 2.24.0.**
   Drop in your stock firmware file. Studio names the one file your radio needs and links an unofficial copy of it.
   It checks the file you drop and refuses one it does not know, including the file for another kind of Mini; the
   message then names the file you need.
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

Studio sends a radio only the file for its own firmware, which is why it identifies the radio first. The radio has a
check of its own too, but it does not cover every pair. A V0.27 radio and an NRFB radio refuse each other's file
before anything is installed, and nothing on the radio changes. A V0.05 radio does not refuse the file for V0.04: it
erases its own firmware, the update fails and the radio does not start until the right file is installed. Older
Studio versions could send that file; Studio 2.24.0 and later do not. If it has happened, see
[recovery.md](recovery.md#a-v005-radio-was-sent-the-v004-file). A file that does not match this radio's own key is
refused before anything is written ("not for this radio's key").

## 3. Check it worked

1. **Checked on a radio with the 1.0.0 release and the 1.1.0 release candidate.**
   The radio restarts by itself and shows its normal screen.
2. **Checked on a radio with the 1.0.0 release and the 1.1.0 release candidate.** On a V0.27 radio, 1.0.0 shows the build name alone, without the
   `MM9PDY mod` line.
   Switch the radio off and on again. The bottom of the power-on screen shows `MM9PDY mod` and under it the
   build name, for example `v0.27-NRF-1.1.1`, `v0.04-NRFB-1.1.1` or `v0.05-NRFB-1.1.1`.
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
