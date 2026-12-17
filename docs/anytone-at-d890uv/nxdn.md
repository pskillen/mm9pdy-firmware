# NXDN (open beta)

The stock V1.05 firmware already contains an NXDN mode. AnyTone hasn't released it: an official NXDN update waits for
approval by the NXDN Forum. Stock hides the mode and forces the radio to DMR at every power-on.

The mods let you switch to it from the radio's menu. Everything the radio does in NXDN mode is **AnyTone's own,
unreleased NXDN code**. It isn't approved by the NXDN Forum, and the mods change none of the protocol. What the mods add
is the menu, a per-channel setting that switches the protocol for you, and guards that stop a channel from transmitting
in the wrong protocol (below).

Treat it as a beta. It works, but it has rough edges, and some of them are AnyTone's (one protocol at a time, a slow
switch). NXDN is for amateur use here: check that your licence allows it where you transmit.

Releases 1.3.0 to 1.3.4 kept NXDN behind a PIN ("NXDN Access" in Other Func). Release 1.4.0 and later have no PIN: every radio
has the Protocol setting, in its own menu.

## 1. Switching between DMR and NXDN

Settings > Radio Set now reads, top to bottom: Voice Func, Display Func, Key Func, DMR Func, NXDN Func, **Digital
modes**, Other Func.

![Settings > Radio Set: Key Func, DMR Func, NXDN Func and Digital modes, the cursor on Digital modes](images/digital-modes-radio-set.png)

1. Settings > Radio Set > **Digital modes** > **Protocol**. The list starts on the current choice.
2. Pick **DMR**, **NXDN** or **Per channel**. DMR and NXDN switch the radio (5–6 seconds) and are kept over a
   power-off. Per channel lets each channel choose: see [section 3](#3-per-channel).

![Digital modes > Protocol: DMR, NXDN and Per channel](images/digital-modes-protocol.png)

Protocol can't be changed while Repeater mode is on: the radio shows "Protocol / Repeater on". Turn Repeater mode off
first.

A codeplug written with "Digital Protocol = NX" in the vendor CPS now starts the radio in NXDN.

In professional mode Radio Set is stock's: no Digital modes and no second Func menu. Turn professional mode off to switch.

### DMR Func and NXDN Func

Both are always in the list. The one for the mode in use is the radio's own menu, as before. The other one lets you set
up its list settings in advance: SMS Format, TX Preamble and Voice Hdr rpt in DMR Func; Station Type, TG While Pri, Data
Ack and Ack Delay in NXDN Func. They are kept over a power-off and take effect when you switch to that mode.

Own ID, Own Name and Station ID can only be set while NXDN is in use. Until then they show "Not loaded".

![NXDN Func while the radio is in DMR mode: Own ID shows Not loaded](images/digital-modes-not-loaded.png)

Not yet checked on a radio: the new Radio Set order, Digital modes and the Func menu of the mode not in use, including
whether a setting made in advance takes effect at the switch. All of it has been run in an emulator only.

## 2. DMR, NXDN or per channel

The radio runs **one digital protocol at a time**: it can't receive or scan DMR and NXDN at the same time. Analogue
channels work in both. Protocol decides how the radio picks it:

- **DMR** or **NXDN**: the radio stays in that protocol. Channels of the other protocol are hidden from their zones and
  can't transmit (section 5).
- **Per channel**: each digital channel says which protocol it is, and the radio switches when you stay on a channel of
  the other one (section 3).

**Which protocol a channel is.** On the radio: Settings > **Channel Set** > **Digital mode** (DMR or NXDN), on a
digital-only memory channel (the row right under Channel Type). Or end the channel's name in **" NX"** or **"-NX"** (capital letters, for example
`GB7XX NX`): that works for codeplugs written with the vendor CPS too. A channel with neither is DMR. A channel that is
analogue + digital (A+D, D+A) is always DMR.

![Settings > Channel Set: the Digital mode row under Channel Type](images/dual-mode-digital-row.png)

## 3. Per channel

Pick **Per channel** in Digital modes > Protocol. Nothing is hidden. When the channel on the main side is a digital
channel of the protocol not in use, a card appears on the channel screen:

![The card: NXDN channel, Switch in 6s (the countdown, here with Mode switch at 10 s), with the soft keys Switch and Hide; the mode badge at the top left reads NX in grey](images/dual-mode-card.png)

- The **mode badge** at the top left of the screen shows the channel's protocol in grey while the radio is still in the
  other one. After the switch it is the usual coloured badge.

- When the countdown ends, the radio switches. **Switch** (the Menu key) switches at once. The switch takes 5–6
  seconds and shows "Switching to NXDN...".
- **Hide** (the Back key) closes the card and stops the countdown while you stay on this channel. A small tag (NX or
  DMR) shows that the channel isn't in the protocol in use, and Menu and Back work as usual again. Change channel and
  come back to get the card again.
- **PTT** on such a channel sends nothing: the radio gives its busy beep and switches as soon as you let go of PTT.
  Press it again when the switch is done.
- The countdown is set in Digital modes > **Mode switch**: Off, 3 s, 5 s (the default) or 10 s. With Off the card
  reads "Switch or PTT" and waits for you. The countdown pauses while a menu, a call or a popup is on screen.
- At power-on the radio starts in the protocol of the main side's channel, with no switch.
- The switch isn't saved: Protocol stays Per channel.

