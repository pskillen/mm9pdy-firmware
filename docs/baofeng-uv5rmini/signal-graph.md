# Signal graph

<!-- variant-status:start -->
> **Availability by radio:** NRF, Firmware V0.27, Hardware V1.7: latest release 1.1.2. NRFB, Firmware V0.04, Hardware V1.7: latest release 1.1.1. NRFB, Firmware V0.05, Hardware V1.7: latest release 1.1.1.
<!-- variant-status:end -->

The signal graph shows the last ten seconds of receive signal strength for the selected side. It is in
MM9PDY 1.1.2 and later, for V0.04, V0.27 and V0.05 radios.

Open [Quick Access](quick-access.md#opening-it), highlight **Signal graph**, and press **MENU**. The top line shows
side A or B, its frequency and as much of the channel name as fits. The graph uses the current colour theme.

The graph updates ten times a second. The newest reading advances across the screen from left to right and
wraps back to the left edge. A blank column marks a time when the radio could not take a reading for the selected
side, including while Dual Monitor is active. The live number and scale are approximate dBm. Switching sides or
channels starts a fresh trace.

The receiver stays awake and the backlight stays on while the graph is open, even when paused. This uses more
battery. When you leave the graph, **Power Save** and the **BackLight** timeout resume using your saved settings.

The graph stays open when you press either PTT. While transmitting on the side shown, the readout says **TX**
and full-height magenta columns mark the transmission. In Dual Watch, a transmission on the other side leaves
a gap. Signal readings resume after you release PTT and the receiver settles.

- **UP** freezes the trace and readout, including during transmit. Press it again to resume. A gap marks the break.
  Tap UP: holding it does nothing.
- **DOWN** clears the trace, including while paused.
- **EXIT** returns to the watch screen.

Checked in the emulator on all three firmware versions, and on a V0.05 radio with test builds of 1.1.2, including
transmitting with the graph open. Not yet checked on a V0.04 or V0.27 radio.
