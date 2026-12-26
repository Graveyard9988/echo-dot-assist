# Echo Dot Assist on the Graveyard9988 integration branch

[فارسی](FORK.fa.md) · [Model directory](../devices/README.md) · [Build and test](../DEVELOPMENT.md) · [Security](SECURITY.md)

This guide covers [the combined source at aee26f9e](https://github.com/Graveyard9988/echo-dot-assist/commit/aee26f9e14f63711b4b03e3bf69ebb6a2cb481d8), including [the earlier Dot 4 changes](https://github.com/Graveyard9988/echo-dot-assist/commit/c0a66ac26ed889fd1637b1c108e11e440e18b885). The branch name still mentions only the Dot 4. The table below describes the additional models too.

**Before installing** check the label, codename and firmware against the linked device page. A successful compile checks the software interfaces. It cannot check physical wiring, the boot process, microphone tuning or your board revision. Reports of working hardware on the device pages belong to the original ports. No physical Echo was used to verify this combined revision.

## Choose the correct device

| Device and label | Source profile | Installation and limits |
|---|---|---|
| Echo Dot 4, B7W64E | [brownie](../devices/brownie/README.md) · NS6575 / 8349 | Model-specific firebreak layer. The ring reads a table for the detected LED driver. No clock. |
| Echo Dot 4 with clock, B7W644 | [ganache](../devices/ganache/README.md) · NS6575 / 8349 | Separate layer. The four-digit driver targets LP5036. IS31FL3246 and AW21036 clock revisions remain unverified and unsupported by this driver. |
| Echo Dot 5 with clock, C4E8S3 | [cheesecake](../devices/cheesecake/README.md) · NS65751 / 8888 | Separate layer. Three AW21036 chips drive the 107-dot matrix. Volume and latency use the Dot 5 profile. |
| Echo Spot 1, VN94DQ | [rook](../devices/rook/README.md) · LVY48F / 690918120 | Android 5.1.1, API 22, boot installation. The round screen shows a band. Bluetooth and the Wi-Fi motion module are unavailable. |
| Echo 1 on EchoRoot | [misto](../devices/misto/README.md) | Experimental Linux port. Use its own Wi-Fi, build and installation instructions. It has no Android device.conf. |
| Echo Dot 3 Refresh, C78MP8 | [crumpet](../devices/crumpet/README.md) · NS6575 | Definitions only. No validated installer, complete firmware pin or device-specific stub set. Do not install the D9N29T image. |

For an already accessible Android device, these read-only checks help distinguish similar models. Compare the device and build with the profile before choosing files.

```sh
adb shell getprop ro.product.device
adb shell getprop ro.build.display.id
adb shell getprop ro.build.version.incremental
```

A checkout does not install anything. The upstream wiki, release assets and built-in update channel may contain different code. A filename alone cannot identify this revision. Keep a record of the current working version and follow the device's recovery instructions before replacing it. See [updates](wiki/Updates.md) and [reset and undo](wiki/Reset-and-undo.md).

## Two assistants on one Echo

Gemini Live is off by default. Keep it off if the microphone must stay on your own network. Home Assistant's own voice pipeline can also use external services, depending on your configuration.

1. Confirm that Home Assistant answers normally and the Echo has the correct time. Configure two distinct [locally detected wake words](wiki/Wake-words.md).
2. Open **Wake word → Gemini Live → Set up…** on the approved settings page. Enable Gemini and select one slot. The default is **Wake word 2**, leaving **Wake word 1** with Assist.
3. Enter your own API key. The code defaults to model `gemini-live-1` and voice `Puck`. These are client defaults. Check model access with your provider if setup fails. Optional instructions are part of the remote session.
4. Save, then try each phrase separately. A Gemini turn can show **Connecting…**, **Listening**, **Thinking…** and **Speaking**. **Ready** alone does not prove that Google accepted the key. Confirm that the other phrase still triggers the expected Home Assistant action.
5. To pause routing, clear **Enable Gemini Live** and save. **Disabled** means a key remains stored. **Remove key** clears it on the Echo. **Not configured** means no key is set. Revoke a disclosed key with the provider as well.

The selected local wake event routes that turn directly to Google. The other slot continues to use Home Assistant. A button press does not select the Gemini slot. The client sends 16 kHz mono microphone audio and plays a 24 kHz voice reply. Gemini requires internet access even when Home Assistant is disconnected. If the remote service fails, use the Assist phrase explicitly.

For connection errors check the clock, DNS, outbound TLS access to `generativelanguage.googleapis.com`, model name and account access. Share only the status and redacted error. The [security notes](SECURITY.md) explain which data leaves the Echo.

## Which display controls apply?

### Ganache

The display shows `--:--` before synchronization. Check the Home Assistant connection and time zone if the time is absent or offset. The speech locale selects the 12/24-hour convention. **LED brightness** also controls the clock, including automatic changes. Zero makes it dark. Try a fixed nonzero level first.

The service grants access to the frame and, when available, module brightness. A missing brightness grant can leave only frame dimming. The writer avoids starting a second thread while a previous shutdown is pending. If a restart leaves the display dark, check the clock log and board revision before changing anything.

### Cheesecake

Open **Lights** in settings. These controls belong to the matrix driver.

| Control | How to check it |
|---|---|
| Clock display | Turn the matrix on before testing text or brightness. |
| Clock brightness | Set a manual level from 0 to 100 percent. |
| Clock auto brightness | Available when the room light sensor returns a reading. Turn it off for a manual comparison. |
| Clock face | Choose clock or temperature. The temperature view needs a retained value. Without one it shows time. |
| Timers on the clock | Start a short timer and check the countdown. |
| 12-hour clock | Switch between the 24-hour and 12-hour display. |
| Weather answers on the clock | Test an English weather response. Recognition depends on the wording. |

In Home Assistant **Developer Tools → Actions**, select the action ending in `_clock_show` for this Echo. Replace the example action name with the one actually listed.

```yaml
action: esphome.kitchen_clock_show
data:
  text: "21°C"
  hold: 8
```

A positive hold is in seconds. Set **Clock face** to temperature and send a value with `hold: 0` to alternate it with the time at five-second intervals. Send a new value when the sensor changes. The display accepts numbers, a minus sign, decimal point, degree sign, C/F and icons named `sun`, `cloud`, `partly`, `rain`, `storm`, `snow` and `fog`. Try a single number if a combined message is too wide.

### Brownie and the two clock models

The Dot 4 ring reader allows 256 KiB for the stock table and retries the service copy when parsing fails. If the ring stays dark, distinguish the ring driver from the clock driver. Check for **no brightness table** in the log and verify the model's profile. The fork keeps the existing hassmic SELinux domain. No global permission change is required.

## Audio and resource use

- **FLAC announcements and media.** Send a short mono or stereo FLAC from a URL the Echo can reach. Native FLAC, WAV and MP3 are accepted by the ESPHome media path. An Ogg container or six-channel FLAC fails even when the file extension looks correct. Check the actual HTTP response and whether the server requires a login. See [music and volume](wiki/Music-and-volume.md).
- **Kernel Samepage Merging.** On Android satellite startup the service writes 0 to `/sys/kernel/mm/ksm/run` when present. This stops scanning and keeps existing merged pages. The setting affects the system, not just hassmic. On an accessible device, read it with `adb shell cat /sys/kernel/mm/ksm/run`. A missing file means the kernel does not expose this control. The original Dot 2 measurement cannot predict the effect on another model.
- **Misto.** The port uses EchoRoot audio services. Its light reading is a raw ADC count. The remote microphone button can start Assist with local wake enabled. If audio input fails, check the [port's microphone and Wi-Fi notes](../devices/misto/README.md) before applying Android advice.

## Reproduce the checks

Use the toolchain and dependencies in [Development](../DEVELOPMENT.md). Run from the checkout root. Keep build logs separate for each device. These commands build the daemon only and do not flash an Echo.

```sh
git clone --branch fix/dot4-brownie-ganache https://github.com/Graveyard9988/echo-dot-assist.git
cd echo-dot-assist
git rev-parse HEAD
uv sync --locked
make build/hassmic-host
make unit-misto_remote unit-stockreset unit-ringlive unit-segclock unit-avahi
sh tests/unit/misto_eq_test.sh
python3 tests/overlay_test.py
.venv/bin/python tests/fake_gemini.py
.venv/bin/python tests/fake_ha_esphome.py
for device in brownie ganache cheesecake rook
do
  make DEVICE="$device" STUBS=1 "build/$device/hassmic" || exit 1
done
```

| Check on the integrated code | Result and boundary |
|---|---|
| Android NDK r21e | ARM daemon linked for Brownie, Ganache, Cheesecake and Rook with stand-in libraries. No release bundle or installation was verified. |
| Misto | Linux x86-64 host link, remote and equalizer tests passed. The target requires ARM musl and static Opus and zlib. |
| Crumpet | Board syntax and a provisional ARM link using Brownie stubs only. No ABI or boot compatibility conclusion. |
| Gemini | Local mock WebSocket exchange passed. No real credential, Google session or live audio quality test. |
| ESPHome | Simulated Home Assistant played a streamed 48 kHz FLAC and a tagged file with a large seek table. Six channels were rejected as expected. |
| Integration | Overlay, ring, clock, stock reset and installation-script checks passed. The earlier Dot 4 run encountered a host socket restriction in ledc. The full suite was not rerun on the seven-PR merge. |

For a useful issue report include the commit, label, codename, firmware, installation method, expected behavior, observed behavior and one redacted log excerpt. Never attach state directories, credentials, private recordings or a complete firmware image.

## Source changes

| Upstream discussion | What this branch carries |
|---|---|
| [#307](https://github.com/Gamer92000/echo-dot-assist/pull/307) | Brownie uses the newer upstream port with a fallback for malformed LED tables. The closed patch's global SELinux change was excluded. |
| [#436](https://github.com/Gamer92000/echo-dot-assist/pull/436) | Ganache, segmented clock, shutdown recovery and stock reset handling. |
| [#439](https://github.com/Gamer92000/echo-dot-assist/pull/439) | Optional Gemini Live routing and the mock server test. |
| [#322](https://github.com/Gamer92000/echo-dot-assist/pull/322) | Cheesecake matrix, display service handover and reset handling. |
| [#229](https://github.com/Gamer92000/echo-dot-assist/pull/229) | Misto with the current audio close and ring interfaces. |
| [#210](https://github.com/Gamer92000/echo-dot-assist/pull/210) | Rook and compatibility code for Android 5.1. |
| [#281](https://github.com/Gamer92000/echo-dot-assist/pull/281) | FLAC streaming and media regression cases. |
| [#292](https://github.com/Gamer92000/echo-dot-assist/pull/292) | Stop KSM scanning on satellite startup. |
| [#331](https://github.com/Gamer92000/echo-dot-assist/pull/331) | Initial Crumpet board, configuration, build variables and probe hashes. |
