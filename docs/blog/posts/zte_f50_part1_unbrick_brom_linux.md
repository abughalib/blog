---
date:
    created: 2026-11-28
    updated: 2026-11-28
categories:
    - Hardware
    - Linux
    - Embedded
tags:
    - ZTE F50
    - MU300
    - Unisoc
    - UMS9620
    - BROM
    - Debian 13
---

# ZTE F50 (MU300) Part 1: 1.8V Test Point, Spreadtrum BROM (`1782:4d00`), and Unbricking on Debian 13

*Tested end-to-end on **Debian 13 (Trixie) `x86_64`** (Linux `6.12`, native `libusb-1.0`).*

> **Series Navigation**
>
> - **Part 1 (this page):** Hardware overview, locating the 1.8V test point, building `spd_dump` on Debian 13, debugging `LIBUSB_ERROR_TIMEOUT`, and unbricking from a raw partition backup
> - **[Part 2](zte_f50_part2_b16_vs_b09_root.md):** Why `B16` blocked root (`verifiedbootstate=green`), the 10-second ADB debug cycle, downgrading `B16 -> B09`, and Magisk Canary `28103` + `scrcpy --no-audio`
> - **[Part 3](zte_f50_part3_openwrt_mu300_32gb.md):** Installing OpenWrt `25.12.6` + MU300 control panel (`mu300-linux`) on the 32 GB variant, resuming cached installs, and final snapshots
> - **Companion Linux Toolkit:** [`abughalib/zte-f50-linux`](https://github.com/abughalib/zte-f50-linux)

---

## 1. Background & Hardware Overview

Seven months ago (April 2026), my **ZTE F50 5G** pocket router (`MU300`) got soft-bricked during firmware experimentation. Because the F50 has **no battery, no display, and no volume buttons**, recovering it without an accessible ADB shell requires forcing the Unisoc SoC directly into **BootROM (BROM)** download mode via a hardware test point on the PCB.

Most existing community recovery bundles (including the original [`dikeckaan/zte-f50-toolkit`](https://github.com/dikeckaan/zte-f50-toolkit) and [`Daniel-Hwang/U20-F50`](https://github.com/Daniel-Hwang/U20-F50)) assume **Windows `.bat` scripts** (`spd_dump.exe` + `Channel9.dll` + unsigned Spreadtrum drivers) or **macOS (`mac-f50/`)**. I rebuilt and tested the entire recovery, downgrade, root, and OpenWrt installation flow natively on **Debian 13 `x86_64`**, and packaged the reusable Linux scripts in [`zte-f50-linux`](https://github.com/abughalib/zte-f50-linux).

### Hardware specs relevant to flashing

| Component | Details |
|---|---|
| Device | ZTE F50 5G (system board / codename `MU300`) |
| SoC / Platform | Unisoc T760 (`UMS9620`, USB BootROM string `iWHALE2`) |
| USB ID (Download / BROM) | `1782:4d00` (`Spreadtrum Communications Inc.`) |
| USB ID (Android running) | `19d2:1353` (RNDIS), `19d2:0621` / ADB modes |
| Storage Variants | **32 GB** (`28.9 GiB` usable eMMC, `userdata` fills disk) and **64 GB** (`~32 GiB` unallocated after `userdata`) |
| Partition Scheme | Android Dynamic Partitions (`super`) + A/B slots (`_a` / `_b`) |
| Host Environment Tested | **Debian 13 `x86_64`**, kernel `6.12.117+deb13-amd64`, GCC 14, `libusb-1.0` |

<!-- more -->

---

## 2. Finding the 1.8V Test Point & Entering BROM (`1782:4d00`)

When `splloader` or the bootloader chain won't boot into Android/ADB, the only way to recover is pulling the SoC's boot strap test point while applying USB power so the chip halts inside its immutable mask BootROM.

Because there was practically no clear test-point pinout photo available online for the F50 PCB, I probed the board pads around the SoC / shield area with a **multimeter** and located the **1.8V test point**.

### Test Point Photo (PCB Reference)


![ZTE F50 1.8V Test Point Location](../statics/images/zte_f50_1v8_testpoint.png){ width="600" }


1. Keep the F50 completely **unplugged** (it has no internal battery, so unplugging is a full power-off).
2. Start your `spd_dump` command **first** on Debian so it is already waiting for `1782:4d00` (see [Section 4](#4-every-libusb_error_timeout-trap-we-hit-and-how-we-fixed-each-one) for why order matters).
3. Short the **1.8V test point** (to ground / the adjacent pad as marked in the PCB photo) with tweezers or a probe.
4. While holding the short, plug the USB-C cable into a **direct USB port on your PC** (avoid USB hubs).
5. Release the short once `lsusb` shows `1782:4d00` or `spd_dump` begins transferring FDL1.

### Reading `lsusb` States Correctly

Not every `1782:4d00` USB enumeration means the same thing! Checking `lsusb -d 1782:4d00 -v` tells you which stage the device is actually in:

| `lsusb` Output | `bcdDevice` / Endpoints | Actual Stage |
|---|---|---|
| `1782:4d00 Spreadtrum Communications Inc. iWHALE2` | `bcdDevice ff.ff`, `EP 1 IN (0x81)` / `EP 1 OUT (0x01)` | **True BootROM (BROM)** — ready for `loadexec` + `fdl1` + `fdl2` |
| `1782:4d00 Spreadtrum Communications Inc. Sprd Gadget Serial` | U-Boot / stalled FDL2 serial gadget | **Stalled U-Boot / FDL2** — happens when U-Boot rejects a boot image or a flash timed out; unplug & re-enter BROM via test point |
| `19d2:1353` / `19d2:0621 ZTE WCDMA Technologies MSM F50` | RNDIS / ZTE modem / ADB | **Android booted** |

---

## 3. Building the Linux Environment on Debian 13 `x86_64`

### Why Upstream `ilyakurdyukov/spreadtrum_flash` Cannot Flash the F50

Before building `spd_dump`, we checked upstream [`ilyakurdyukov/spreadtrum_flash`](https://github.com/ilyakurdyukov/spreadtrum_flash). While it compiles cleanly on Linux with `libusb`, it **does not support `exec_addr` or `loadexec`** — the **CVE-2022-38694** BootROM signature-bypass mechanism (`custom_exec_no_verify_65012f48.bin`) required to load `fdl1-dl.bin` on the Unisoc UMS9620 without ZTE's private signing key.

Instead, you **must** build the custom `w_spd_dump` fork (bundled in [`zte-f50-linux/w_spd_dump`](https://github.com/abughalib/zte-f50-linux)), which adds `exec_addr`, `loadexec`, `loadfdl`, `exec`, `write_parts`, `r all_lite`, `verity`, and `set_active`.

### Compiling `spd_dump` and Configuring `udev` on Debian 13

On Debian 13, install the `libusb-1.0` headers and build tools (`gcc`, `make`, `pkg-config` are standard):

```bash
sudo apt-get update
sudo apt-get install -y libusb-1.0-0-dev build-essential pkg-config
```

Then run [`install-linux.sh`](https://github.com/abughalib/zte-f50-linux/blob/main/install-linux.sh) from [`zte-f50-linux`](https://github.com/abughalib/zte-f50-linux):

```bash
git clone https://github.com/abughalib/zte-f50-linux.git
cd zte-f50-linux
./install-linux.sh
```

What `install-linux.sh` does:
1. Compiles `w_spd_dump/spd_dump` with `-DUSE_LIBUSB=1` linked against `libusb-1.0`.
2. Installs `/etc/udev/rules.d/70-spreadtrum.rules` (`MODE="0666"`, `GROUP="plugdev"`, `TAG+="uaccess"`) for VID `1782` so you don't have to fight USB permissions.
3. Adds your user to `plugdev` (log out/in or run `newgrp plugdev` once).

### Why a Windows 11 VM Failed (and Why Native Linux Is Better)

When we initially hit `LIBUSB_ERROR_TIMEOUT` (see below), we tested spinning up a **Windows 11 VM** with USB passthrough and `spd_dump.exe` (`Channel9.dll` / `SPRD U2S Diag`). Windows 11 immediately failed enumeration with:

```text
Unknown USB Device (Device Descriptor Request Failed)
```

Spreadtrum BootROM is notorious for failing USB `GET_DESCRIPTOR` requests over virtualized xHCI/hub passthrough, and the official Spreadtrum `ResearchDownload` GUI requires a packaged `.pac` archive (which you don't have when restoring raw `.bin` partition dumps). Fixing the Linux USB setup directly on Debian 13 proved far cleaner and faster (~22–30 Mb/s transfer speeds).

---

## 4. Every `LIBUSB_ERROR_TIMEOUT` Trap We Hit (and How We Fixed Each One)

This was the single biggest hurdle during recovery. On the surface, every failure prints `LIBUSB_ERROR_TIMEOUT`, but **three completely different root causes** produce it at different stages.

### Failure 1: `--kickto 2` in BROM Mode (`usb_recv failed : LIBUSB_ERROR_TIMEOUT`)

**Symptom:**

```text
Waiting for boot_diag/cali_diag/dl_diag connection (300s)
libusb_control_transfer ok
usb_recv failed : LIBUSB_ERROR_TIMEOUT
```

**Root Cause:**
`mac-f50`'s scripts (`backup-mac.sh`, `flash-b09-mac.sh`) pass `--kickto 2`, which works only when plugging in a *healthy* powered-off device that briefly boots into `boot_diag`. `--kickto 2` runs `ChangeMode()` in `common.c`, sending a 10-byte diag kick packet (`7e 00 00 00 00 08 00 fe 82 7e`).

When the F50 is **already in BROM mode** (`1782:4d00` `iWHALE2`), BROM speaks the **BSL** protocol, not the diag protocol — so it ignores `0xfe 0x82`, and `libusb_bulk_transfer` IN times out. Also, in `w_spd_dump`, the `path` command only sets `savepath` for dumps — it does **not** load FDLs.

**Fix:**
Drop `--kickto 2` and explicitly load the CVE-2022-38694 exploit + FDL1 + FDL2 (matching `U20-F50`'s BROM sequence):

```bash
./bin/spd_dump --wait 300 --verbose 1 \
  loadexec vendor/custom_exec_no_verify_65012f48.bin \
  fdl vendor/fdl1-dl.bin 0x65000800 \
  fdl vendor/fdl2-dl.bin 0xb4fffe00 \
  exec ...
```

This is now the default in [`_common.sh`](https://github.com/abughalib/zte-f50-linux/blob/main/_common.sh) across all `zte-f50-linux` scripts (`--kick` remains available as an opt-in flag for cold-boot `boot_diag`).

---

### Failure 2: Wedged BROM Endpoints & Chained USB Hubs (`send: check baud` → `LIBUSB_ERROR_TIMEOUT`)

**Symptom:**

```text
Waiting for dl_diag connection (300s)
libusb_control_transfer ok
send: check baud
usb_send failed : LIBUSB_ERROR_TIMEOUT
```

Notice the subtle difference: **even `usb_send` of a single `0x7e` byte timed out** before `fdl1` was ever touched.

**Root Cause:**
Inspecting `lsusb -t` and `lsusb -d 1782:4d00 -v` revealed two problems:
1. The device had stayed on the **exact same USB device handle (`Bus 001 Device 112`)** across multiple failed `--kickto 2` attempts without a power cycle. Once BROM gets an unexpected packet or sits idle past its handshake window, its single-threaded USB loop stops draining `EP 1 OUT`, NAKing every host OUT packet indefinitely.
2. `lsusb -t` showed the F50 routed through **two chained USB hubs** (a Thunderbolt dock hub → secondary USB 2.0 hub → F50):
   ```text
   /:  Bus 001.Port 001: Dev 001, Class=root_hub, Driver=xhci_hcd/4p, 480M
       |__ Port 001: Dev 074, If 0, Class=Hub, Driver=hub/5p, 480M
           |__ Port 002: Dev 110, If 0, Class=Hub, Driver=hub/4p, 480M
               |__ Port 002: Dev 112, If 0, Class=Vendor Specific Class, Driver=[none], 480M
   ```

**Fix:**
1. **Unplug the F50 completely** so it power-cycles and drops off the bus.
2. **Start `./flash-backup-linux.sh` first** so `spd_dump` is already polling (`Waiting for dl_diag connection (300s)`).
3. **Plug into a direct PC USB port** (bypassing the chained hubs) while entering download mode. As soon as it enumerated as a fresh device (`Bus 003 Device 007`), `send`/`recv` started flashing immediately.

---

### Failure 3: Default `1000ms` Timeout on Last Chunk of Large Images

**Symptom:**

```text
send: type = 0x02, size = 51512========  ]  96.6% Speed: 30.27Mb/s
usb_recv failed : LIBUSB_ERROR_TIMEOUT
send: type = 0x02, size = 51512
usb_send failed : LIBUSB_ERROR_TIMEOUT
```

**Root Cause:**
`spdio_init()` initializes `io->timeout = 1000` (1 second). When flashing `fdl2-cboot.bin` (`1.5 MB`) or `boot`/`super`, FDL2's flush/verification at the final chunk can take slightly over 1 second, causing `spd_dump` to time out and retry while FDL2 is busy.

**Fix:**
Always pass **`timeout 5000`** immediately after `exec` in `spd_dump` commands (built into all `zte-f50-linux` flashing scripts).

---

## 5. Unbricking Back to Working Android from a Raw Partition Backup

With a clean direct-port BROM connection and `timeout 5000`, I restored my earlier raw partition dump (`backup_partition_20260401_231811_15413`, created previously with `1_backup_first.bat`) using [`flash-backup-linux.sh`](https://github.com/abughalib/zte-f50-linux/blob/main/flash-backup-linux.sh):

```bash
cd ~/Projects/zte-f50-linux
./flash-backup-linux.sh /path/to/backup_partition_20260401_231811_15413
```

### Critical Partition Safety Rules

When restoring a Unisoc F50 from backup:
- **Preserve unique hardware/NV partitions by default:** `prodnv`, `calinv`, `nr_fixnv1_*`, `nr_fixnv2_*`, `nr_runtimenv1`, `nr_runtimenv2` contain your unit's IMEI and RF calibration data. `flash-backup-linux.sh` skips them unless `--include-nv` is explicitly passed.
- **Skip log/dump/cache partitions:** `fulldumpdb.bin` alone is `2.0 GB` and `blackbox.bin` is `500 MB` — skipping `userdata`, `cache`, `blackbox`, `fulldumpdb`, `sysdumpdb`, and `uboot_log` avoids wasting time.
- **Flash slot `_a` + `super` + `metadata` + `misc` + `set_active a`:** Ensures the bootloader selects Slot A where the working Android logical volumes live.

After flashing 36 partitions (`2.1 GB` `super.bin` + bootloader/modem/boot images) and running `reset`, the F50 booted cleanly back into Android (`19d2:1353 ZTE WCDMA Technologies MSM F50`), bringing it back to life after 7 months!

---

**Next:** [Part 2 — Why `B16` Blocked Root (`verifiedbootstate=green`), the 10-Second ADB Cycle, and Downgrading to `B09`](zte_f50_part2_b16_vs_b09_root.md)
