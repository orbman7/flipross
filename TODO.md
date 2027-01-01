# Ideas for later

Nothing here is built or decided in detail. What is known about the radio is in
[docs/protocol.md](docs/protocol.md); marks such as [G] are explained there.

## From receiver to Meross toolkit: transmitting

Flipross could also act as a sensor or as a hub. It would stay one app, described as a Meross
toolkit. Nothing of this was tried: no Meross message was ever sent with a Flipper.

Rules for all of it:

- Listening stays the default. Sending starts only when the user chooses it, and the screen shows it.
- The README says to use it only in a safe environment, with the approval of the owner of the devices.
  No warnings in the app: users of a Flipper are expected to know what they do.
- Only for the user's own devices. A virtual device gets its own ID, never one that was received, as a
  false "dry" could hide a real alarm. The only exceptions are the tests below and replacing
  one's own broken hub.
- Only on the channels and with the power that Meross uses, and where that is allowed.
- With the first version that sends, change "never transmits" in the README, the app and `AGENTS.md`.

### Virtual sensor

Pair an invented leak sensor with a real hub, to test or trigger Meross automations from the
Flipper, or to build unusual sensors.

Known: all messages of an MS400, from pairing to heartbeat. No key or counter was seen.

Not known:

- Do the hub and the Meross cloud accept an ID that Meross never made? Only genuine sensors were recorded.
- Which bytes tell the hub the model? Probably those of the broadcast or the report, so copy them. [G]
- Is payload byte 5 (`7D`, `7E`) calculated from the ID?
- After how long without a heartbeat does the app show a sensor as offline?

Limits: only wet and dry, so an on/off trigger that looks like a leak alarm. Other values need
recordings of other models.

Steps:

1. Send one "dry" report with the ID of an own sensor that is dry. If the hub acknowledges it,
   sending works. No pairing needed.
2. Put the hub in pairing mode and send broadcasts with an invented ID. Is there an answer of type `67`?
3. Send dry, wet and heartbeats, and watch the Meross app. Then remove the sensor there.

### Virtual hub

Use a sensor without its original hub: for short experiments, or to keep using it when the hub is
broken or no longer supported.

Receiving needs no virtual hub: a sensor goes on sending when its hub is off, three times per report
[C], and Flipross shows that. A virtual hub would add:

- acknowledgements, so that the sensor does not repeat each report, which should save its battery [L]
- the buzzer setting, which is sent in the acknowledgement [C]
- pairing of a sensor that has no hub. Whether a sensor that was never paired sends wet and dry at all
  was not tested. If it does, Flipross may already receive it without any pairing.

Known: the acknowledgement, and the pairing answer, whose header was recorded only once. No cloud is involved,
so this may be easier than the virtual sensor. [G]

Not known:

- How long does a sensor wait for an answer? The hub starts 20-50 ms after a report, and within 0.1 s
  after a broadcast. The Flipper has to switch from receiving to sending in that time.
- Does a sensor accept any hub ID?
- How does a sensor learn the channel?

Limits: it works only while the app is open. A paired sensor leaves its old hub and has to be paired
with it again afterwards. Never answer a sensor whose real hub is on, as both answers would collide.

Steps:

1. Switch the real hub off and acknowledge the reports of an own sensor with the ID of that hub. If
   the repeats stop, it works. This alone could replace a broken hub, without pairing.
2. Change the buzzer setting. The sensor confirms it in its next report.
3. Pair a sensor with an invented hub ID, then pair it with the real hub again.

This is the better one to start with: nothing reaches the Meross cloud, and each step shows a clear
result on the radio.
