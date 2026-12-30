# TWRP device tree — Samsung Galaxy A03 (SM-A035F / a03)

Unofficial TWRP device tree for the Samsung Galaxy A03, built against the
stock firmware **A035FXXS9CYG1** (bootloader binary 9, Android 13,
One UI Core 5.1, region XID).

> This is **not** an official TeamWin build. There is no official TWRP for
> this device. This tree is a community port prepared so it can be tested
> and, if it proves stable on real hardware, submitted upstream later.

## Status: UNTESTED / NOT STABLE

Nothing here has been proven on a real phone yet:

- [ ] Boots into TWRP
- [ ] Touchscreen works
- [ ] Display / brightness
- [ ] MTP and ADB
- [ ] MicroSD and USB-OTG
- [ ] Backup and restore
- [ ] Decrypting /data (crypto is currently disabled in BoardConfig)
- [ ] Flashing zip / image files

Do not flash this on a phone you depend on. Keep the stock firmware
(A035FXXS9CYG1, binary 9) and a stock recovery image ready as the way back.

## Device facts used by this tree

| Item | Value | Source |
| --- | --- | --- |
| Model | SM-A035F | stock firmware |
| Codename | a03 | stock build.prop |
| SoC | Unisoc UMS9230 (T616) | stock firmware |
| Board | ums9230_25c10 | init.recovery.ums9230_25c10.rc |
| Kernel | 4.14.199-27193134-abA035FXXS9CYG1 | prebuilt from stock recovery |
| Boot header | v2, page size 2048 | stock recovery.img |
| Kernel offset | 0x00008000 | stock recovery.img |
| Ramdisk offset | 0x01000000 | stock recovery.img |
| DTB offset | 0x01f00000 | stock recovery.img |
| Recovery partition | 64 MiB (67108864 bytes) | stock recovery.img size |

The prebuilt kernel, dtb and recovery_dtbo in `prebuilt/` are extracted
unchanged from the stock A035FXXS9CYG1 recovery image. The partition table
in `recovery.fstab` is the stock one.

## Build

GitHub Actions: run the **Build TWRP A03** workflow manually
(`workflow_dispatch`). It syncs the TWRP minimal manifest `twrp-12.1`,
places this tree at `device/samsung/a03`, builds `recoveryimage`, and
uploads `recovery.img` plus an Odin-flashable `.tar` as an artifact.

Local build:

```bash
repo init --depth=1 -u https://github.com/minimal-manifest-twrp/platform_manifest_twrp_aosp.git -b twrp-12.1
repo sync -c -j4
# place this tree at device/samsung/a03
export ALLOW_MISSING_DEPENDENCIES=true
source build/envsetup.sh
lunch twrp_a03-eng
mka recoveryimage
```

## Flashing (only after testing, at your own risk)

Requirements: unlocked bootloader (unlocking wipes all data), PC with Odin,
USB data cable, full backup, stock firmware ready.

1. Power off, hold Volume Up + Volume Down, connect USB, press Volume Up
   to enter Download Mode.
2. Odin: put the `.tar` in the **AP** slot, uncheck Auto Reboot, Start.
3. When it passes, hold Power + Volume Up to boot straight into recovery.
4. If it does not boot, flash the stock recovery / stock firmware back
   with Odin. A patched/disabled vbmeta may be required before a custom
   recovery boots on Samsung devices.

## Credits

- TeamWin / TWRP project for the recovery source.
- Samsung stock firmware A035FXXS9CYG1 for kernel, dtb, dtbo and fstab.
- Existing community recovery work for SM-A035F used as a reference for
  partition layout and board naming.
