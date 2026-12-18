# Slingshot Kernel (`5.15.167-android13-8`) — Samsung Galaxy M14 4G (`SM-M145F`)

Custom GKI `5.15.167` (`android13-8`) ARM64 kernel built specifically for the **Samsung Galaxy M14 4G (`SM-M145F` / `msm-sm6225-sm6225-gki`)** with built-in root, VFS, and Linux container support.

---

## Features

* **Base Kernel:** Linux `5.15.167-android13-8` (`msm-sm6225-sm6225-gki`, ARM64)
* **Built-in Root:** BakaSU (KernelSU fork) integrated directly into the kernel
* **Samsung Security Bypasses:** BBG (Baseband Guard) patches applied
* **VFS Engine:** Built-in **NoMount VFS** (Prism VFS engine for metamodules without `overlayfs`)
* **Linux Container Support (`ds`):** Configured for **Droidspaces** (PID/IPC/User namespaces, SysV IPC, POSIX mqueues, bridge/macvlan, and netfilter rules)
* **Networking & Memory:** TCP congestion controls (`BBR`, `BIC`, `Westwood`, `HTCP`), WireGuard support, and `ZRAM` / `zsmalloc`

---

## Supported Devices

* **Samsung Galaxy M14 4G** (`SM-M145F` / `m14`) — Qualcomm Snapdragon 680 (`sm6225`)

> **Note:** Do not flash this `boot.img` on Exynos variants (`SM-M146B` / Galaxy M14 5G).

---

## Flashing Instructions

### Prerequisites
* Unlocked bootloader
* Disabled/patched `vbmeta` (required on Samsung devices to boot custom `boot.img` images)
* Backup of your stock `boot.img`

### Method 1: Odin (Windows / Linux `odin4`)
1. Download `Slingshot-M145F-boot.tar` from the **Releases** page.
2. Boot your device into **Download Mode**.
3. Open Odin (or `odin4-gui`), load `Slingshot-M145F-boot.tar` into the **`AP`** slot, and click **Start**.

### Method 2: Custom Recovery (TWRP / OrangeFox)
1. Download `Slingshot-M145F-boot.img` from the **Releases** page.
2. Boot into recovery, select **Install -> Install Image**, choose `Slingshot-M145F-boot.img`, and flash it to the **`Boot`** partition.
3. Reboot system and install the matching **BakaSU** manager app.

---

## Building from Source

1. Place the Samsung `SM-M145F` kernel platform source tree (`kernel_platform/common`) and Clang/LLVM toolchain in your workspace.
2. Copy the included `slingshot_m145f_defconfig` or run `./build.sh`:
   ```bash
   chmod +x build.sh
   ./build.sh
   ```
   *(Note: If building directly on an ARM64 device, set `LTO="none"` in `build.sh` to prevent out-of-memory errors during `vmlinux.o` linking.)*

---

## Disclaimer

Flashing custom kernels modifies your device's boot partition and trips Samsung Knox (`0x1`). You are responsible for backing up your stock firmware before flashing.
