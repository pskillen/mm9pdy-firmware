# What the tone options do

These are the stock V1.05 tone and beep options as the radio really uses them, read from the firmware, not from the
manual. The mods do not change them (apart from the headset fix described in section 7). Most of this page has not yet been
checked on a radio: it says what the firmware does, not what a bench test has confirmed. Where a claim rests on reading the
firmware only, the page says so.

## 1. The Voice Func menu

Settings > Radio Set > Voice Func holds most of the tone options.

| Option | When it plays | What it sounds like | What it doesn't do |
|---|---|---|---|
| **Key Tone** | A short click on a key press. It is also the master switch for several other beeps (see section 4) | A click, a tenth of a second | Does not change how loud anything is |
| **Talk Permit** (Off, Digital, Analog, Both) | Digital: on a DMR call, when the radio starts sending your voice. On a repeater that is after the repeater has answered, so it works as a real "go ahead" cue. Analog: about 0.2 seconds after you start transmitting on an analogue channel; not in Repeater Mode | One beep (the Call Permit row of the programming software sets it) | Adds no delay to your call. Your microphone is muted while the beep sounds |
| **D-Reset Tone** | At the end of the call hang time: after calls you received and after your own over | By default two falling notes, about 0.2 seconds; the programming software can change the pattern (section 3) | Does not play while you transmit |
| **Digi Idle** (Off, Type 1, 2, 3) | Type 1 and 3: when a received DMR voice call ends. Type 2 and 3: when a digital channel goes from busy to quiet (read from the firmware, not confirmed) | Two falling notes; which pair depends on the call (section 3) | Never plays while you transmit |
| **Ana Idle** | When an analogue signal ends and the squelch closes; not in Repeater Mode | By default two falling notes; the pattern can be changed (section 3) | Has no tone row of its own: it shares the **Match End** row with Digi Idle, so changing that row changes both |
| **StartUp Sound** | At power-on | Three rising notes | Key Tone Off does not silence it |
| **SMS Notify** | When a text message arrives | Three short beeps | |
| **Call Ring** | When a call alert arrives; it repeats | A run of five short beeps, repeated | It may also sound at the end of a call's hang time, as a missed-call cue (read from the firmware, not confirmed) |

## 2. Other menus

- **TOT Predict** (Other Func): one second before the transmit time-out, four beeps play while you are transmitting. Your
  microphone is muted while they sound.
- **OutRange Note** (Roaming): when the radio finds no repeater in range while idle, it shows "Repeater is out of range!"
  and then plays beeps (setting 1) or a spoken prompt (setting 2).

## 3. The programming software's tone rows

The programming software has five tone rows, each with up to five notes (a frequency and a length for each). The radio uses
them like this:

| Row | Used by |
|---|---|
| Call Permit | Talk Permit |
| Match End | Ana Idle, and Digi Idle for a matched call |
| Call Reset | D-Reset Tone |
| UnMatch End | Digi Idle for a call that did not match |
| All Call End | Digi Idle for an all-call |

A row whose lengths are all zero is silent, so a tone can be removed by zeroing its row. Each note can be at most 2.55
seconds: a longer value wraps round to a short one instead of playing longer. (The row-to-option match is read from the
firmware and the software's own labels; it has not been checked on a radio.)

## 4. Tones you can't turn off

Some beeps do not follow any tone option:

- **"Repeater not Found!"** when the wake-up of a repeater fails while you hold the PTT: one short low beep.
- A release of the PTT during the repeater wake-up also beeps, but this one **is** silenced by Key Tone Off.
- **"Connect Fail!"** when a call is not confirmed: a short beep.
- A refused transmission ("TX Prohibit!", "Low BatVolt", "TX Freq Error"): a short beep; "Chan Busy!": two beeps.
- A transmission blocked by the frequency range or the time-out: seven short beeps.

Key Tone Off silences more than the key clicks: the beep for a PTT release during the repeater wake-up and the NXDN tones
go quiet with it too, as they do not play unless Key Tone is on.

## 5. Options that do nothing

These fields exist in the programming software, but the firmware never reads them, so changing them has no effect:

- **Call End Prompt Box**
- **Tone/Key Sound Adjustable** (tones follow the volume knob, not a separate level)
- The tone for the plug-in recording
- **Voice Broadcast**

## 6. Loudness

Tones follow the volume knob; there is no separate level. With the knob fully down they are silent too. Whether a tone is
audible at the lowest knob positions has not yet been checked on a radio.

## 7. During a transmission

Talk Permit and the time-out pre-alert play while you transmit, and they mute your microphone while they sound. With a
Bluetooth headset connected, stock could leave the microphone muted for the rest of the over after such a tone. This
release puts the microphone back as soon as the tone ends; see [features.md](features.md), section 9. Not yet checked on
a radio.
