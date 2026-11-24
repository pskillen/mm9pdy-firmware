# Brandmeister AirSecurity

Brandmeister AirSecurity protects your DMR ID on the Brandmeister network. Once you turn it on in Brandmeister
Selfcare, the network carries calls from your ID only after your radio has proved it holds the ID's secret: a short
**private call to `9` followed by a six-digit code** that changes every 30 seconds.

Without the mods you read the code off an authenticator app and dial it by hand within 30 seconds. With them you press
one key, then PTT. The radio works out the code for that moment, sends the call, and goes back to the talk group you
had. The radio never shows the secret (the **seed**). While it transmits, it shows the number it is calling, `9` and
the code, as it does for any private call.

Brandmeister decides whether, and for how long, your ID is authorised. The radio can't tell: **"sent" doesn't mean
"accepted"**. To check, make a normal call afterwards. If it's carried, you're authorised.

This page is for the AT-D890UV only. Parts of it haven't been checked on a radio yet; those say so. AirSecurity is in
every release from 1.3.3.

## 1. Setting it up

1. **Brandmeister Selfcare:** turn AirSecurity on for your DMR ID. Selfcare shows the seed as text (eight groups of
   four letters and digits) and as a QR code.
2. **Codeplug Studio** (the MM9PDY modded firmware D890 target): open the build's **Radio settings** page. In the
   **Brandmeister AirSecurity** card, paste the seed into **AirSecurity seed**: either the Selfcare text, or the
   `otpauth://` link the QR code holds. Then press **Write seed**. The radio restarts; wait about 20 seconds.
   **Check radio** then shows **Seed set**. Studio never shows the seed again, and doesn't keep it in the browser.
3. **The key:** in the CPS, give a programmable key **Channel Ranging**. The radio's own Key Func menu shows
   **BM AirSecurity**.
