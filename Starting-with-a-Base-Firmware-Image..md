
# RetrOS Project Journal: Clone R36S Custom Firmware Development

## Overview

This entry documents the early development of **RetrOS**, a custom firmware project for the RK3326-based **Clone R36S** handheld console. Our goal is to transform this low-cost retro gaming device into a **bootable, hyper-mobile Linux compute node** with full hardware compatibility, optimized for TF1 microSD boot, and extensible for future integration with the [BLESS Network](https://bless.network).

---

## 🛠️ Initial Discovery

The device in question is a *clone* of the R36S handheld, notable for the following quirks:

- It **boots from internal NAND** rather than SD card by default.
- It uses a **dual-SD slot design** (TF1 and TF2), but TF1 is prioritized for booting if properly prepared.
- The internal EmuELEC-based system is heavily customized, featuring:
  - Inverted joystick axes
  - Custom device tree (`rf3536k3ka.dtb`)
  - Broken or inconsistent audio/volume controls in non-factory firmwares

---

## 🧪 Partition Layout (Internal NAND)

On inspection via shell access to the running system (`lsblk`, `mount`, `blkid`), the internal eMMC (NAND) revealed the following partition structure:

| Partition     | Label     | Filesystem | Purpose                      |
|---------------|-----------|------------|------------------------------|
| mmcblk0p1–p2  | (none)    | -          | Possibly reserved/bootloader |
| mmcblk0p3     | EMUELEC   | VFAT       | `/boot` – Contains `KERNEL`, `SYSTEM`, DTB, `extlinux.conf`, `boot.ini` |
| mmcblk0p4     | -         | ext4       | Likely unused or a fallback OS container |
| mmcblk0p5     | STORAGE   | ext4       | `/storage` – EmuELEC data and configs |

> Note: Bootloader likely resides in hidden `mmcblk0boot0` / `boot1` regions and was left untouched.

---

## 🧱 Base Firmware Construction

To establish our starting point for **RetrOS**, we **cloned the internal NAND firmware to an external SD card**, bootable from TF1.

### 🔁 Copying SYSTEM and KERNEL

We mounted the internal `/var/media/EMUELEC` partition and **extracted the following key files**:

- `KERNEL` — The device's custom kernel binary
- `SYSTEM` — The SquashFS root filesystem used by EmuELEC
- `boot.ini`, `extlinux.conf` — U-Boot boot configs
- `rk3326-evb-lp3-v12-linux.dtb` — Device Tree Blob (DTB)
- `logo.bmp`, `logo_kernel.bmp` — Boot splash assets

We copied these into the `aeolusUX-unlocked-k36-clean/` directory structure on a **fresh TF1 microSD card**, formatted with:

1. `EMUELEC` (FAT32) – for boot files
2. `STORAGE` (ext4) – for runtime data

### 🧪 Matching Configuration

We edited `extlinux.conf` to ensure proper partition labeling (`boot=LABEL=EMUELEC disk=LABEL=STORAGE`) and verified that the card mimicked the internal structure. This allowed us to **boot successfully from TF1** without interfering with internal NAND.

This became our **baseline for future modification**, and is the version referred to in the project tree as:

```
/aeolusUX-unlocked-k36-clean/
```

---

## 📂 Directory Structure (Clean Base)

```
aeolusUX-unlocked-k36-clean/
├── extlinux/
│   └── extlinux.conf          # Bootloader config
├── KERNEL                     # Kernel from internal NAND
├── SYSTEM                     # SquashFS root filesystem
├── SYSTEM.md5                 # Hash for verification
├── KERNEL.md5                 # Hash for verification
├── boot.ini                   # Alternate U-Boot config
├── logo.bmp / logo_kernel.bmp# Splash screen assets
├── rk3326-evb-lp3-v12-linux.dtb # Clean DTB (used as main)
```

---

## 📁 Factory Firmware Dump

A separate copy of the **entire factory image** was retained under:

```
/clone-factory-base/
```

This includes:

- `rf3536k3ka.dtb` – factory DTB (known for inverted sticks, and less compatibility with community kernels)
- Original `KERNEL` and `SYSTEM` files (for fallback or comparison)
- Original `extlinux.conf` and `boot.ini`

This dump remains important for **driver reverse engineering, DTB diffing**, and as a **rescue image** if SD experiments go sideways.

---

## 🔮 Next Steps

- 🔧 Begin customizing the kernel config to re-enable volume controls, fix joystick mapping, and support Wi-Fi.
- 🧬 Build a reproducible build script or Git repo for generating future updates to RetrOS.
- 🌐 Add RetrOS system support for running minimal services and **BLESS Network agent integration**.
- 🧰 Improve device tree for reliability across clone variants.

---

## 📌 Notes & Learnings

- Internal NAND is safe to leave untouched as long as boot priority is respected.
- SD card boot requires matching partition labels and DTB compatibility.
- Kernel and SYSTEM compatibility are *critical* — a mismatch can break controls, audio, or boot entirely.
- Cloning working elements from NAND gave us a **stable, trusted foundation** to build on.
