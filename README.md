# M10 Surftablet 🌍

An old BQ Aquaris M10 FHD (10 inch, 2 GB RAM) becomes a lean browsing tablet for the home network: fast, secure, with as few apps as possible.

**Status (2026-11-17):** LineageOS 15.1 is running as a trial, with Firefox (Fennec) plus uBlock Origin, F-Droid and KeePassDX. H.264 video runs on the video chip, ads are blocked in the browser and system-wide. Screen lock and turning off debugging are still to be done.

## Why LineageOS?

The last original firmware stops at Android 6, where no browser gets updates any more. The unofficial LineageOS 15.1 (Android 8.1) is the only way to a current Firefox. The price: a build from 2021, SELinux only in permissive mode, an unlocked bootloader and a kernel without updates. That is why the tablet is meant for the home network only, without accounts and without banking.

## What is set up

| Area | What |
|---|---|
| System | LineageOS 15.1 of 2021-09-06, no Google services, 14 bundled apps disabled |
| Browser | Fennec (Firefox from F-Droid) with uBlock Origin, bookmarks for Netflix, YouTube, ARD and ZDF |
| Ads | additionally the [StevenBlack/hosts](https://github.com/StevenBlack/hosts) block list as `/system/etc/hosts` |
| Speed | video chip fixed (missing vendor library, device permissions) and 768 MB zram, files in [`werkzeug/`](werkzeug/) |
| Passwords | KeePassDX |

## Maintenance

- **Update apps:** refresh the repositories in F-Droid; on Android 8, updates for Fennec and F-Droid have to be confirmed one by one.
- **Update the block list** (needs root access set to "ADB only"):

  ```bash
  curl -sSfL -o hosts https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts
  adb root
  adb push hosts /data/local/tmp/hosts
  adb shell "mount -o rw,remount /system && cp /data/local/tmp/hosts /system/etc/hosts && chmod 644 /system/etc/hosts && chcon u:object_r:system_file:s0 /system/etc/hosts && mount -o ro,remount /system && rm /data/local/tmp/hosts"
  ```

- **A site does not work:** first turn off uBlock for that site, then look up the address in the block list.
- **Back to the original:** the complete storage is backed up (outside the repository); the original firmware is available at [bq-mtk/firmware_collection](https://github.com/bq-mtk/firmware_collection).

## Still to do

1. Create a database with a master password in KeePassDX.
2. Set a screen lock.
3. Turn off root access and USB debugging in the developer options. As long as debugging is on, anyone with a USB cable has full access.

How everything was researched, installed, fixed and backed up (with sources, commands and pitfalls): [docs/protokoll.md](docs/protokoll.md) (German).