4. **The clock:** let GPS set it (see [Clock](#4-the-clock)).
5. Use it on a channel whose DMR ID (the radio ID the channel transmits with) is the ID the seed belongs to. The seed
   works for that one ID only.
6. **Finish turning it on in Selfcare.** Brandmeister asks for one code to confirm the seed. On the radio, press the
   key, then PTT briefly. While it transmits, the radio shows the number it is calling: `9` followed by six digits.
   Enter those six digits, without the leading `9`, in Selfcare straight away: the code changes every 30 seconds.

## 2. Using it

**Prepare.** On the channel screen, on the main side, on a DMR memory channel (a repeater, or a simplex channel such as
a hotspot), press the key. Line 2 shows **BM AirSecurity** instead of the talk group. Nothing is transmitted yet. The
timeslot doesn't change: the call goes out on the slot shown.

![The channel screen while prepared: line 2 shows BM AirSecurity](images/airsecurity-prepared.png)

**Send.** Press **PTT**. A short press (1 to 2 seconds) is enough. The radio sends a private call from the channel's
DMR ID to `9` and the six-digit code, on the slot in use. The code is the one for the moment you press PTT, so a prepare
left waiting for minutes still sends a current code. Every normal transmit check still applies (busy lock, TX permit,
band limits).

**Coming back.** A few seconds after you release PTT, the radio goes back to the contact you had before you pressed the
key, however you chose it: the channel's own contact, a talk group stepped to with TG Next or TG Prev, a contact picked
with Contacts > Select, or a talk group taken from a heard call (not checked on a radio, apart from the channel's own
contact). Line 2 shows it again, and the next PTT calls it. **The slot is never changed.**

**The sent popup.** After the return, **BM AirSec sent** shows once (the longest form of the name that fits the popup).
It doesn't show after a cancel or a refused PTT.

![The sent popup over the channel screen](images/airsecurity-sent.png)

**PTT during the hang time after a received call** sends the AirSecurity call, not a reply to the caller
(not checked on a radio).

**Cancelling.** Any of these ends the prepare. Nothing is sent, and PTT and line 2 are as before:

| You | Result |
|---|---|
| Press the key again | Back to the contact you had |
| Change channel or zone | The new channel behaves as normal |
| Step the talk group (TG Next / TG Prev) | The step happens as usual |
| Swap the slot with `*` | The new slot stays. To send on the other slot, swap first, then press the key |
| Swap A and B | Back to the contact you had on that side |
| Start a scan | Back to the contact you had once the scan stops |
| Open Talk Group > Manual Dial, or a contact's View Contact page | Back to the contact you had; dial or call as normal |
| Pick a contact with Contacts > Select | Your new contact stays |
| Switch the radio off | Nothing is kept |

**When PTT is refused:**

| Refusal | Result |
|---|---|
| **Chan Busy!** (the busy lock, including its talk-group lockout) | The prepare ends and PTT goes back to the contact you had. No sent popup |
| Any other refusal (**TX Prohibit!**, a band limit) | You stay prepared: line 2 still shows the name, and the next PTT tries again |

**Sub PTT** and calls on the sub side don't use AirSecurity: the main side stays prepared.

## 3. Where the key works, and refusals

| Where | A press |
|---|---|
| Channel screen, main side, DMR memory channel | Prepares, or cancels if prepared |
| An analogue channel | Popup **Not DMR**; nothing changes |
| A digital VFO, a running scan, the receive screen, NXDN mode, an open menu | Nothing |

Refusals are a short popup; nothing changes and nothing is sent. If more than one applies you see the first of:

| Popup | When |
|---|---|
| **Not DMR** | The channel is analogue |
| **No seed** | The radio holds no seed: never written, cleared in Studio, or lost (a factory reset, possibly an official-CPS write) |
| **Clock not set** | The radio's date has never been set |

![The No seed popup: BM AirSecurity above No seed](images/airsecurity-no-seed.png)

## 4. The clock

- The code depends on the exact time, and each code lasts 30 seconds. A clock a minute or more out gives codes
  Brandmeister is likely to reject. How much error Brandmeister tolerates isn't known.
- **Let GPS set the clock.** The radio sets it from the first GPS fix after GPS is turned on. Set the timezone so the
  radio shows the right local time; the timezone doesn't change the code.
- Setting the clock by hand isn't recommended. The radio reads its clock as UTC, and a hand-set clock may be local time,
  which would make every code wrong by your timezone offset. (Not yet checked on a radio.)
- **Clock not set** only catches a date that was never set. A clock that is set but wrong gives no popup: the call is
  sent and Brandmeister rejects it.
- A PTT within a moment of a 30-second boundary can send the code for the step that has just ended. Brandmeister is
  expected to accept it. (Not yet checked.)

## 5. Where the seed is kept, and who can read it

The seed is stored **unencrypted** in the radio's settings memory, next to the mod settings and outside the codeplug.
Anyone who has the seed can make valid codes for your ID.

| Event | What happens to the seed |
|---|---|
| A Codeplug Studio backup taken while a seed is set | **The backup contains it.** Restoring an older backup puts back the seed it held, even after you cleared or replaced it (not checked on a radio) |
| **Clear seed** in Studio | The radio stops using it at once. An old copy stays in the settings memory until the radio next saves its settings (when you change any radio setting; seen in the emulator) |
| The radio saving its settings (any setting changed) | The seed is kept (seen in the emulator) |
| Writing anything else from Studio | The seed is kept (not yet checked on a radio) |
| A factory reset of the radio's settings | The seed is erased with every other setting (not yet checked on a radio) |
| A write with the official CPS | Not known. If the key then shows **No seed**, write the seed again from Studio. Treat CPS files read from the radio as if they contain the seed |
| Flashing other firmware, including stock | Expected to stay in the settings memory, unused (not checked) |

**Passing the radio on:** clear the seed in Studio, then change and save any radio setting, or factory reset the
settings. Delete old backups, or keep them as safely as the seed.

**If a backup or the seed may have leaked:** issue a new seed in Selfcare and write it with Studio. The old one stops
working at Brandmeister.

## 6. Known limits

- The CPS shows **Channel Ranging** for the key, not the feature's name.
- The channel's DMR ID must be the seed's ID. When a pasted link names a DMR ID that isn't in your Codeplug Studio
  library, Studio warns you but still lets you write it.
- A digital VFO channel isn't supported.
- The radio can't tell whether Brandmeister accepted the call, or when the authorisation runs out.
- In dual watch, if the radio is listening on the sub side when the code changes, a main-side PTT straight after can
  send the previous code.

## 7. Not yet checked on a radio

The emulator shows all of this working, but these need a radio:

- the return after the call for Contacts > Select, an RX-list step and a heard talk group (the return to the channel's
  own talk group has been seen on a radio);
- PTT in the hang time after a received call;
- the clock read as UTC, and a PTT right at a 30-second boundary;
- a write with the official CPS, and restoring a backup.
