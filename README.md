# t515-os-releases

Unofficial Android 17 images for the Samsung Galaxy Tab A 10.1 LTE (2019), model **SM-T515**.

Built from AOSP `android17-qpr2-release` with [TrebleDroid](https://github.com/TrebleDroid), and trimmed for this tablet.

**[Download from Releases](https://github.com/krashkanter/t515-os-releases/releases)**

| Release | Status |
| --- | --- |
| `build-20261225` | Pre-release. Smaller set of system apps, Brave browser. Not booted on a tablet yet. |
| `build-20261220` | Stable. Start here. |

## Before you flash

- For the **SM-T515 only**. Do not flash these on any other model, including the Wi-Fi SM-T510.
- The bootloader must be unlocked.
- Back up your data. Coming from Samsung's software or a build signed with other keys, you need a factory reset.
- Keep Samsung's stock firmware for your tablet at hand, so you can go back.

You flash at your own risk.

## Install

1. Download the `AP_SM-T515_Android17_<date>.tar.md5` file and `SHA256SUMS` from the release.
2. Check the download against `SHA256SUMS`:
   - Windows: `certutil -hashfile <file> SHA256`
   - Linux: `sha256sum -c SHA256SUMS`
   - macOS: `shasum -a 256 -c SHA256SUMS`
3. Start the tablet in Download mode and connect it to the PC.
4. In Odin, put the file in the **AP** slot and leave the other slots empty. Press Start.
5. If this is your first install, do a factory reset from recovery.

Each package contains `boot.img`, `system.img` and `vbmeta.img`.

## Sources

- Android: [AOSP](https://source.android.com) `android17-qpr2-release` and [TrebleDroid](https://github.com/TrebleDroid)
- Kernel (GPL-2.0): 4.4.177, used by both releases. Base: [timyr5261-sudo/sm-t515-kernel-source](https://github.com/timyr5261-sudo/sm-t515-kernel-source) at `083d4d5bc306e3d71b17af266e64566d230f4833`. The changes and the build configuration are in [`kernel/`](kernel).

To get the exact kernel source:

```sh
git clone https://github.com/timyr5261-sudo/sm-t515-kernel-source
cd sm-t515-kernel-source
git checkout 083d4d5bc306e3d71b17af266e64566d230f4833
git am ../t515-os-releases/kernel/*.patch
cp ../t515-os-releases/kernel/out.config .config
```

The patch adds double tap to wake, starts Android when the tablet is plugged in while off, always unpacks the boot ramdisk, and turns off Samsung's hypervisor protection (RKP/KDP).

Not affiliated with Samsung or Google.
