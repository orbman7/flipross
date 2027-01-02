# Instructions for coding agents

Read [README.md](README.md) first: what the app does and how it behaves. Before changing the decoder
or the radio, read [docs/protocol.md](docs/protocol.md) too. This file has only what those do not
say. If a decision here changes, update it in the same commit.

## Goal and decisions

- Cover all Meross products, and compatible ones of other brands, that the Flipper's internal radio
  can receive (300-348, 387-464 and 779-928 MHz). All known ones use 434 MHz. If one uses another
  frequency or modulation with the same or a similar protocol, it belongs in the app too. Only the
  leak sensor MS400 and the hub MSH300HK were received so far. No Wi-Fi, Bluetooth or Thread.
- Receive only, never transmit. Sending is an idea for later, see [TODO.md](TODO.md): do not build it
  before the user asks for it.
- Keep it simple: which devices are active, what they are, what they send, and a record of everything
  unknown. Small, readable code that uses little memory. Reuse what is there.
- Minimal screens (128x64): few words, the same look everywhere.
- Show what is not certain with a question mark, such as `DRY?` or `batt. 34?`. Do not apply the
  meaning of MS400 bytes to other models.
- Only frames with a correct checksum change the list of devices. Save damaged and unknown ones for
  analysis, but never show them as a device.
- It is not a leak alarm, and nothing in the app or the documents may suggest that it is.

## The protocol document comes first

[docs/protocol.md](docs/protocol.md) is more important than the app itself. Keep it as complete and
clear as possible, and always up to date:

- Each new finding goes in, in the same commit as the code that uses it, and also if no code does.
  Correct what turned out to be wrong everywhere in the document.
- Mark each statement with [C], [L], [G] or [P], as explained at its top, and change the mark when
  there is new evidence.
- Review the open questions with every new observation: add new ones, and remove those that are
  answered, obsolete, irrelevant or not helpful. An answer moves to its section.
- Complete does not mean long: leave out unnecessary details, such as how something was found, unless
  they help to judge how sure it is.

## Working with the user

- Do not commit, push, publish a release or change anything on GitHub until the user says so. A yes
  counts for that one step only.
- Before pushing, check that the signed-in GitHub account and the commit author are the ones meant
  for this repository. If not, stop and ask.
- Say what was tested, and what was not: on a real Flipper, only by the tests, or not at all.
- Never present a guess about the protocol as a fact.
- **Privacy:** the repository is public. No real device IDs, MAC addresses, sensor names, places or
  recordings in code, tests, documents, screenshots or commit messages. An ID can also hide in the
  raw bytes of a frame. Use invented IDs, as in the tests (hub `E9000001`, sensor `10200001`), and
  calculate the checksum again.
- **Recordings** and private notes are in the owner's private repository `orbman7/captures`, with
  detailed ideas on the open questions in `meross/hypotheses.md`. If you have access, follow its
  `AGENTS.md` and read `meross/README.md` before analysing recordings. Otherwise ask the user.

## Code

- `meross_protocol.h`: decoder, and the meaning of the bytes.
- `meross_devices.h`: list of devices, and rules such as active, silent or without an answer.
- Both must compile on a PC. Put logic there when possible, with a test in `tests/`.
- `flipross.c`: screen, files and radio. A new `.c` file must be added to `application.fam`.

### Threads and memory

Mistakes here freeze or crash the Flipper although all tests pass.

- The app thread runs `radio_loop()`, which receives, decodes and saves. The system calls `draw_cb()`
  and `input_cb()` from other threads, and `capture_cb()` from an interrupt, which may only fill the
  stream.
- Everything in `App` that the screen uses is guarded by `mutex`. It cannot be taken twice: do not
  call `set_error()` or any function that writes a file while holding it.
- Writing to the SD card takes time in which messages are missed. So messages wait in `pending` until
  no answer is expected. Do not write, wait or log while a signal is being received.
- The times in `radio_loop()` follow from the protocol: a full round of the channels must be shorter
  than the preamble of a sensor, and the hub answers within 50 ms. Check both after a change.
- The stack of the app is 4 KB. No large local variables.
- Ticks wrap around: compare differences, as in `meross_devices.h`.

### Saved files

Recordings of older versions must stay readable. Add new columns of `messages.csv` at the end, and do
not rename events. Do not change the format of `unknown.bin`, described at `save_unknown()`.

### Add a type of device

1. `meross_protocol.h`: a `MerossKind`, how `meross_kind()` recognizes it, and its values.
2. `flipross.c`: `kind_name()`, `state_name()`, `event_name()` and the details. Search for
   `MerossKindLeak` to find the places, also in `meross_devices.h`.
3. Check `MEROSS_ACTIVE_MS`: it fits the heartbeat of the MS400, other types may send less often.
4. Tests with an invented ID, the device table in the README, and `docs/protocol.md` with a test
   frame.

Call it experimental until it was compared with the Meross app.

## Check a change

1. `ufbt format`, then `ufbt lint`.
2. Both tests from the [README](README.md#build-and-test), with `-fsanitize=address,undefined` as in
   `.github/workflows/build.yml`.
3. `ufbt` must build without warnings. GitHub builds with the official SDK (release channel).
4. After a change of the decoder, replay the raw recordings in `captures`, if you have access: the
   same messages must come out as from its `meross/tools/analyse.py`.
5. If a Flipper is connected, `ufbt launch`, then look at the changed screens. Ask first if another
   app is running, do not delete the user's data, and remove what you added for a test.

## Documents

- Simple English and short sentences. Leave out the obvious.
- `README.md`: keep it true after each change of behaviour.
- `docs/protocol.md`: see [above](#the-protocol-document-comes-first).
- Screenshots show invented devices only. Renew them when a screen changes.
- Commit messages: one short line that says what changed.

## Release, only when asked

There was no release yet. Set `fap_version` in `application.fam` and check the screenshots. Once the
GitHub build has passed, publish a release with the tag `vX.Y` and the `.fap` built with the official
SDK.
