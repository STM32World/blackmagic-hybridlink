# Black Magic Debug for hybridlink probes

This repository is an **unofficial downstream build** of
[Black Magic Debug](https://codeberg.org/blackmagic-debug/blackmagic), maintained by STM32World.
It is not affiliated with or supported by the Black Magic Debug project or 1BitSquared. Please report
problems with this build here, never upstream.

It runs Black Magic Debug's `stlink` platform on STM32F103 probes that use the
[hybridlink](https://github.com/STM32World/hybridlink) bootloader: the STM32World/Current Makers
Jolt Connect and Streamline Connect, and the ST-Link/V2-1 found on early Nucleo boards. hybridlink
and Black Magic Debug can then be swapped over USB, without an SWD programmer.

## Changes against upstream

- `src/platforms/stlink/stlink_common.c`: before a reset into the bootloader (DFU detach), write
  hybridlink's RAM mailbox (`0xD0F0B007` and its complement at RAM top − 16 bytes), so the hybridlink
  bootloader stays in DFU instead of starting the application again.
- `cross-file/hybridlink.ini`: `stlink` platform, linked at `0x08004000` (`bmd_bootloader = false`),
  targets Cortex-M, STM32 and RP2040/RP2350.
- `.github/workflows/hybridlink.yml`: builds the firmware and attaches it to releases.

The `hybridlink` branch is upstream `main` plus these commits.

## Switching

From hybridlink to Black Magic Debug (hybridlink 0.9.8 or later):

    hybridlink update blackmagic_hybridlink_firmware.bin

The probe then appears as `1d50:6018` with the same serial number: a GDB server on the first
serial port, the target UART on the second.

Back to hybridlink:

    dfu-util -e -d 1d50:6018
    hybridlink update app.bin

`dfu-util` reports "error detaching" because the probe resets before it answers; that is expected.

## Building

    meson setup build --cross-file cross-file/hybridlink.ini
    meson compile -C build

The image is `build/blackmagic_stlink_firmware.bin`. More target families can be added with
`-Dtargets=...`; the application area above the bootloader is 112 KiB.

## License

Black Magic Debug is GPLv3 or later (`LICENSE`, the same text as upstream's `COPYING`), and so is
this build. A few files are under BSD-3-Clause or MIT (`COPYING-BSD`, `COPYING-MIT`) as marked in
their headers. The hybridlink firmware itself is a
separate MIT-licensed program; the two are never linked together.