![The card with the countdown off: Switch or PTT](images/dual-mode-card-off.png)
![After Hide: the NX tag at the top right of the lower band](images/dual-mode-tag.png)
![Switching to NXDN...: the card stays behind the message until the switch is done](images/dual-mode-switching.png)

What else follows the channel's protocol in Per channel:

- **Scan** skips the channels of the protocol not in use. Scan on a channel of the other protocol switches first, then
  scans the channels of the new one. A scan list with no channel of the protocol in use is refused.
- **Dual watch:** if the two sides use different digital protocols, the side whose protocol is unavailable is greyed out and digital calls on it are ignored. Making that side the main side opens the same card and countdown, on that side's lower line so its channel name and the other side stay readable. After the switch, the other side greys out. Analogue channels can still be heard in either protocol.

  ![Dual watch with DMR in use: side B, an NXDN channel, is greyed out](images/dual-mode-dual-grey.png)
  ![After the A/B swap: side B is the main side and shows the card under its channel name](images/dual-mode-dual-card.png)
- **Sub PTT** on a sub side of the other protocol is refused ("NXDN channel / Not loaded"). It never switches.
- **Repeater mode** is refused while either side is a digital channel of the other protocol.
- **Channel Set** can't open on a channel of the other protocol ("Channel Set / NXDN channel"): its settings belong to
  the protocol in use. Switch first.
- **Emergency alarm** on a channel of the other protocol is refused (section 6).

Radio checks for mixed-protocol dual watch, including which side receives before and after the switch, are still pending.

## 4. Programming NXDN

- **Use Codeplug Studio** (the MM9PDY modded firmware target), not the vendor CPS. Studio checks that the radio has
  NXDN before it writes any NXDN setting. On a radio that never had the PIN entered, switch Protocol once (to NXDN and
  back is fine) before the first Studio Write.
- **Read the radio in Studio** before the first Write with NXDN settings.
- **Set a default NXDN Digital ID** in Studio's Library (Digital IDs). Write sets it as the radio's NXDN ID. Without one,
  the radio sends source ID 0.
- **Give each NXDN channel a call target** (PTT Call with a contact). Without one, the transmit screen shows "NULL ID"
  and the radio makes a group call to ID 0.
- **Avoid writing with the vendor CPS** once you use NXDN:
  - After a vendor CPS write Studio may not offer NXDN until you switch Protocol once.
  - It can set "Reset Digital Protocol", which forces one protocol at every power-on. Studio sets that to Off.

## 5. How channels behave in DMR and NXDN

| | Protocol NXDN | Protocol DMR |
|---|---|---|
| Analogue channel | Works as usual | Works as usual |
| Digital channel set to NXDN (Digital mode, or a name ending in NX) | Works as an NXDN channel | **Hidden** from its zone, and **can't transmit**: PTT shows "Not DMR" |
| Digital channel set to DMR with the Digital mode row | **Hidden**, and **can't transmit**: PTT shows "Not NXDN" | Works as a DMR channel |
| Digital channel with neither, with NXDN settings | Works as an NXDN channel | Works as a DMR channel |
| Digital channel with neither, no NXDN settings (DMR only) | **Hidden**, and **can't transmit**: PTT shows "Not NXDN" | Works as a DMR channel |

- **A channel you set up for NXDN without marking it** is still shown in DMR and **would transmit DMR**. Mark NXDN
  channels with the Digital mode row or the NX name ending.
- **Repeater mode** is refused in NXDN while either side is a channel hidden there.
- **A channel with both FM and NXDN settings** is treated as digital in NXDN mode. If one ever transmits FM, please
  report it.

## 6. Emergency alarm and other sends

The guards above act on PTT. Some transmissions don't go through PTT:

- **The emergency alarm** (and man down, lone worker) with Protocol DMR or NXDN: not blocked, because blocking it could
  silently stop an emergency call. It transmits in the protocol in use on its channel, even one of the other protocol.
  While you use NXDN, set the digital alarm's channel (CPS Alarm tab) to an NXDN channel, or set the digital alarm type
  to Alarm only.
- **The emergency alarm with Protocol Per channel**: if the channel it would go out on (the alarm channel, or the
  current one) is a digital channel of the protocol not in use, the radio **doesn't send it** and shows "Alarm not sent /
  NXDN channel". Nothing goes on air: a switch first would delay the alarm by 5–6 seconds or more. Set the alarm
  channel to an analogue channel or one of the protocol you use most, and test it.
- **A hot-key NXDN status message, the contact menu's call alert, radio check, remote monitor and stun or kill, and
  SMS**: sent on the current channel. With DMR-only channels hidden, that's an NXDN or analogue channel.

## 7. What it doesn't do yet

- The mods' talk-group features are DMR only: talk groups picked independently of the channel, and the Reply key on
  the call screen. NXDN equivalents are planned.
- No caller-name directory for NXDN IDs yet. Names come from the radio's NXDN list.
- No scan across both protocols: a scan stays in the protocol in use.
- A switch that fails is not reported on screen yet.
- In dual watch with two different digital protocols, only one side listens at a time.

## 8. Going back to stock

Stock firmware forces the radio to DMR at every power-on, so after [going back to stock](back-to-stock.md) the radio is
a DMR radio again. Your NXDN channels stay in the codeplug. Stock treats them as digital (DMR) channels, so don't
transmit on them.

## 9. Reporting a problem

Open an issue on the public repository (see [Getting help](README.md#getting-help)). Say step by step what you did:
the channel type, the Protocol setting, and what a second radio or a decoder heard.
