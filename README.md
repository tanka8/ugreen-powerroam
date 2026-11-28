# UGREEN PowerRoam for Home Assistant

[![tests](https://github.com/tanka8/ugreen-powerroam/actions/workflows/tests.yml/badge.svg)](https://github.com/tanka8/ugreen-powerroam/actions/workflows/tests.yml)
[![hacs](https://img.shields.io/badge/HACS-custom-41BDF5.svg)](https://hacs.xyz)

Home Assistant integration for UGREEN power stations that use the **UGREEN app**
(`com.powerroam.pps`). Reverse engineered against a **PowerRoam 1200W**.

Two transports, your choice at setup:

* **Bluetooth (recommended)** - talks to the unit directly. No account, no internet,
  no WiFi. State arrives in under a second.
* **Cloud** - UGREEN's own API. Needs an account and a working internet connection,
  and updates roughly every 15 seconds.

> **Tested on one model, one account.** Everything here was worked out from a
> PowerRoam 1200W. Other PowerRoam models almost certainly share the same cloud API
> and field names, but that is an assumption, not a confirmation - see
> [Known gaps](#known-gaps).

> **The unit's Bluetooth control has no authentication.** Anyone within Bluetooth
> range can switch its outputs. That is how the device is built, not something this
> integration adds - see [Security](#security).

## Why Bluetooth, and why the cloud came first

Over **IP** the device has no local control path at all. A full TCP port scan of all
65535 ports found nothing open - it only holds an outbound WiFi connection to UGREEN's
own cloud (`hw-powerapi.ugpps.com`), not a Tuya-style local API. `tuya-local`,
LocalTuya and friends are irrelevant here: this is UGREEN's own stack. That is why the
first version of this integration was cloud-only.

Over **Bluetooth** it is a different story. The app carries a complete parallel BLE
transport that it uses whenever there is no WiFi, and the power station runs an open
GATT server to serve it - no pairing, no bonding, no encryption. That transport has
since been confirmed against real hardware: 4,502 frames decoded with zero CRC
failures, and the device pushes its entire status set unprompted about every 0.6
seconds, roughly 24x faster than the cloud.

So Bluetooth is the better path in every respect except range. The cloud transport is
still there if you want to reach the unit from outside Bluetooth range, or if you have
no adapter near it.

Getting a proxy in front of the app's traffic also wasn't the usual "trust a CA on an
emulator" story: the app ships **ARM64-only** native libraries, and the emulator
setup that works for other Android reverse-engineering (x86_64 with a writable
system partition) can't run it, while an ARM64 system image can't run on an x86_64
host at all - Google dropped software ARM emulation from the current emulator. The
capture ended up done on a real phone instead, with the APK decompiled, a
`network_security_config.xml` added to trust a user CA, and re-signed with a local
debug key.

## Entities

| Entity | Type | Notes |
|---|---|---|
| AC Output | `switch` | |
| DC Output | `switch` | |
| USB Output | `switch` | |
| Flashlight | `switch` | |
| Battery | `sensor` | % |
| Battery Health | `sensor` | % |
| Battery Cycle Count | `sensor` | |
| Battery Capacity Remaining | `sensor` | raw units - see [Known gaps](#known-gaps) |
| Discharge Time Remaining | `sensor` | hours |
| Charge Time Remaining | `sensor` | hours |
| Total / AC / DC / USB Output Power | `sensor` | W |
| Input Power | `sensor` | W |
| Input Energy, Total Output Energy | `sensor` | kWh, for the Energy dashboard - see [Energy dashboard](#energy-dashboard) |
| AC Input / Output Voltage, DC Voltage | `sensor` | V |
| Battery Temperature ×2, Inverter Temperature ×2 | `sensor` | °C |
| Cell 1-7 Voltage | `sensor` | V, to three decimals; Bluetooth only. Cells first set up by v1.2.0 or earlier stay in mV until their unit is changed to V in the sensor's settings |
| Fault Code | `sensor` | raw code, empty when healthy |
| Work Mode | `sensor` | raw numeric mode - meaning unconfirmed |

Entities are only created for the fields this integration knows about - see
[Known gaps](#known-gaps) for what the device reports but isn't exposed yet.

Only the entities a transport can actually fill are created, so neither setup is left
with a column of permanently unavailable entities. Bluetooth adds per-cell voltages;
the cloud adds the temperature, voltage, battery-health and fault sensors that the BLE
protocol either does not carry or does not carry in a confirmed form.

| | Bluetooth | Cloud |
|---|---|---|
| All four switches | yes | yes |
| Battery %, charge/discharge time remaining | yes | yes |
| Total / AC / DC / USB power, input power | yes | yes |
| Input and total output energy (kWh) | yes | yes |
| Work mode | yes | yes |
| Battery and inverter temperatures | yes | yes |
| Battery health, cycle count, capacity remaining | yes | yes |
| Cell 1-7 voltage | **yes** | no |
| AC/DC voltages, fault code | no | reports nothing - see below |
| Bluetooth signal strength, last frame age (disabled by default) | yes | no |
| Raw-value sensors (disabled by default) | the frames it does not decode | the settings it does not expose |

State is **pushed** on both transports - about every 0.6 seconds over Bluetooth (then
coalesced, so Home Assistant is not woken 1.6 times a second), and roughly every 15
seconds over the cloud WebSocket. Nothing polls the unit or the network. The only
timer is a 30 second tick that keeps the energy totals and the two Bluetooth link
sensors current, and it reads state Home Assistant already holds.

### Energy dashboard

Neither transport reports an energy counter, only power, so **Input Energy** and
**Total Output Energy** are summed up in Home Assistant from Input Power and Total
Output Power. They are `total_increasing` kWh sensors, so they can be added under
**Settings, Dashboards, Energy** like any other.

* They count only while the reading is live. If the link is down, the cloud socket is
  down, or a Bluetooth connection is open but no frame has arrived for 20 seconds,
  nothing is added - energy used while Home Assistant cannot see the unit is not
  counted, and is not guessed at.
* Each reading is held until the next one arrives. That is exact for a load that
  switches on and off, and it is how the Bluetooth transport reports (only changes).
  Over the cloud, which reports every ~15 seconds, a load that cycles faster than that
  is averaged out rather than captured.
* The totals start at zero when the entity is first created and survive restarts. They
  are rounded to a watt-hour.
* **Input Energy is everything the unit takes in** - mains, solar or car - including
  what passes straight through to loads while it charges. It is not the energy that
  ends up in the battery, so do not add it as a battery's "energy going in". Adding it
  as an individual device, or as the source it comes from, is closer to the truth.

### Diagnostics

**Settings, Devices & services, UGREEN PowerRoam, the three dots menu, Download
diagnostics** produces a file to attach to an issue. It holds the last telemetry the
integration decoded, the names of every field the cloud sent (and which of them have
no entity), and, over Bluetooth, the decoder's own counters: frames received, CRC
failures, connects, a count per opcode, and the opcodes it does not recognise with their
latest payload. That last part is how a model with different frames can be mapped.

Your email, password, token, user id, serial number and MAC address are redacted,
including from the config entry's title, and so are any telemetry fields on an
unfamiliar model that are named like one of those. Payloads of unrecognised opcodes are
scrubbed of your serial and MAC too. It is still worth reading the file before posting
it publicly.

### Troubleshooting sensors (disabled by default)

These exist to find out what a unit is doing, not to automate on. They are registered
disabled; turn one on from its entity settings.

* **Bluetooth Signal Strength** (dBm) and **Bluetooth Last Frame Age** (s), Bluetooth
  only, to help decide where an adapter or ESPHome Bluetooth proxy should go. The
  signal strength is that of the last advertisement any adapter or proxy heard, with
  the adapter (`source`) and the advertisement's age as attributes - a connected unit
  usually stops advertising, so the value can be from just before the connection was
  made. The frame age is near zero on a healthy link and keeps growing while the link
  is down.
* **Raw ... Frame (0x..)**, Bluetooth only: the payload, in hex, of each frame the
  integration cannot (fully) decode - the fault flags, screen brightness and timeout,
  DC charge current, low-battery alarm and timer blocks, and the AC and port frames
  whose voltage bytes read zero on the 1200W. Plug a load in or change a setting in the
  app and watch which bytes move. A sensor stays unavailable until the unit sends that
  frame, which not every model does.
* **... (raw)**, cloud only: the value of each setting the README lists under
  [Known gaps](#known-gaps) as reported but not exposed (battery preservation, quiet
  mode, the two tones, display brightness, the low-battery alarm, the shutdown timers,
  and `switch_conpower`, the possible U-Turbo).

If you have a different model, enabling the ones that apply and attaching the
diagnostics download to an issue is the most useful thing you can do - see
[Confirming another model](#confirming-another-model).

## Install

**HACS** - three dots menu, Custom repositories, add
`https://github.com/tanka8/ugreen-powerroam` as an *Integration*, then install and
restart.

**Manually** - copy `custom_components/ugreen_powerroam/` into your
`config/custom_components/` and restart.

Then **Settings, Devices & services, Add integration, UGREEN PowerRoam**, and pick a
transport.

If Home Assistant can already see the power station over Bluetooth it will usually
offer it to you unprompted, without your having to add anything by hand.

**For Bluetooth** you need a Bluetooth adapter within range of the unit and the
`bluetooth` integration set up. **Close the UGREEN phone app first** - the power
station accepts only one Bluetooth connection at a time, so the app and Home Assistant
cannot both hold it.

Setup reads the unit's serial number over BLE and uses it as the entry's identity,
which is the same identity the cloud entry uses. (The unit reports two serials -
the one the cloud identifies it by is the first.) That means **you can migrate from
cloud to Bluetooth and keep your entity history**: remove the cloud entry, add the
Bluetooth one, and the entities reattach. It also means the two cannot be configured
side by side for one device, which is deliberate - two entries for one power station
would give you two of every entity.

**For the cloud** sign in with your UGREEN app account.

> **Upgrading from v1.1.0?** That release identified Bluetooth entries by the wrong
> one of the unit's two serials, so a Bluetooth entry could not recognise the cloud
> entry for the same power station - you would get both, with two of every shared
> entity. Remove the Bluetooth entry and add it again on v1.1.1 or later. Nothing
> else is affected, and cloud-only setups were never involved.

## Security

**The PowerRoam's Bluetooth control has no authentication.** Its GATT server has no
pairing, no bonding and no encryption, so anything that can connect to the unit can
read its state and send it commands. That includes switching the **AC, DC and USB
outputs** on and off. In practice that means anyone within Bluetooth range, using this
integration, the UGREEN app or any generic Bluetooth tool.

* **This is a property of the device, not a bug in this integration.** The integration
  talks the same open protocol the app does; it cannot add authentication the unit does
  not have, and it does not make the exposure any larger or smaller. Using the cloud
  transport does not turn the unit's Bluetooth server off either; the integration has
  no way to do that.
* The unit accepts one Bluetooth connection at a time, so while Home Assistant (or the
  phone app) is connected nobody else can open a second one. Whenever nothing is
  connected - Home Assistant restarting, out of range, or the integration disabled - the
  unit is open to whoever connects first.
* Range is the only access control. If something plugged into an output must not lose
  power unexpectedly - a freezer, medical equipment, a router you need to stay online -
  keep that in mind when deciding where the unit sits, and do not assume the switches
  can only be reached through Home Assistant.

Controlling the unit through Home Assistant is protected by Home Assistant's own login,
as any entity is, and the cloud transport is protected by your UGREEN account. Neither
changes what the unit's own Bluetooth server accepts. See [SECURITY.md](SECURITY.md)
for what this integration stores and sends.

## How it works

Two calls set up the session, one drives control, one carries live state:

* **Auth** - `GET /app/v1/sa/encrypt/key` hands back an RSA public key and a `uuid`.
  Email and password are each RSA/PKCS1v1.5-encrypted with that key (this is what the
  app itself does, not something added here) and posted to `POST /app/v1/login`,
  which returns a session `token` sent as a plain header on every later request - no
  OAuth involved.
* **Device list** - `GET /app/v1/device/list` returns the account's device(s); the
  first one's `deviceModelName` doubles as its id everywhere else.
* **Control** - one generic endpoint for everything: `POST
  /app/v1/device/setDeviceInfo` with `{"deviceName": ..., "map": {"switch_ac": 1}}`.
  Every switch in this integration is the same call with a different key.
* **Telemetry** - a WebSocket at `wss://hw-powerapi.ugpps.com:8089/app/device/websocket/{userId}/{deviceName}`,
  authenticated with the same `token` header used for REST. Sending
  `{"userId": ..., "content": "ugreenSocketConnection"}` after connecting both
  subscribes and, resent periodically, acts as the keepalive. The server then pushes
  one flat JSON object per update with every field the device reports - no envelope,
  no per-field diffing.

### Bluetooth

The wire format lives in `protocol.py`, which is pure Python and fully unit tested
without hardware. Frames look like this:

```
5A A5 | A1 C0 | cmd | len (uint16 LE) | data | crc (uint16 LE)
```

CRC is Modbus CRC-16. The `A1 C0` field is direction: everything the device sends
back carries it byte-swapped as `C0 A1`. GATT service `ABF0` exposes `ABF1` to write
to and `ABF2` to subscribe to - and note the service is **not advertised**, so
discovery matches on the local name (`ugreen gs1200`) instead.

A frame is only trusted to say how long it is once its CRC has passed. If the CRC
fails the frame is dropped and decoding carries on one byte after its header, so a
damaged length field cannot swallow the good frames behind it.

**The one trap worth knowing about**, because it bites hard: the app uses **two
different field layouts for the same `0x16` switch opcode**. What the device reports
has 12 fields; what you write has 11, with no slot for `lowBatteryWarning`. Echo a
received payload straight back as a write and every field after the first lands one
position early. Doing exactly that during development silently switched battery
preserving mode off on a real unit. `protocol.py` keeps the two layouts strictly
apart and only ever converts through named fields, and there are regression tests
pinning it.

`0x16` is also a whole-state replace rather than a patch, so a write has to know the
current state of all eleven fields. `encode_switch_state()` refuses to build a frame
from a partial state, and the BLE transport refuses to send one before the device has
reported in.

## Known gaps

* **The AC/DC voltage sensors and the fault code never report anything**, on
  either transport, at least on the 1200W this was built against. Every value
  they have ever produced is `0.0` (or empty, for the fault code), including
  while the unit was charging from mains with the inverter clearly working -
  which is exactly when an AC input voltage should have shown up.

  Over Bluetooth the corresponding bytes are flat zero too: `0x0B` bytes 0-5
  stay zero with a real AC load drawing 17W, and the whole of `0x0C` reads zero.
  So there is nothing to map, rather than something waiting to be decoded.

  They are left in place on the cloud path because another model may well fill
  them in, and removing them would break anyone whose does. But do not expect
  them to work here, and do not read `0.0` as "the AC output is at zero volts" -
  read it as "this device never told anyone".

* **U-Turbo is not implemented.** It showed up in the app but never got exercised
  during capture, so which `map` key it sets is unconfirmed - guessing wrong here
  risks writing to the wrong field. If you can capture it (see
  [Contributing](#contributing)), it's a small addition. The cloud key it probably
  uses, `switch_conpower`, is available as a disabled raw sensor - toggle U-Turbo in
  the app while watching it and report what you see.
* **The set-and-forget settings aren't exposed**: battery preservation
  (`bat_health_set`), quiet mode / tones (`low_sound_set`, `bee_sound_set_key`,
  `bee_sound_set_warning`), display brightness (`display_bright_set`), low-battery
  alarm (`low_power_al_set`), and the various shutdown timers (`time_shutdown`,
  `time_dis_shutdown`, `timeoff_set`, `timeoff_cap`, `timeoff_zoom`) are all visible
  in the telemetry but not wired up as controllable entities - each would need its
  own capture to confirm the write semantics for something most people set once.
  Their current values can be watched read-only through the disabled raw sensors on
  the cloud transport, see [Troubleshooting sensors](#troubleshooting-sensors-disabled-by-default).
* **`bat_cap_remain` and `work_mode` are raw, uncalibrated numbers.** Both are
  exposed for graphing/automations, but their scale and the meaning of each
  `work_mode` value weren't confirmed against a known reference during capture.
* **There is still no reauth flow.** The telemetry loop now re-logs in by itself
  after a few consecutive failures, so an expiring token no longer stops updates.
  But if the stored credentials are genuinely wrong - a changed password, say -
  nothing prompts you to fix them; the loop just keeps failing in the log.
* **Single device per account assumed.** `device/list` is read once at setup and
  only the first device is used; multi-device accounts aren't handled.
* Error messages are hardcoded English rather than translation keys.

## Contributing

**Before you spend time on anything here, read this: I make no guarantee to merge
your change, to add anything you ask for, or to keep any of it working.** I might
merge a pull request the day it arrives, or leave it open indefinitely, or decide
the integration should not grow that feature at all. None of that is a judgement
on the work - it is a hobby project in my house and I will not always have the
time or interest. Open the PR if you want to, but open it on the understanding
that it may sit there. Forking costs you nothing and owes you nothing.

With that said, two things would genuinely help.

### Confirming another model

Everything here was worked out from a PowerRoam 1200W. If you have a different
one, the quickest way to find out what it does is over Bluetooth - no account, no
proxy, no patched APK:

```bash
pip install bleak
python scripts/hardware_check.py
```

It only reads. It scans, dumps the GATT tree, listens to whatever your unit
pushes, asks for the serial and version, and prints a report. Add `--flashlight`
and it will also blink the light, which proves the write path without touching
anything that might have a load on it. It cannot switch an AC, DC or USB output,
and it does not go near the firmware update path.

The useful part of that report is the **UNKNOWN opcodes** list - things your model
sends that this integration does not recognise - and whether the switch block is
the same length. Paste the whole thing into an issue.

If you would rather not run a script, the integration can show you the same thing from
inside Home Assistant: enable the [raw-value sensors](#troubleshooting-sensors-disabled-by-default)
that apply, and attach the [diagnostics download](#diagnostics) to an issue. It lists
every opcode (or cloud field) your unit sends that nothing here recognises, with the
latest payload of each, and your account and serial are redacted.

> If your unit reports a **different length switch block**, do not write switches
> on it until the layout is understood. The 1200W already uses two different field
> layouts for that one opcode and getting it wrong silently changes settings you
> did not touch - see [the `0x16` section](#bluetooth) for what that looks like.

### Adding one of the settings above

Those need the cloud side, which means capturing the app's own traffic: proxy it
(e.g. mitmproxy) through a system-trusted CA, toggle the control in question, and
report what the `map` key and value turned out to be. No live device access is
needed to review that - it is a one-line addition to `const.py`.

## Tests

```bash
pip install pytest aiohttp cryptography
python -m pytest -v
```

`tests/` runs the pure-Python parts - the BLE codec, the telemetry frame parser, the
power-to-energy integrator and the RSA encryption used at login - with no network, no hardware and no Home
Assistant. The BLE tests run against byte strings captured from a real PowerRoam, so
they are regression tests against the device rather than against the reverse
engineered app bundle alone. The cloud parser is tested against a synthetic sample
frame
(`docs/sample_telemetry_frame.json`, shaped like a real capture but with fictional
device identifiers), with no network, no Home Assistant, and no credentials.

`tests_ha/` runs the config flow, the entities each transport creates, the diagnostics
download and the Bluetooth transport's own logic through Home Assistant itself using
`pytest-homeassistant-custom-component`. **That harness does not work on Windows** -
its autouse fixtures need a socketpair that `pytest-socket` blocks - so those run on
Linux in CI. See `tests_ha/README.md`.

CI also runs `ruff check`, `ruff format --check`, Home Assistant's `hassfest`, and
the HACS validation action.

## How this was built, and what to expect from it

Most of the work here - reverse engineering the cloud protocol from a proxied capture
of the UGREEN app, decoding the Bluetooth protocol from the app bundle and confirming
it frame by frame against real hardware, writing the integration and its tests, and
this README - was done by **Claude**, Anthropic's AI assistant. I directed it, made the calls it asked me to
make, tested against my own device, and I run the result at home. I am not presenting
it as my own unaided work.

**I make no ownership claim over any of it.** MIT licensed, take it, fork it, do what
you like. Nothing here is UGREEN's, endorsed by UGREEN, or affiliated with them.

**There is no promise of support.** This scratched an itch in my house. I may fix
things, I may not, and I may lose interest entirely. It talks to an undocumented API
that UGREEN can break whenever they like, and if that happens I make no commitment to
chase it. Issues and pull requests are welcome, but please treat a response as a
favour rather than an expectation.

If that is not a footing you are comfortable relying on, fork it - genuinely, that is
the sensible move for anything you actually depend on.

## Licence

MIT.
