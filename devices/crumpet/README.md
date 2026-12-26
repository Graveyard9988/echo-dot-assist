# Echo Dot 3 Refresh · C78MP8 · crumpet

**Hardware definitions only.** There is no validated installation path in this branch. The D9N29T Dot 3 and the 36EBT3 clock model are different devices. Do not use their boot images or an installer for another product.

[PR #331](https://github.com/Gamer92000/echo-dot-assist/pull/331) supplied four inputs.

| File | What it records |
|---|---|
| [device.conf](device.conf) | Product, NS6575 firmware family, service names and LED frame path |
| [board.c](board.c) | Buttons, privacy input, wake model, sensor and ring paths, with provisional volume and latency values |
| [device.mk](device.mk) | ARM Android API 24 target, mixer and Pryon backends, shared library names |
| [probe.md5](probe.md5) | Expected fingerprints of the mixer, PuffinApp and three libraries for comparison |

Run `cc -fsyntax-only -Isrc/hassmic devices/crumpet/board.c` from the repository root to check the board initializer. The earlier test link used Brownie stand-ins. It cannot establish that Crumpet exports those symbols or that the firmware matches.

Before calling this installable, establish an exact firmware file and checksum, verify the probe results and library interfaces on the target, prepare matching stubs and document installation and recovery. Hardware checks should cover privacy mute, wake, audio in both directions, volume, LED output, Wi-Fi reconnection and a reboot. Record the board revision and firmware alongside the results.
