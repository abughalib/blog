---
date:
    created: 2026-11-28
    updated: 2026-11-28
categories:
    - Android
    - Security
    - Embedded
tags:
    - ZTE F50
    - B16
    - B09
    - Magisk
    - TrustOS
    - Debian 13
---

# ZTE F50 (MU300) Part 2: Why `B16` Blocked Root, the 10-Second ADB Cycle, and Downgrading to `B09`

*Tested end-to-end on **Debian 13 (Trixie) `x86_64`**.*

> **Series Navigation**
>
> - **[Part 1](zte_f50_part1_unbrick_brom_linux.md):** Hardware overview, 1.8V test point, Debian 13 `spd_dump` build, `LIBUSB_ERROR_TIMEOUT` fixes, and unbricking
> - **Part 2 (this page):** The `B16` 10-second ADB debug cycle, why `B16` stayed `verifiedbootstate=green`, downgrading `B16 -> B09`, and rooting with Magisk Canary `28103` + `scrcpy --no-audio`
> - **[Part 3](zte_f50_part3_openwrt_mu300_32gb.md):** Installing OpenWrt `25.12.6` + MU300 control panel on the 32 GB variant
> - **Companion Linux Toolkit:** [`abughalib/zte-f50-linux`](https://github.com/abughalib/zte-f50-linux)

---

## 1. Checking the Restored Firmware: `F50_FLYMODEM_ZYV1.0.0B16`

Once the F50 unbricked and booted (`19d2:1353`), the ZTE web panel (`http://192.168.0.1/`) showed that my April 2026 backup was running **`F50_FLYMODEM_ZYV1.0.0B16`** (Android 13, security patch `2025-10`).

Before downgrading, we investigated whether `mu300-linux` (which only requires *rooted Android + either an unlocked bootloader or a patched TrustOS*) could be installed directly on `B16`. **It couldn't** — and documenting everything that failed on `B16` saves hours of guesswork.

<!-- more -->

---

## 2. The `B16` ADB Debug Cycle (10-Second Auto-Disconnect)

On `B09`, enabling USB debugging at `http://192.168.0.1/index.html#usb_port` keeps ADB available across use.

On **`B16`**, it behaves completely differently:
1. By default, the F50 enumerates as `19d2:1353` (RNDIS only — `adb devices` is empty).
2. When you log into `http://192.168.0.1/`, open `http://192.168.0.1/index.html#usb_port`, and toggle **USB debugging** on, `adb devices` shows `320836900511    device` — **but only for ~10 seconds** before `B16` automatically detaches ADB again!

### Workaround: Catching the 10-Second Window

To monitor the window and run single commands before ADB drops, use [`adb-watch.sh`](https://github.com/abughalib/zte-f50-linux/blob/main/adb-watch.sh) in one terminal and `adb wait-for-device` in another:

```bash
# Terminal 1: watch ADB appear/disappear every 0.5s
./adb-watch.sh

# Terminal 2: arm the command BEFORE toggling #usb_port in the browser
adb wait-for-device && adb reboot autodloader
```

Using `adb wait-for-device && adb reboot autodloader` drops the F50 straight into `1782:4d00` BROM mode within 1 second — avoiding having to physically short the 1.8V test point every time while Android still boots.

---

## 3. Everything We Tried on `B16` (and Why It Failed)

### Attempt A: `CVE-2022-38694` Bootloader Unlock (`fdl2-cboot.bin` + `spl-unlock.bin`)

From [`Daniel-Hwang/U20-F50`](https://github.com/Daniel-Hwang/U20-F50), we ported the 3-stage BROM unlock sequence into [`unlock-bl-linux.sh`](https://github.com/abughalib/zte-f50-linux/blob/main/unlock-bl-linux.sh):

1. **Generating `spl-unlock.bin` on Debian 13:** `gen_spl-unlock.exe` is a 32-bit Windows binary, so stock 64-bit `wine` failed with `wine32 is missing` (`c0000135`). Running `gen_spl-unlock.exe splloader.bin` inside **Bottles** (`WinExp` bottle) succeeded (`0xff88`) and produced the 64 KB `spl-unlock.bin`.
2. **Stage 1 (`fdl2-cboot.bin`):** Erased `splloader`/`splloader_bak` and wrote `fdl2-cboot.bin` to `uboot` (required `timeout 5000` so the final `51512`-byte chunk at `96.6%` didn't time out).
3. **Stage 2 (`spl-unlock.bin`):** Executed `spl-unlock.bin` at `0x65000800`. Note that `spd_dump` prints:
   ```text
   EXEC FDL1
   send: check baud
   usb_recv failed : LIBUSB_ERROR_TIMEOUT
   CHECK_BAUD FAIL
   usb_send failed : LIBUSB_ERROR_IO
   ```
   **This is expected!** `spl-unlock.bin` is an SRAM payload, not FDL1 — it writes the unlock token and immediately reboots the SoC back to BROM (`1782:4d00`).
4. **Stage 3 (Verification):** Reading `miscdata` at offset `8192` confirmed a non-zero 48-byte unlock signature (`2d 89 f8 6b a2 e3 ...`).

**Why it still failed on `B16`:** After restoring `splloader` + `uboot_a` and wiping `userdata`, `B16` booted — and reported:

```bash
adb wait-for-device && adb shell getprop ro.boot.verifiedbootstate
# green
```

### Attempt B: Flashing `uboot_eng.bin` + `fastboot`

Next, we flashed `uboot_eng.bin` (factory-signed engineering U-Boot from `U20-F50`) to `uboot_a`:
- `uboot_eng.bin` booted cleanly on `B16`, and `adb reboot bootloader` entered `fastboot`!
- However:
  - `fastboot getvar unlocked` returned empty.
  - `fastboot flashing unlock` returned `FAILED (remote: 'unknown cmd.')`.
  - `fastboot boot new-boot.img` returned `OKAY`, **but silently fell back to stock `boot_a`** (checked via `/debug_ramdisk` and `/sbin`, which had `2025-10-30` timestamps and no Magisk).
  - `ro.boot.verifiedbootstate` remained `green`.

### Attempt C: Patching `B16` `boot_a.bin` Locally on Debian with Magisk v31.1 + `verity 0`

We extracted `lib/x86_64/libmagiskboot.so`, `assets/boot_patch.sh`, `lib/arm64-v8a/libmagisk.so`, `libmagiskinit.so`, and `libinit-ld.so` directly from `Magisk-v31.1.apk` and patched `B16`'s `boot_a.bin` (`HEADER_VER [4]`, `lz4_legacy` ramdisk, OS `13.0.0`) locally on Debian `x86_64`:

```bash
BOOTMODE=false KEEPVERITY=true KEEPFORCEENCRYPT=true sh ./boot_patch.sh .../boot_a.bin
```

Flashing `new-boot.img` to `boot_a` (even after running `spd_dump` `verity 0` on `vbmeta_a`) caused the F50 to reject `boot_a` and halt into **`1782:4d00 Spreadtrum Communications Inc. Sprd Gadget Serial`** — because `spd_dump`'s `verity 0` only sets `HASHTREE_DISABLED` (`0x01` at `vbmeta` offset `0x7B`), and **`B16`'s `trustos_a` still enforces `boot_a` signature verification (`green`)**.

> **CRITICAL WARNING:** Do **not** flash `B09`'s patched `trustos` (`f50b09_t.bin` / `out_tos.bin`) onto `B16` firmware! `trustos` is verified together with `sml`, `uboot`, and `vbmeta` as one matched chain per firmware build.

---

## 4. Downgrading `B16` → `B09` Safely

To get working root + `trustos` patch compatibility for `mu300-linux`, the clean path is a full firmware downgrade to **`F50_FLYMODEM_ZYV1.0.0B09`**.

### Where the `B09` Package Lives

The `zte-f50-b09/` partition images and matching root files are distributed in the [`releasev1` asset of `dikeckaan/zte-f50-toolkit`](https://github.com/dikeckaan/zte-f50-toolkit/releases/tag/releasev1) (`f50-downgrade-unlock-modempatch.zip`, `~975 MB`), containing:
- `zte-f50-b09/` — stock `B09` partition `.bin` files (`super.bin`, `boot_a.bin`, `trustos_a.bin`, `uboot_a.bin`, `splloader.bin`, `nr_modem_a.bin`, `vbmeta*`, etc.)
- `bin/f50b09_t.bin` — patched `B09` `trustos` (`5,178,856` bytes)
- `bin/magiskf50b09.img` — pre-patched Magisk `boot` image for `B09` (`64 MiB`)

### Important `B09` Downgrade Details

1. **Preserving NV/Calibration:** `zte-f50-b09/` omits `prodnv`, `calinv`, `nr_fixnv*`, and `nr_runtimenv*`, so your unit's unique RF calibration and IMEI remain untouched.
2. **A/B Slot & `super` Metadata:** In `B09`, `super.bin` contains the Android logical partitions configured for **Slot A**, and on the F50 some FDL writes to `_a` partitions mirror across slots. Using `spd_dump`'s `write_parts` (which reads `misc.bin`, sets Slot A active, flashes `splloader`, `uboot_a`, `vbmeta*`, `_a` partitions, `super`, and `metadata`) followed by `e userdata` and `reset` matches `flash-rom_shortcircuit.bat`.

Run [`flash-b09-linux.sh`](https://github.com/abughalib/zte-f50-linux/blob/main/flash-b09-linux.sh):

```bash
cd ~/Projects/zte-f50-linux
# Start first, type FLASH, then plug F50 in BROM mode (1782:4d00 iWHALE2)
./flash-b09-linux.sh /path/to/zte-f50-b09
```

Once it boots (`~1–2` minutes), toggle `#usb_port` once. On **`B09`**, **ADB stays connected permanently** without the 10-second `B16` cutoff!

---

## 5. Rooting `B09` (and Fixing Two Subtle Magisk / `scrcpy` Issues)

Flash the matching `B09` patched `trustos` and Magisk boot image using [`flash-root-linux.sh`](https://github.com/abughalib/zte-f50-linux/blob/main/flash-root-linux.sh):

```bash
# Drop into BROM first: adb wait-for-device && adb reboot autodloader
cd ~/Projects/zte-f50-linux
./flash-root-linux.sh --b09 /path/to/bin/f50b09_t.bin /path/to/bin/magiskf50b09.img
```

### Issue 1: `su: inaccessible or not found` & APK Version Mismatch

Even after booting `magiskf50b09.img`, running `su` in `adb shell` initially fails:

```text
MU300:/ $ su
/system/bin/sh: su: inaccessible or not found
```

And if you install a newer Magisk app like `Magisk-v31.1.apk`, it detects a version mismatch with `magiskf50b09.img` (which is **Magisk Canary `28103`**) and prompts to reflash `boot_a` — **don't let v31.1 overwrite `magiskf50b09.img`**.

**Fix:** Install the **matching Magisk Canary `28103`** APK (`-r -d` allows downgrade if v31.1 was installed):

```bash
curl -L -o Magisk-28103.apk \
  "https://github.com/topjohnwu/Magisk/releases/download/canary-28103/app-release.apk"
adb install -r -d Magisk-28103.apk
```

### Issue 2: `scrcpy` Crashing on Headless F50 (`Cannot create AudioRecord`)

Because the F50 has no screen, you need `scrcpy` to open Magisk's UI and tap **OK** on *"Requires Additional Setup"* (which populates `/data/adb/magisk` and reboots) and **Grant** on the Superuser dialog.

Running `scrcpy` normally on Debian 13 crashes immediately:

```text
ERROR: Demuxer 'audio': stream configuration error on the device
java.lang.UnsupportedOperationException: Cannot create AudioRecord
Killed
```

The F50 has no audio capture hardware.

**Fix:** Always pass **`--no-audio`**:

```bash
adb shell input keyevent KEYCODE_WAKEUP
adb shell am start -n com.topjohnwu.magisk/.ui.MainActivity
scrcpy --no-audio
```

1. In the `scrcpy` window, click **OK** on *"Requires Additional Setup"* and wait for the F50 to reboot.
2. After reboot, run `adb shell` → `su` (or `adb shell su -c id`) and click **Grant** in `scrcpy --no-audio` if prompted.

```text
MU300:/ $ su
MU300:/ # id
uid=0(root) gid=0(root) groups=0(root) context=u:r:magisk:s0
```

We now have stable ADB + full `root` on `B09` with patched `trustos`!

---

**Previous:** [Part 1 — Hardware Test Point & BROM Unbricking](zte_f50_part1_unbrick_brom_linux.md)
**Next:** [Part 3 — Installing OpenWrt `25.12.6` + MU300 Panel on the 32 GB Variant](zte_f50_part3_openwrt_mu300_32gb.md)
