# Tenda AX300 (AIC8800DC) Wi-Fi Driver — Ubuntu Reinstall Guide

Fix your Tenda AX300 (or any AIC8800DC-based USB Wi-Fi adapter) after a kernel update breaks it on Ubuntu.

![Chipset](https://img.shields.io/badge/chipset-AIC8800DC-informational)
![OS](https://img.shields.io/badge/OS-Ubuntu-E95420?logo=ubuntu&logoColor=white)
![Kernel](https://img.shields.io/badge/kernel-6.17%2B-blue)

**🇬🇧 English** · [🇪🇸 Español](README.es.md) · [🇧🇷 Português (BR)](README.pt-BR.md)

I ran into this every time `apt upgrade` shipped a new kernel on my Ubuntu OEM machine: the adapter would just vanish from the network list, with no obvious error anywhere. This repo documents the full fix so I (and hopefully you) never have to figure it out from scratch again. The AIC8800DC chipset also shows up in various rebranded budget Wi-Fi 6 dongles beyond the Tenda AX300, so this should help regardless of the brand printed on the box, as long as `lsusb` reports an AIC8800DC device.

## Table of Contents

- [Why This Happens Every Kernel Update](#why-this-happens-every-kernel-update)
- [Tested Environment](#tested-environment)
- [Repositories Used](#repositories-used)
- [Before You Start](#before-you-start)
- [Step 0: Verify Your Environment](#step-0-verify-your-environment)
- [Step 1: Remove the Previous Driver](#step-1-remove-the-previous-driver)
- [Step 2: Install Dependencies](#step-2-install-dependencies)
- [Step 3: Download Driver and Firmware](#step-3-download-driver-and-firmware)
- [Step 4: Install the Firmware](#step-4-install-the-firmware)
- [Step 5: Compile and Install the Driver](#step-5-compile-and-install-the-driver)
- [Step 6: Load the Kernel Modules](#step-6-load-the-kernel-modules)
- [Step 7: Reconnect and Verify](#step-7-reconnect-and-verify)
- [Step 8: Enable Autoload on Boot](#step-8-enable-autoload-on-boot)
- [Troubleshooting](#troubleshooting)
- [Quick Reference](#quick-reference)
- [Full Flow Cheat Sheet](#full-flow-cheat-sheet)

## Why This Happens Every Kernel Update

Every Linux kernel module (a `.ko` file) is compiled against the exact headers and internal structures of one specific kernel build. That compiled binary only works for that exact build — it lives under `/lib/modules/<kernel-version>/`, a path tied directly to the output of `uname -r`.

The AIC8800DC driver used here is an out-of-tree module: it isn't part of the mainline Linux kernel, and this particular repository doesn't ship a DKMS configuration — the mechanism that would normally rebuild a module automatically whenever the kernel changes. So when `apt upgrade` installs a new kernel package, even a small point release like `6.17.0-1025-oem` → `6.17.0-1028-oem`, the system reboots into a kernel with no matching `aic8800_fdrv.ko` or `aic_load_fw.ko` under its `/lib/modules/` folder. The old modules are still sitting on disk, just for a kernel version that isn't running anymore.

**Symptoms you'll recognize:**

- The adapter still shows up fine in `lsusb`.
- `lsmod | grep aic` returns nothing.
- No wireless interface appears in `ip link show`.
- Networks that worked yesterday are simply gone today.

If any of that sounds familiar, you don't need to debug anything — just follow the steps below to recompile and reinstall the driver against your current kernel. It takes about ten minutes.

> A permanent fix for this class of problem is DKMS, which rebuilds out-of-tree modules automatically on every kernel update. This repository doesn't include a `dkms.conf`, so for now this is a manual (but quick and repeatable) process. Contributions adding DKMS support are welcome.

## Tested Environment

- **Adapter:** Tenda AX300 — USB ID `2604:0013`, chipset AIC8800DC
- **OS:** Ubuntu, OEM kernel branch
- **Verified kernels:** `6.17.0-1025-oem`, `6.17.0-1028-oem`
- Should apply to any `6.17+` kernel. Not verified on older kernels or non-OEM kernel flavors — open an issue if you test one.

## Repositories Used

- **Driver** (patched for kernel 6.17+): [BLUEMOON233/AIC8800-Linux-Driver](https://github.com/BLUEMOON233/AIC8800-Linux-Driver)
- **Firmware** (includes the DC variant): [radxa-pkg/aic8800](https://github.com/radxa-pkg/aic8800)

## Before You Start

You'll see `$(uname -r)` throughout this guide. **This is not a placeholder you need to replace.** It's bash command substitution: when you run the command, the shell executes `uname -r` (which prints your active kernel version, e.g. `6.17.0-1028-oem`) and substitutes the result in place. Copy and paste it exactly as written.

If you accidentally type something like `YOUR_KERNEL_VERSION` instead, the command will silently operate on a directory that doesn't exist — usually without any visible error — and won't do anything useful.

## Step 0: Verify Your Environment

Before touching anything, confirm the adapter is connected and check which kernel you're running.

```bash
# Active kernel version
uname -r

# Confirm the adapter is recognized by the system
lsusb | grep Tenda
# Expected: Bus 001 Device XXX: ID 2604:0013 Tenda AIC8800DC
```

If nothing shows up on the `lsusb` line, try a different USB port before continuing.

## Step 1: Remove the Previous Driver

Before installing anything new, fully remove the previous driver and firmware to avoid conflicts. Every command below needs `sudo`.

**Unload the modules if they're currently loaded:**

```bash
sudo rmmod aic8800_fdrv 2>/dev/null
sudo rmmod aic_load_fw 2>/dev/null
```

**If it was ever installed via Tenda's official `.deb` package:**

```bash
sudo dpkg --purge ax300-wifi-adapter-linux-driver
```

**If it was installed with `make install` (this guide's method):**

```bash
sudo rm -rf /lib/modules/$(uname -r)/kernel/drivers/net/wireless/aic8800
sudo depmod -a
```

**Remove old firmware** — mixed firmware versions can freeze the system, so don't skip this:

```bash
sudo rm -rf /lib/firmware/aic8800DC
sudo rm -rf /lib/firmware/aic8800D80
```

## Step 2: Install Dependencies

```bash
sudo apt update
sudo apt install git make gcc build-essential linux-headers-$(uname -r)
```

Verify the headers are actually installed:

```bash
ls /lib/modules/$(uname -r)/build
# If this directory exists and lists kernel source files, headers are fine
```

## Step 3: Download Driver and Firmware

If you have old clones lying around, clear them out first:

```bash
cd ~
sudo rm -rf ~/AIC8800-Linux-Driver ~/aic8800
```

Then clone both repos:

```bash
# Driver (patched for kernel 6.17+)
git clone https://github.com/BLUEMOON233/AIC8800-Linux-Driver.git

# Firmware (full repo, includes the DC variant)
git clone https://github.com/radxa-pkg/aic8800.git
```

## Step 4: Install the Firmware

```bash
sudo mkdir -p /lib/firmware/aic8800DC
sudo cp ~/aic8800/src/USB/driver_fw/fw/aic8800DC/* /lib/firmware/aic8800DC/
```

Verify the files copied:

```bash
ls /lib/firmware/aic8800DC/
# Should list several .bin and .txt files, including fmacfw_patch_8800dc_u02.bin
```

## Step 5: Compile and Install the Driver

This is the critical step. **You have to enter the `drivers/aic8800` subdirectory and compile from there.** The Makefile with the `install` target lives inside that folder, not at the repo root — running `make install` from `~/AIC8800-Linux-Driver` will fail with `No rule to make target 'install'`.

```bash
# Enter the repo and run the setup script
cd ~/AIC8800-Linux-Driver
sudo bash install_setup.sh
# Use bash, not sh — Ubuntu's sh is dash and throws syntax warnings.
# Note: this script installs firmware for aic8800D80 and the udev rules.
# The DC chip's firmware was already installed in Step 4.

# Enter the subdirectory with the real Makefile
cd drivers/aic8800

# Compile — you'll see plenty of warnings, that's expected.
# The only thing that matters is that none of them say "Error".
make

# Only now install
sudo make install
# This copies the .ko files to /lib/modules/$(uname -r)/kernel/drivers/net/wireless/aic8800/
# and runs depmod -a automatically.
```

A successful build ends with these two lines (no "Error" anywhere in the log):

```
LD [M]  aic_load_fw/aic_load_fw.ko
LD [M]  aic8800_fdrv/aic8800_fdrv.ko
```

See [Warnings During make](#warnings-during-make) below for the full list of warnings that are safe to ignore.

## Step 6: Load the Kernel Modules

```bash
sudo modprobe cfg80211
sudo modprobe aic_load_fw
sudo modprobe aic8800_fdrv
```

Verify they loaded:

```bash
lsmod | grep aic
```

Expected output:

```
aic8800_fdrv    696320  0
aic_load_fw      94208  1 aic8800_fdrv
cfg80211       1462272  1 aic8800_fdrv
```

## Step 7: Reconnect and Verify

Physically unplug the USB adapter and plug it back in. This forces the kernel to re-enumerate the device against the new driver.

```bash
# Check the kernel logs after reconnecting
dmesg | tail -30
```

Look for lines similar to these, which confirm the connection succeeded:

```
rwnx_send_sm_connect_req ... connect to <your_network_name>
rwnx_rx_sm_connect_ind ind->status_code:0
cfg80211_connect_result pass
```

```bash
# Check the wireless interface exists (usually wlxXXXXXXXXXXXX or wlan0)
ip link show | grep wl

# Test actual connectivity
ping -c 3 google.com
```

## Step 8: Enable Autoload on Boot

```bash
# Add the modules to /etc/modules so they load automatically
echo "aic_load_fw" | sudo tee -a /etc/modules
echo "aic8800_fdrv" | sudo tee -a /etc/modules

# Confirm they were added
cat /etc/modules | grep aic
```

At this point your adapter is fully working and will survive a reboot — until the next kernel update, when you'll need to run through this guide again.

## Troubleshooting

### The Adapter Doesn't Show Up in lsusb

- Try a different USB port.
- Check that the adapter's LED is lit.

### Error: firmware file failed to open

```
rwnx_load_firmware: fmacfw_patch_8800dc_u02.bin file failed to open
```

The firmware isn't where the driver expects it. Repeat [Step 4](#step-4-install-the-firmware).

### make: No rule to make target 'install'

You're in the wrong directory. The Makefile with `install` lives in `drivers/aic8800/`, not the repo root:

```bash
cd ~/AIC8800-Linux-Driver/drivers/aic8800
make
sudo make install
```

### install_setup.sh Throws "[: unexpected operator"

You're running it with `sh` (Ubuntu's `sh` is `dash`). Use `bash` instead:

```bash
sudo bash install_setup.sh
```

The script does still finish even with that warning under `sh`, but it's cleaner to avoid it.

### Permission Denied on rm, depmod, or mkdir

You forgot `sudo`. Every command touching `/lib/`, `/etc/`, or `/usr/` requires it.

### dpkg -r Does Nothing and Says "Only the Config Files Are on the System"

The package was already removed but left residual config files behind. Use `--purge` instead of `-r`:

```bash
sudo dpkg --purge ax300-wifi-adapter-linux-driver
```

### Compilation Error About Missing Headers

```bash
sudo apt install linux-headers-$(uname -r)
ls /lib/modules/$(uname -r)/build   # should exist now
```

### The Adapter Shows Up But Won't Connect to Wi-Fi

```bash
sudo rfkill unblock wifi
rfkill list   # confirm wifi isn't blocked
```

### Modules Don't Load After a Reboot

```bash
cat /etc/modules | grep aic   # confirm they're listed
sudo modprobe aic_load_fw
sudo modprobe aic8800_fdrv
```

### Warnings During make

If you see things like:

- `no previous prototype for ...`
- `this statement may fall through`
- `sprintf argument 3 overlaps destination object` (on `aic_fw_path`)
- `the compiler differs from the one used to build the kernel`
- `call to '__write_overflow_field' declared with attribute warning` (from `fortify-string.h`)
- `Skipping BTF generation ... due to unavailability of vmlinux`
- `jobserver unavailable: using -j1`

All of that is **normal and expected** on kernel 6.17+. The only thing that matters is that the build finishes with `LD [M] aic8800_fdrv/aic8800_fdrv.ko` and `LD [M] aic_load_fw/aic_load_fw.ko`, and that the word "Error" doesn't appear anywhere in the log.

### Optional: Clean Up Downloaded Repositories

Once everything is confirmed working, you can remove the cloned source:

```bash
rm -rf ~/AIC8800-Linux-Driver ~/aic8800
```

Keep in mind you'll need to re-clone them the next time a kernel update breaks the driver, unless you keep a local copy elsewhere.

## Quick Reference

```bash
uname -r                          # Active kernel version
lsusb | grep Tenda                # Check the USB adapter is detected
lsmod | grep aic                  # Check the driver modules are loaded
dmesg | tail -30                  # Check connection logs
ip link show | grep wl            # Check the wireless interface exists
sudo rfkill unblock wifi          # Unblock Wi-Fi if it's soft-blocked
```

## Full Flow Cheat Sheet

```bash
# 0. Verify
uname -r
lsusb | grep Tenda

# 1. Remove the old driver
sudo rmmod aic8800_fdrv 2>/dev/null
sudo rmmod aic_load_fw 2>/dev/null
sudo rm -rf /lib/modules/$(uname -r)/kernel/drivers/net/wireless/aic8800
sudo rm -rf /lib/firmware/aic8800DC /lib/firmware/aic8800D80
sudo depmod -a

# 2. Dependencies
sudo apt update
sudo apt install git make gcc build-essential linux-headers-$(uname -r)

# 3. Clone
cd ~
sudo rm -rf ~/AIC8800-Linux-Driver ~/aic8800
git clone https://github.com/BLUEMOON233/AIC8800-Linux-Driver.git
git clone https://github.com/radxa-pkg/aic8800.git

# 4. Firmware
sudo mkdir -p /lib/firmware/aic8800DC
sudo cp ~/aic8800/src/USB/driver_fw/fw/aic8800DC/* /lib/firmware/aic8800DC/

# 5. Compile and install
cd ~/AIC8800-Linux-Driver
sudo bash install_setup.sh
cd drivers/aic8800
make
sudo make install

# 6. Load modules
sudo modprobe cfg80211
sudo modprobe aic_load_fw
sudo modprobe aic8800_fdrv
lsmod | grep aic

# 7. Physically reconnect the USB adapter, then verify
dmesg | tail -30
ip link show | grep wl
ping -c 3 google.com

# 8. Autoload on boot
echo "aic_load_fw" | sudo tee -a /etc/modules
echo "aic8800_fdrv" | sudo tee -a /etc/modules
```

---

No license is attached to this guide — use, adapt, and redistribute it freely. If a different Ubuntu release or kernel line behaves differently, please open an issue or a pull request.

Maintained by [GonzaBot](https://github.com/GonzaBot).