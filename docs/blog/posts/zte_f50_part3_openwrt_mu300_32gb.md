---
date:
    created: 2026-11-28
    updated: 2026-11-28
categories:
    - OpenWrt
    - Linux
    - Networking
tags:
    - ZTE F50
    - MU300
    - OpenWrt
    - mu300-linux
    - Debian 13
---

# ZTE F50 (MU300) Part 3: Installing OpenWrt `25.12.6` + MU300 Panel on the 32 GB Variant (Debian 13)

*Tested end-to-end on **Debian 13 (Trixie) `x86_64`**.*

> **Series Navigation**
>
> - **[Part 1](zte_f50_part1_unbrick_brom_linux.md):** Hardware overview, 1.8V test point, Debian 13 `spd_dump` build, `LIBUSB_ERROR_TIMEOUT` fixes, and unbricking
> - **[Part 2](zte_f50_part2_b16_vs_b09_root.md):** Why `B16` blocked root (`verifiedbootstate=green`), downgrading `B16 -> B09`, and Magisk Canary `28103` + `scrcpy --no-audio`
> - **Part 3 (this page):** Installing OpenWrt `25.12.6` + MU300 panel via `mu300-linux` on the 32 GB F50, resuming interrupted installs, and backup strategy
> - **Companion Linux Toolkit:** [`abughalib/zte-f50-linux`](https://github.com/abughalib/zte-f50-linux)

---

## 1. Why `mu300-linux` Needs Rooted Android First (Not BROM Mode)

Before installing Linux, note a critical requirement of [`dikeckaan/mu300-linux`](https://github.com/dikeckaan/mu300-linux):

- **It cannot be flashed from `1782:4d00` BROM mode.** Its installer (`install.sh`) operates over **ADB + `su`** against a running, rooted Android system so it can inspect the live eMMC partition table, pull your unit's proprietary Wi-Fi/Bluetooth/modem userspace files directly from Android, write Linux into `boot_b`, and create the ext4 root filesystem.
- That's why Parts 1 and 2 (`unbrick -> B09 downgrade -> Magisk root + patched trustos`) are mandatory prerequisites.

### Why OpenWrt Instead of Ubuntu?

`mu300-linux` offers **Ubuntu 24.04/26.04 LTS** (`~500 MiB` RAM in use), **OpenWrt 25.12.6** (`~140 MiB` RAM in use), or dual-booting both. Since the F50 only has `~1.4 GB` of usable RAM (with the rest reserved for the 5G modem) and I already run a separate server, **OpenWrt 25.12.6 with the MU300 control panel (`openwrt-luci`)** is ideal: fast boot, minimal RAM overhead, and full LuCI + 5G modem management.

<!-- more -->

---

## 2. Host Dependencies & Pre-Install Check on Debian 13

Install the host packages required by `mu300-linux`:

```bash
sudo apt-get install -y adb lz4 curl python3
```

Clone `mu300-linux`, back up your irreplaceable unit partitions first, and run the read-only `--check`:

```bash
git clone https://github.com/dikeckaan/mu300-linux.git
cd mu300-linux

# Back up prodnv, IMEI, GPT, and boot chain to ~/mu300-backups/
sh tools/backup-device.sh

# Read-only device & storage inspection
./install.sh --check
```

### Handling the 32 GB Variant (`28.9 GiB` eMMC, `0.0 GiB` Free Tail Space)

On the **64 GB** F50, `~32 GiB` of unallocated space sits unused after `userdata`. On my **32 GB** unit, `--check` detected:

```text
Android runs from slot a; Linux goes to slot b (boot_b)
boot chain:     identical on both slots

==> Locating free eMMC space after the last partition
eMMC: 28.9 GiB (60620800 sectors), partitions end at 28.9 GiB (sector 60616704), free after them: 0.0 GiB

==> Not enough free space - this looks like the 32 GB variant
  eMMC:                 28.9 GiB
  userdata now:         23.1 GiB (sectors 12275712..60616703)
  free behind it:       0.0 GiB
  Linux needs at least  0.8 GiB (OpenWrt) / 1.6 GiB (Ubuntu) / 2.4 GiB (both)
```

`install.sh` handles this cleanly with two options (plus SD card support if a microSD ≥700 MiB is inserted):
1. **`keep` (recommended):** Shrinks `userdata`'s F2FS filesystem live using Android's own kernel (`F2FS_IOC_RESIZE_FS`), updates the GPT tail cleanly, saves a transaction in `~/mu300-backups/<timestamp>/`, and reboots Android once without wiping data.
2. **`reset`:** Rewrites GPT and lets Android recovery factory-reset `userdata` smaller (requires re-enabling `#usb_port` and Magisk afterwards).

---

## 3. Running `./install.sh` (and Resuming Interrupted Downloads with `--resume`)

If `install.sh` gets interrupted mid-way (for instance after shrinking `userdata`, downloading release tarballs, or building `boot-linux-slotb.img`), **you do not need to re-download the kernel and rootfs tarballs from scratch**:

- Downloaded assets are cached in `mu300-linux/work/release/<tag>/` (verified against `SHA256SUMS`).
- The prepared state and backups are saved in `~/mu300-backups/<id>/transaction.json`.

Resume cleanly with:

```bash
cd ~/Projects/mu300-linux
./install.sh --resume
```

### Configuration Choices Used

| Option | Choice | Notes |
|---|---|---|
| System | `2` (`OpenWrt 25.12.6`) | Lean router footprint (`~140 MiB` RAM) |
| OpenWrt Variant | `2` (`openwrt-luci`) | Standard LuCI + `luci-app-mu300` panel (5G dashboard, band/cell lock, SMS, AT terminal, USB mode switch) |
| Kernel | `7.3` (or `5.4`) | `5.4` is longest-tested; `6.18` / `7.3` mainline kernels enable BPF/BTF and USB Host / wired NIC management in the MU300 panel |
| Extras | `vpn` | Optional `mu300-linux-vpn` module |
| Linux ADB | Restricted to this PC's ADB key (`yes`) | Prevents unauthorized root ADB over USB |
| Default Boot | Linux (`3` failed-boot fallback limit) | Automatic safety fallback to B09 Android on Slot A if Linux fails to boot 3 times in a row |

At the final summary prompt:

```text
Type INSTALL to continue [no]: INSTALL
```

*(Note: `INSTALL` is **case-sensitive** — typing lowercase `install` aborts safely without writing anything.)*

Look closely at what the installer confirms before writing:

```text
writes:  Linux region at offset 26738688000, boot_b, 32 bytes of misc (boot_a, GPT and userdata are not touched)
```

Android stays untouched in `boot_a` (Slot A), while OpenWrt boots from `boot_b` (Slot B) with its ext4 filesystem in the unallocated space behind `userdata`.

---

## 4. Verification, Safety Fallback, and Offline Archiving

### First Boot into OpenWrt

After `INSTALL` completes and the F50 reboots (`~1–2` minutes):
- `lsusb` switches to **`MU300 Linux USB Ethernet`**.
- `adb devices` lists **`MU300LINUX-...`** (note the new Linux ADB serial).
- The OpenWrt + MU300 LuCI web interface is accessible over USB Ethernet (and Wi-Fi AP).
- To temporarily boot back into B09 Android at any time, use the panel option or `mu300-linux` boot switch commands (`boot/android-boot-linux.sh` / trial counter fallback).

### Backing Up the Working State

Once OpenWrt is configured and verified:

1. **Export OpenWrt configuration from LuCI:**
   *System → Backup / Flash Firmware → Generate archive* (saves `backup-mu300-<date>.tar.gz`).
2. **Archive everything offline:** Because upstream repos and release zips can disappear over time, keep an offline archive (outside your Git repo) containing:
   - Original `B16` raw partition dump (especially `prodnv`, `calinv`, `nr_fixnv*`, `nr_runtimenv*`)
   - `B09` downgrade archive (`zte-f50-b09/`, `f50b09_t.bin`, `magiskf50b09.img`)
   - Matching `Magisk-28103.apk`
   - `~/mu300-backups/` + `mu300-linux/work/release/` cached tarballs + `backup-mu300-*.tar.gz`
   - Snapshots of `U20-F50`, `mu300-linux`, and [`zte-f50-linux`](https://github.com/abughalib/zte-f50-linux)

---

**Previous:** [Part 2 — Why `B16` Blocked Root & Downgrading to `B09`](zte_f50_part2_b16_vs_b09_root.md) | [Part 1 — Hardware Test Point & BROM Unbricking](zte_f50_part1_unbrick_brom_linux.md)
