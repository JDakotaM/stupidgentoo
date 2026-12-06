# stupidgentoo

A step-by-step guide to installing a **slim, low-memory, gaming-ready** Gentoo Linux from the
**minimal install CD** on a **Dell Latitude 3390 (2-in-1)**, then setting up a lightweight desktop:

**ly** (display manager) → **i3** (window manager) → **polybar** (bar) → **rofi** (launcher) → **firefox** (browser) → **Steam**

…or, if you'd rather have a traditional desktop, an **optional XFCE** setup instead of (or next
to) i3.

| Hardware | Value |
|---|---|
| Machine | Dell Latitude 3390 2-in-1 |
| CPU | Intel Core i5-8350U (4 cores / 8 threads, Kaby Lake-R, supports x86-64-v3/AVX2) |
| GPU | Intel UHD Graphics 620 (integrated) |
| RAM | 16 GB |
| Target disk | `/dev/sda` (M.2 SATA SSD) |
| Firmware | UEFI |

Choices made in this guide (all standard Gentoo options):

- **Init system:** OpenRC
- **Profile:** `default/linux/amd64/23.0/desktop` (multilib, which Steam needs)
- **Kernel:** `sys-kernel/gentoo-kernel-bin` (prebuilt distribution kernel, no manual config needed)
- **Bootloader:** GRUB (UEFI)
- **Binary packages:** the official Gentoo binhost is enabled to cut compile time a lot
- **Networking:** **iwd** (Wi-Fi, with its own built-in DHCP) – much lighter than NetworkManager + wpa_supplicant
- **Swap:** **zram** (compressed swap in RAM) first, the disk swap partition only as a fallback
- **Audio:** PipeWire
- **Terminal:** xterm (a fraction of the memory of GPU terminals like alacritty)
- **Gaming:** Mesa Vulkan (ANV), GameMode, MangoHud, Steam + Proton

> ⚠️ **This erases everything on `/dev/sda`.** Back up anything you care about first.
> Commands prefixed with `#` are run as root; `$` means run as your normal user.
> Anything in `<ANGLE_BRACKETS>` should be replaced with your own value.

---

## Table of contents

1. [Prepare the install USB](#1-prepare-the-install-usb)
2. [Dell BIOS/UEFI settings](#2-dell-biosuefi-settings)
3. [Boot the minimal CD](#3-boot-the-minimal-cd)
4. [Get online](#4-get-online)
5. [Partition the disk](#5-partition-the-disk)
6. [Create filesystems and mount](#6-create-filesystems-and-mount)
7. [Install the stage3 tarball](#7-install-the-stage3-tarball)
8. [Configure make.conf](#8-configure-makeconf)
9. [Chroot into the new system](#9-chroot-into-the-new-system)
10. [Configure Portage, binhost and profile](#10-configure-portage-binhost-and-profile)
11. [Timezone, locale, hostname](#11-timezone-locale-hostname)
12. [Firmware, microcode and kernel](#12-firmware-microcode-and-kernel)
13. [fstab](#13-fstab)
14. [System tools and services](#14-system-tools-and-services)
15. [Networking with iwd](#15-networking-with-iwd)
16. [Trim memory use](#16-trim-memory-use)
17. [Users and sudo](#17-users-and-sudo)
18. [Bootloader (GRUB)](#18-bootloader-grub)
19. [Reboot into Gentoo](#19-reboot-into-gentoo)
20. [Desktop: Xorg, fonts, audio](#20-desktop-xorg-fonts-audio)
21. [Install i3](#21-install-i3)
22. [Install polybar](#22-install-polybar)
23. [Install rofi](#23-install-rofi)
24. [(Optional) XFCE desktop](#24-optional-xfce-desktop)
25. [Install firefox](#25-install-firefox)
26. [Install ly](#26-install-ly)
27. [Gaming tweaks](#27-gaming-tweaks)
28. [Install Steam](#28-install-steam)
29. [Laptop extras](#29-laptop-extras)
30. [Troubleshooting](#30-troubleshooting)
31. [Keeping it updated](#31-keeping-it-updated)

---

## 1. Prepare the install USB

You need a USB stick (1 GB or more) and another Linux machine (or the current OS on this laptop).

1. Download the latest minimal ISO from <https://www.gentoo.org/downloads/>
   (under **amd64 → Minimal Installation CD**). The file is named like
   `install-amd64-minimal-<DATE>.iso`.

2. *(Optional but recommended)* verify it:

   ```bash
   $ wget https://distfiles.gentoo.org/releases/amd64/autobuilds/current-install-amd64-minimal/install-amd64-minimal-<DATE>.iso.asc
   $ gpg --auto-key-locate=clear,nodefault,wkd --locate-key releng@gentoo.org
   $ gpg --verify install-amd64-minimal-<DATE>.iso.asc
   ```

3. Plug in the USB stick and find its device name. **Do not guess** – on this laptop the
   internal SSD is `/dev/sda`, so the stick will usually be `/dev/sdb`:

   ```bash
   $ lsblk
   ```

4. Write the ISO (replace `/dev/sdX` with the **USB stick**, not your SSD):

   ```bash
   $ sudo dd if=install-amd64-minimal-<DATE>.iso of=/dev/sdX bs=4M status=progress oflag=sync
   ```

---

## 2. Dell BIOS/UEFI settings

Reboot and press **F2** repeatedly at the Dell logo to enter setup. Change:

| Setting | Location (roughly) | Set to |
|---|---|---|
| **SATA Operation** | System Configuration → SATA Operation | **AHCI** (Dell often ships "RAID On", which can hide the disk from Linux) |
| **Secure Boot** | Secure Boot → Secure Boot Enable | **Disabled** |
| **Boot mode** | General → Boot Sequence | **UEFI** (legacy option ROMs off) |
| **USB boot** | System Configuration → USB Configuration | Enable Boot Support |

> If Windows is still on the disk and you switch RAID → AHCI, Windows will stop booting.
> That doesn't matter here since we're wiping the disk.

Apply, save and exit.

---

## 3. Boot the minimal CD

1. With the USB stick in, power on and press **F12** for the one-time boot menu.
2. Pick the USB stick under **UEFI BOOT**.
3. At the GRUB menu, pick the default Gentoo entry.
4. Pick a keymap when asked (just press Enter for US).
5. You'll get a root shell: `livecd ~ #`.

Confirm the system booted in UEFI mode (this directory must exist):

```bash
# ls /sys/firmware/efi
```

Confirm the internal disk really is `/dev/sda` (it should be about the size of your SSD and
**not** the USB stick):

```bash
# lsblk -o NAME,SIZE,MODEL,TRAN
```

> If the USB stick shows up as `sda` and the SSD as `sdb`, use the SSD's name everywhere this
> guide says `/dev/sda`.

*(Optional)* Set a root password and start SSH so you can copy and paste commands from another computer:

```bash
# passwd
# rc-service sshd start
# ip a        # note the IP address, then: ssh root@<IP> from the other machine
```

---

## 4. Get online

### Option A – Ethernet / USB tethering (easiest)

Plug in a USB Ethernet adapter, or tether your phone over USB. DHCP should configure it
automatically. Test it:

```bash
# ping -c 3 gentoo.org
```

### Option B – Wi-Fi

The 3390 ships with either an **Intel Wireless-AC 8265** (`iwlwifi`) or a **Qualcomm QCA61x4**
(`ath10k`). Both work on the live CD. See which one you have:

```bash
# lspci -k | grep -A3 -i network
# ip link        # the Wi-Fi interface is usually something like wlp1s0 or wlan0
```

Quick and easy:

```bash
# net-setup <WIFI_INTERFACE>
```

Or by hand with wpa_supplicant:

```bash
# wpa_passphrase "<SSID>" "<PASSWORD>" > /etc/wpa.conf
# wpa_supplicant -B -i <WIFI_INTERFACE> -c /etc/wpa.conf
# dhcpcd <WIFI_INTERFACE>
# ping -c 3 gentoo.org
```

> **If Wi-Fi keeps dropping or the IP keeps changing:** recent live CDs start NetworkManager
> on their own, and running `net-setup` more than once starts extra `wpa_supplicant`
> copies. They fight over the card, and each reconnect uses a new random MAC address (so the
> router hands out a new IP and your SSH session dies). Check with
> `ps -ef | grep -E "wpa_|dhcpcd|NetworkManager"`. To fix it, keep exactly one of each:
>
> ```bash
> # rc-service NetworkManager stop
> # pkill wpa_supplicant; pkill dhcpcd
> # ip link set <WIFI_INTERFACE> down
> # ip link set <WIFI_INTERFACE> address $(ethtool -P <WIFI_INTERFACE> | awk '{print $3}')   # real MAC
> # ip link set <WIFI_INTERFACE> up
> # wpa_supplicant -B -i <WIFI_INTERFACE> -c /etc/wpa_supplicant/wpa_supplicant.conf
> # dhcpcd <WIFI_INTERFACE>
> # iw dev <WIFI_INTERFACE> set power_save off
> ```
>
> If you're installing over SSH, run the long steps (`@world`, Steam) inside `tmux` so a
> dropped connection doesn't kill them.

> wpa_supplicant is only used on the live CD. The installed system uses **iwd** instead
> (set up in [step 15](#15-networking-with-iwd)).

Sync the clock (stage3 signature checks and TLS need the right time):

```bash
# chronyd -q
```

---

## 5. Partition the disk

Layout (GPT, UEFI):

| Partition | Size | Type | Filesystem | Mount point |
|---|---|---|---|---|
| `/dev/sda1` | 1 GiB | EFI System | FAT32 | `/efi` |
| `/dev/sda2` | 4 GiB | Linux swap | swap | – |
| `/dev/sda3` | rest of disk | Linux filesystem | ext4 | `/` |

> The main swap in this guide is **zram** (compressed RAM, set up in
> [step 16](#16-trim-memory-use)). The disk swap is just a low-priority safety net, so 4 GiB is
> plenty. Make it 17 GiB instead if you plan to set up hibernation later.

First wipe any old partition table and filesystem signatures so you start clean:

```bash
# wipefs -a /dev/sda
```

Then run cfdisk. The `-z` flag starts with an empty partition table:

```bash
# cfdisk -z /dev/sda
```

cfdisk is a menu-driven program. Use **↑/↓** to pick a row (a partition or "Free space"),
**←/→** to pick a button at the bottom (`[ New ]`, `[ Type ]`, `[ Write ]` …), and **Enter**
to press it.

1. **Select label type:** choose **`gpt`**.
2. **EFI partition:** with "Free space" highlighted, choose `[ New ]`, type `1G`, press Enter.
   Then choose `[ Type ]` and pick **EFI System**.
3. **Swap partition:** press **↓** to highlight "Free space", choose `[ New ]`, type `4G`,
   press Enter. Then choose `[ Type ]` and pick **Linux swap**.
4. **Root partition:** press **↓** to highlight "Free space", choose `[ New ]` and press Enter
   to accept the default size (the rest of the disk). The type defaults to
   **Linux filesystem**, so there is nothing to change.
5. **Double-check** that the table matches the layout above (`/dev/sda1` EFI System,
   `/dev/sda2` Linux swap, `/dev/sda3` Linux filesystem).
6. Choose `[ Write ]`, type **`yes`** and press Enter.
7. Choose `[ Quit ]`.

---

## 6. Create filesystems and mount

```bash
# mkfs.vfat -F 32 /dev/sda1
# mkswap /dev/sda2
# swapon /dev/sda2
# mkfs.ext4 /dev/sda3

# mkdir -p /mnt/gentoo
# mount /dev/sda3 /mnt/gentoo
# mkdir -p /mnt/gentoo/efi
# mount /dev/sda1 /mnt/gentoo/efi
```

---

## 7. Install the stage3 tarball

Use the **desktop OpenRC** stage3. It already has the desktop profile and many desktop USE
flags set, and it's **multilib** (32-bit libraries can be built), which Steam needs.

```bash
# cd /mnt/gentoo

# BASE=https://distfiles.gentoo.org/releases/amd64/autobuilds
# STAGE=$(wget -qO- $BASE/latest-stage3-amd64-desktop-openrc.txt | grep 'tar.xz' | awk '{print $1}')
# echo $STAGE
# wget $BASE/$STAGE $BASE/$STAGE.asc
```

*(Optional)* verify it. The Gentoo release key ships on the live CD, but it isn't in root's
keyring yet, so import it first (otherwise `gpg` says "Can't check signature: No public key"):

```bash
# gpg --import /usr/share/openpgp-keys/gentoo-release.asc
# gpg --verify stage3-*.tar.xz.asc        # look for "Good signature"
```

Unpack it. **The flags matter**: they keep file permissions, xattrs and ownership correct.

```bash
# tar xpvf stage3-*.tar.xz --xattrs-include='*.*' --numeric-owner -C /mnt/gentoo
# rm stage3-*.tar.xz*
```

> Prefer a menu instead? Run `links https://www.gentoo.org/downloads/mirrors/`, pick a mirror,
> go to `releases/amd64/autobuilds/current-stage3-amd64-desktop-openrc/` and press `d` on
> the `.tar.xz` file to download it.

---

## 8. Configure make.conf

```bash
# nano /mnt/gentoo/etc/portage/make.conf
```

Replace its contents with:

```bash
# --- Compiler flags ---
# -march=native tunes for the i5-8350U (Kaby Lake / skylake target).
COMMON_FLAGS="-march=native -O2 -pipe"
CFLAGS="${COMMON_FLAGS}"
CXXFLAGS="${COMMON_FLAGS}"
FCFLAGS="${COMMON_FLAGS}"
FFLAGS="${COMMON_FLAGS}"
RUSTFLAGS="${RUSTFLAGS} -C target-cpu=native"

# --- Parallelism ---
# 8 threads, 16 GB RAM. -l8 stops new jobs when the load average goes above 8.
MAKEOPTS="-j8 -l8"
EMERGE_DEFAULT_OPTS="--jobs=2 --load-average=8"

# --- Binary packages from the official Gentoo binhost ---
FEATURES="getbinpkg binpkg-request-signature"

# --- Hardware ---
VIDEO_CARDS="intel"
INPUT_DEVICES="libinput"

# --- Global USE flags ---
# The desktop profile already turns on X, alsa, dbus, elogind, etc.
# The "-" flags strip out things this laptop doesn't use, so fewer daemons and
# libraries get pulled in (less RAM, less disk, shorter updates):
#   -networkmanager   we use iwd instead
#   -cups             no printing daemon (remove the "-" if you need to print)
#   -qt5 -qt6         nothing in this guide needs Qt
#   -wayland          this is an X11 setup
#   -gnome -kde -plasma -systemd   not used
#   -doc -handbook -test           no docs/test suites
# vulkan              Mesa's Intel Vulkan driver (ANV), needed for Proton/DXVK games
USE="X elogind dbus pipewire pulseaudio vulkan -networkmanager -cups -qt5 -qt6 -wayland -gnome -kde -plasma -systemd -doc -handbook -test"

# --- Licenses ---
# Free software plus redistributable firmware (needed for linux-firmware).
ACCEPT_LICENSE="-* @FREE @BINARY-REDISTRIBUTABLE"

# --- Bootloader ---
GRUB_PLATFORMS="efi-64"

# --- Locale ---
L10N="en en-US"
LC_MESSAGES=C.UTF-8
```

> **Trade-off:** the binhost's packages are built with the desktop profile's default USE flags.
> Every flag you turn off makes a few more packages compile from source instead of downloading.
> The flags above are a good middle ground. If you'd rather never compile, delete the `-cups
> -qt5 -qt6 -doc -handbook -test` part.

---

## 9. Chroot into the new system

Copy DNS info:

```bash
# cp --dereference /etc/resolv.conf /mnt/gentoo/etc/
```

Mount the pseudo-filesystems and chroot. **Option A** (newer live CDs include `arch-chroot`,
which does all of this for you):

```bash
# arch-chroot /mnt/gentoo
```

**Option B** (manual, the classic Handbook way):

```bash
# mount --types proc /proc /mnt/gentoo/proc
# mount --rbind /sys /mnt/gentoo/sys
# mount --make-rslave /mnt/gentoo/sys
# mount --rbind /dev /mnt/gentoo/dev
# mount --make-rslave /mnt/gentoo/dev
# mount --bind /run /mnt/gentoo/run
# mount --make-slave /mnt/gentoo/run
# chroot /mnt/gentoo /bin/bash
```

Then, in both cases:

```bash
# source /etc/profile
# export PS1="(chroot) ${PS1}"
```

> Everything from here until the reboot happens **inside the chroot**.

---

## 10. Configure Portage, binhost and profile

### Sync the Gentoo repository

```bash
# emerge-webrsync
# emerge --sync --quiet      # optional: brings it fully up to date
```

### Point the binhost at x86-64-v3

The i5-8350U supports AVX2, so it can use the faster **x86-64-v3** binary packages. The stage3
ships a binhost config pointing at the generic `x86-64` packages. Edit it:

```bash
# nano /etc/portage/binrepos.conf/gentoo.conf
```

Change `priority` and the end of `sync-uri`, and keep the other lines:

```ini
[gentoo]
priority = 9999
sync-uri = https://distfiles.gentoo.org/releases/amd64/binpackages/23.0/x86-64-v3/
location = /var/cache/binhost/gentoo
verify-signature = true
```

Set up the binpkg signing keyring:

```bash
# getuto
```

> Portage only uses a binary package when its USE flags match yours. Anything that doesn't
> match gets compiled from source with your `-march=native` flags. That's expected.

### Check the profile

```bash
# eselect profile list
```

Make sure `default/linux/amd64/23.0/desktop` (**not** the `systemd`, `gnome`/`plasma` or
`no-multilib` variants) has the `*`. If it doesn't, set it by number:

```bash
# eselect profile set <NUMBER>
```

> Don't pick a `no-multilib` profile: Steam needs 32-bit libraries.

### Set CPU-specific flags

```bash
# emerge --ask --oneshot app-portage/cpuid2cpuflags
# cpuid2cpuflags > /etc/portage/package.use/00cpu-flags
# cat /etc/portage/package.use/00cpu-flags
```

The file should contain exactly one line starting with `*/* CPU_FLAGS_X86:`. (Current
`cpuid2cpuflags` already prints the `*/*` prefix; older guides that wrap it in
`echo "*/* $(cpuid2cpuflags)"` end up with a broken `*/* */* …` line.)

### Update @world

```bash
# emerge --ask --verbose --update --deep --newuse @world
```

Most packages come from the binhost, but anything whose USE flags differ from the binhost's
has to compile. With the step 8 flags that's a few dozen packages (mesa, gtk4, libclc,
vulkan-loader, libdrm, grub, …) – about **1.5 hours** on the i5-8350U. Afterwards, clean out
anything the trimmed USE flags made unnecessary:

```bash
# emerge --ask --depclean
```

---

## 11. Timezone, locale, hostname

### Timezone

```bash
# ls /usr/share/zoneinfo        # find your region, e.g. America/Chicago
# ln -sf ../usr/share/zoneinfo/<REGION>/<CITY> /etc/localtime
```

### Locale

```bash
# nano /etc/locale.gen
```

Uncomment (or add):

```
en_US.UTF-8 UTF-8
C.UTF-8 UTF-8
```

```bash
# locale-gen
# eselect locale list
# eselect locale set <NUMBER_FOR_en_US.utf8>
# env-update && source /etc/profile && export PS1="(chroot) ${PS1}"
```

### Hostname and hosts

```bash
# echo 'hostname="stupidgentoo"' > /etc/conf.d/hostname
# echo "stupidgentoo" > /etc/hostname
```

```bash
# nano /etc/hosts
```

```
127.0.0.1   localhost
::1         localhost
127.0.1.1   stupidgentoo.localdomain stupidgentoo
```

### Keymap (only if you're not using US)

```bash
# nano /etc/conf.d/keymaps
```

---

## 12. Firmware, microcode and kernel

### Firmware and microcode

`linux-firmware` covers Wi-Fi (iwlwifi/ath10k), Bluetooth, and the i915 GPU firmware.
`intel-microcode` gets CPU bug fixes and security patches.

```bash
# mkdir -p /etc/portage/package.license
# echo "sys-firmware/intel-microcode intel-ucode" > /etc/portage/package.license/microcode
# echo "sys-kernel/linux-firmware linux-fw-redistributable" > /etc/portage/package.license/firmware

# emerge --ask sys-kernel/linux-firmware sys-firmware/intel-microcode sys-firmware/sof-firmware
```

> `sof-firmware` doesn't hurt, and it's needed if the audio ever comes up through the SOF
> driver instead of plain HDA.

*(Optional, saves ~400 MB of disk)* only keep the firmware this laptop needs by enabling
`savedconfig` for linux-firmware. See
<https://wiki.gentoo.org/wiki/Linux_firmware#Savedconfig>. Skip it if you're not sure – it
doesn't affect RAM.

### installkernel (generates the initramfs and updates GRUB on every kernel install)

```bash
# echo "sys-kernel/installkernel dracut grub" > /etc/portage/package.use/installkernel
# emerge --ask sys-kernel/installkernel
```

### The kernel

`gentoo-kernel-bin` is a prebuilt, fully modular kernel with sensible defaults. It supports
all the 3390's hardware (i915, iwlwifi/ath10k, touchscreen, touchpad, sensors), plus zram,
everything iwd needs, and the `ntsync`/`futex_waitv` features Proton uses – without manual
configuration. Because it's modular, only the drivers your hardware actually uses get loaded
into RAM.

```bash
# emerge --ask sys-kernel/gentoo-kernel-bin
```

Check that a kernel and initramfs landed in `/boot`:

```bash
# ls /boot
# expect: vmlinuz-<version>-gentoo-dist, initramfs-<version>-gentoo-dist.img, ...
```

> Want to compile your own later? Swap to `sys-kernel/gentoo-kernel` (same config, built from
> source), or `sys-kernel/gentoo-sources` for a fully manual `make menuconfig` kernel.

#### *(Optional)* Build `gentoo-kernel` on a faster PC

Compiling `gentoo-kernel` on the 8350U takes about 3 hours. If you have a faster Linux PC on
the same network, build it there as a binary package and install that on the laptop.

> **Don't bother with distcc for this.** Over Wi-Fi it barely helps: the laptop still has to
> preprocess every file itself, and in testing it managed ~105 objects/min – about the same as
> building locally.

What works is a **container made from the laptop's own system**, so the compiler and binutils
are identical:

1. Turn off the debug build (it's on by default and makes the build much bigger and slower):

   ```bash
   # echo "sys-kernel/gentoo-kernel -debug" > /etc/portage/package.use/kernel
   # emerge --fetchonly sys-kernel/gentoo-kernel     # download the sources
   ```

2. Copy the laptop's root filesystem and distfiles to the PC (from the live CD, with the
   chroot's `/proc`, `/sys`, `/dev` mounts excluded), and import it as a Docker/Podman image:

   ```bash
   # on the laptop (live CD, outside the chroot)
   tar -C /mnt/gentoo --exclude=./proc --exclude=./sys --exclude=./dev --exclude=./run \
       --exclude=./var/cache/distfiles -cf - . | zstd -T0 | ssh you@pc 'cat > rootfs.tar.zst'
   # on the PC
   zstd -dc rootfs.tar.zst | docker import - laptop-build
   ```

3. Build it on the PC. Use `-march=skylake` (the 8350U's architecture) – **not** `-march=native`,
   which would target the PC's CPU and give you a kernel that may not boot on the laptop:

   ```bash
   docker run --rm -v $PWD/distfiles:/var/cache/distfiles -v $PWD/pkgs:/var/cache/binpkgs \
     laptop-build bash -c '
       export CFLAGS="-march=skylake -mtune=skylake -O2 -pipe" CXXFLAGS="$CFLAGS" MAKEOPTS="-j$(nproc)"
       export FEATURES="-sandbox -usersandbox -ipc-sandbox -network-sandbox -pid-sandbox buildpkg -getbinpkg -binpkg-request-signature"
       emerge --buildpkgonly --nodeps --usepkg=n sys-kernel/gentoo-kernel'
   ```

   On a 16-thread PC this took about 30 minutes.

4. Copy `pkgs/sys-kernel/gentoo-kernel/*.gpkg.tar` into the laptop's
   `/var/cache/binpkgs/sys-kernel/gentoo-kernel/` and install it. Your own package isn't
   signed, so turn off signature checking for this one install, and keep Portage from
   grabbing the official binhost's build instead:

   ```bash
   # FEATURES="-binpkg-request-signature" emaint binhost --fix
   # FEATURES="-binpkg-request-signature" emerge --usepkgonly \
       --getbinpkg-exclude sys-kernel/gentoo-kernel sys-kernel/gentoo-kernel
   ```

   installkernel then builds the initramfs and updates GRUB as usual.

> Building from source on the laptop itself? Add `--usepkg-exclude sys-kernel/gentoo-kernel
> --getbinpkg-exclude sys-kernel/gentoo-kernel`, or emerge just installs the binhost's
> prebuilt copy.

---

## 13. fstab

Get the UUIDs:

```bash
# blkid /dev/sda1 /dev/sda2 /dev/sda3
```

```bash
# nano /etc/fstab
```

```
# <fs>                                     <mountpoint>  <type>  <opts>                          <dump> <pass>
UUID=<UUID_OF_SDA1>                        /efi          vfat    umask=0077                      0      2
UUID=<UUID_OF_SDA2>                        none          swap    sw,pri=10                       0      0
UUID=<UUID_OF_SDA3>                        /             ext4    defaults,noatime,commit=60      0      1
tmpfs                                      /tmp          tmpfs   rw,nosuid,nodev,size=2G,mode=1777  0   0
```

- `pri=10` gives the disk swap a **lower** priority than zram (which gets 100), so it's only
  used if zram fills up.
- `noatime,commit=60` cuts down on SSD writes.
- `/tmp` on tmpfs only uses RAM for what's actually in it; `size=2G` is a cap, not a reservation.

> Shortcut to append the UUIDs without retyping them, then fix up the lines in nano:
> `blkid -s UUID -o value /dev/sda1 >> /etc/fstab` (repeat for sda2/sda3).

---

## 14. System tools and services

Only the essentials. (`mlocate` and its nightly indexing cron job, and NetworkManager, are
deliberately left out.)

```bash
# emerge --ask app-admin/sysklogd sys-process/cronie net-misc/chrony sys-fs/dosfstools sys-fs/e2fsprogs app-shells/bash-completion app-admin/sudo app-editors/vim dev-vcs/git app-admin/ps_mem
```

Turn on the services:

```bash
# rc-update add sysklogd default
# rc-update add cronie default
# rc-update add chronyd default
# rc-update add elogind boot
# rc-update add dbus default
```

Set the root password:

```bash
# passwd
```

> If the password is rejected as too simple, edit `/etc/security/passwdqc.conf` (e.g. set
> `enforce=none`) and try again.

---

## 15. Networking with iwd

[iwd](https://wiki.gentoo.org/wiki/Iwd) is Intel's wireless daemon. It replaces both
NetworkManager **and** wpa_supplicant, and has a built-in DHCP client, so one small daemon
(~5 MB of RAM) does everything. NetworkManager + wpa_supplicant + dhcp is usually 30–50 MB.

### Install

```bash
# emerge --ask net-wireless/iwd net-dns/openresolv
```

`openresolv` provides the `resolvconf` command, which iwd uses to write `/etc/resolv.conf`.

### Configure

```bash
# mkdir -p /etc/iwd
# nano /etc/iwd/main.conf
```

```ini
[General]
# Let iwd handle DHCP and IP addresses itself (no dhcpcd needed for Wi-Fi)
EnableNetworkConfiguration=true

[Network]
# Write DNS servers through openresolv (there's no systemd-resolved on OpenRC)
NameResolvingService=resolvconf
EnableIPv6=true
```

### Enable the service

```bash
# rc-update add iwd default
```

> Make sure nothing else is fighting over Wi-Fi: don't enable `wpa_supplicant`, `dhcpcd` (for
> Wi-Fi), or `NetworkManager`. Check with `rc-update show | grep -Ei 'wpa|dhcp|network'`.

### *(Optional)* Ethernet / USB tethering

iwd only handles Wi-Fi. If you also plug in Ethernet or tether a phone over USB, use dhcpcd
for **wired interfaces only**:

```bash
# emerge --ask net-misc/dhcpcd
# echo "denyinterfaces wlan*" >> /etc/dhcpcd.conf
# rc-update add dhcpcd default
```

### Using iwd (after you reboot)

iwd names the Wi-Fi interface **`wlan0`**.

```bash
$ iwctl device list                        # shows wlan0
$ iwctl station wlan0 scan
$ iwctl station wlan0 get-networks
$ iwctl station wlan0 connect "<SSID>"     # asks for the passphrase
$ iwctl station wlan0 show                 # connection status
$ iwctl known-networks list                # saved networks (auto-connect)
```

Or just run `iwctl` for an interactive prompt with tab completion. Saved networks live in
`/var/lib/iwd/`.

> Your user needs to be in the `wheel` group (set up in step 17) to talk to iwd without sudo.

---

## 16. Trim memory use

### zram swap (compressed RAM)

zram makes a swap device that lives in RAM but is compressed (usually 3–4×). When memory gets
tight, the kernel compresses idle pages instead of writing them to the SSD, which is far
faster and kinder to the disk. It's the single best memory win on this laptop, especially
with Steam + Firefox open at once.

Create a start script:

```bash
# nano /etc/local.d/zram.start
```

```bash
#!/bin/sh
# 8 GiB of zram swap, compressed with zstd, at a higher priority than the disk swap
modprobe zram num_devices=1
echo zstd > /sys/block/zram0/comp_algorithm
echo 8G   > /sys/block/zram0/disksize
mkswap /dev/zram0 >/dev/null
swapon -p 100 /dev/zram0
```

And a stop script:

```bash
# nano /etc/local.d/zram.stop
```

```bash
#!/bin/sh
swapoff /dev/zram0 2>/dev/null
echo 1 > /sys/block/zram0/reset 2>/dev/null
```

```bash
# chmod +x /etc/local.d/zram.start /etc/local.d/zram.stop
# rc-update add local default    # already enabled on a fresh stage3 – harmless
```

### sysctl tuning

```bash
# nano /etc/sysctl.d/99-stupidgentoo.conf
```

```ini
# Swapping to zram is cheap, so let the kernel use it more eagerly and keep
# more RAM free for the page cache and games.
vm.swappiness = 100
# Don't read ahead when swapping in from zram (it isn't a spinning disk)
vm.page-cluster = 0
```

> zswap (a different compressed-swap feature) should be off so it doesn't double-compress in
> front of zram. That's done with `zswap.enabled=0` on the kernel command line in step 27.

OpenRC's `sysctl` service (already in the boot runlevel) applies this at every boot.

### Fewer text consoles

Each `agetty` login prompt is its own process. Keep `tty1` (your rescue login) and `tty2`
(for now – ly takes it over in step 26), and turn off the rest:

```bash
# nano /etc/inittab
```

Comment out `c3` through `c6`:

```
c1:12345:respawn:/sbin/agetty 38400 tty1 linux
c2:2345:respawn:/sbin/agetty 38400 tty2 linux
#c3:2345:respawn:/sbin/agetty 38400 tty3 linux
#c4:2345:respawn:/sbin/agetty 38400 tty4 linux
#c5:2345:respawn:/sbin/agetty 38400 tty5 linux
#c6:2345:respawn:/sbin/agetty 38400 tty6 linux
```

### Checking memory use later

```bash
$ free -h                  # zram shows up under Swap
$ swapon --show            # zram0 (prio 100) and sda2 (prio 10)
$ zramctl                  # how well zram is compressing
$ sudo ps_mem | tail -20   # the biggest programs, counting shared memory properly
$ rc-status                # every running service – disable what you don't use
```

A freshly booted i3 desktop from this guide should sit around **250–350 MB** used.

---

## 17. Users and sudo

```bash
# useradd -m -G users,wheel,audio,video,input,usb -s /bin/bash dakota
# passwd dakota
```

Let `wheel` use sudo:

```bash
# EDITOR=nano visudo
```

Uncomment this line:

```
%wheel ALL=(ALL:ALL) ALL
```

---

## 18. Bootloader (GRUB)

```bash
# emerge --ask --noreplace sys-boot/grub sys-boot/efibootmgr
# grub-install --target=x86_64-efi --efi-directory=/efi --bootloader-id=gentoo
```

**Dell-specific:** some Dell firmware ignores custom NVRAM entries. To be safe, also install
to the fallback path that every UEFI firmware checks:

```bash
# grub-install --target=x86_64-efi --efi-directory=/efi --removable
```

Generate the config:

```bash
# grub-mkconfig -o /boot/grub/grub.cfg
```

You should see it find `vmlinuz-...-gentoo-dist` and an initrd line listing
`/boot/intel-uc.img` and the initramfs. GRUB loads the microcode from `intel-uc.img`
(installed by `intel-microcode`) before the initramfs, so there's nothing else to set up.

---

## 19. Reboot into Gentoo

```bash
# exit                           # leave the chroot
# cd
# umount -l /mnt/gentoo/dev{/shm,/pts,}
# umount -R /mnt/gentoo
# reboot
```

Remove the USB stick when the screen goes black. If GRUB doesn't show up, press **F12** and
pick **gentoo** (or the SSD's UEFI entry).

Log in as **dakota** at the text console and connect to Wi-Fi with iwd:

```bash
$ iwctl station wlan0 scan
$ iwctl station wlan0 get-networks
$ iwctl station wlan0 connect "<SSID>"
$ ping -c 3 gentoo.org
```

Check that zram is active:

```bash
$ swapon --show
```

🎉 You now have a working base Gentoo system. Everything below is the desktop.

---

## 20. Desktop: Xorg, fonts, audio

Do this from your user account with `sudo`.

### Enable GURU

A few packages in this guide (brightnessctl, ly, mangohud) are only in **GURU**, the official
Gentoo user repository. Enable it first:

```bash
$ sudo emerge --ask app-eselect/eselect-repository
$ sudo eselect repository enable guru
$ sudo emerge --sync guru
$ sudo mkdir -p /etc/portage/package.accept_keywords
```

### Xorg

```bash
$ sudo emerge --ask x11-base/xorg-server x11-apps/xinit x11-apps/xauth x11-apps/xrandr x11-apps/setxkbmap x11-apps/xinput
```

With `VIDEO_CARDS="intel"`, Xorg uses the built-in **modesetting** driver with glamor, which is
the right choice for UHD 620. Don't install `xf86-video-intel`.

### Fonts

```bash
$ sudo emerge --ask media-fonts/noto media-fonts/dejavu media-fonts/liberation-fonts media-fonts/fontawesome
```

> `noto-emoji` was dropped to save space. Add `media-fonts/noto-emoji` back if you want color
> emoji in Firefox.

### Audio (PipeWire)

```bash
$ sudo mkdir -p /etc/portage/package.use
$ echo "media-video/pipewire sound-server" | sudo tee /etc/portage/package.use/pipewire
$ sudo emerge --ask media-video/pipewire media-video/wireplumber media-sound/pavucontrol
```

On OpenRC, PipeWire runs per user and gets started from the i3 config with
`gentoo-pipewire-launcher` (covered in the i3 section).

### Small useful tools

`brightnessctl` comes from GURU and is only keyworded `~amd64`:

```bash
$ echo "app-misc/brightnessctl ~amd64" | sudo tee /etc/portage/package.accept_keywords/brightnessctl
$ sudo emerge --ask x11-terms/xterm media-gfx/feh x11-misc/dunst app-misc/brightnessctl x11-misc/xss-lock x11-misc/i3lock media-gfx/maim x11-misc/xclip x11-themes/papirus-icon-theme
```

- **xterm** – terminal (i3 needs one). Uses ~5–10 MB vs ~50+ MB for alacritty/kitty.
- **feh** – wallpaper
- **dunst** – notifications
- **brightnessctl** – screen brightness keys
- **i3lock / xss-lock** – lock the screen on suspend
- **maim / xclip** – screenshots
- **papirus-icon-theme** – icons for rofi

> **No compositor by default.** picom costs RAM and adds input lag in games. If you see screen
> tearing in videos, install `x11-misc/picom` and add `exec --no-startup-id picom -b
> --unredir-if-possible` to the i3 config (`--unredir-if-possible` turns it off for fullscreen
> games).

### Make xterm look decent

```bash
$ nano ~/.Xresources
```

```
XTerm*faceName:        Noto Sans Mono
XTerm*faceSize:        11
XTerm*background:      #1e1e2e
XTerm*foreground:      #cdd6f4
XTerm*cursorColor:     #f5e0dc
XTerm*saveLines:       5000
XTerm*scrollBar:       false
XTerm*selectToClipboard: true
XTerm*termName:        xterm-256color
XTerm*metaSendsEscape: true
```

The i3 config below loads this with `xrdb`.

### Touchpad tap-to-click

```bash
$ sudo mkdir -p /etc/X11/xorg.conf.d
$ sudo nano /etc/X11/xorg.conf.d/30-touchpad.conf
```

```
Section "InputClass"
    Identifier "touchpad"
    MatchIsTouchpad "on"
    Driver "libinput"
    Option "Tapping" "on"
    Option "NaturalScrolling" "true"
    Option "DisableWhileTyping" "on"
EndSection
```

The touchscreen also works through libinput with no extra configuration.

---

## 21. Install i3

> Only want XFCE? Skip steps 21–23 and go to [step 24](#24-optional-xfce-desktop).

```bash
$ sudo emerge --ask x11-wm/i3
```

> Modern i3 (4.22+) includes gaps, so `i3-gaps` isn't needed. We use polybar instead of
> `i3status`/`i3bar`.

Copy the default config:

```bash
$ mkdir -p ~/.config/i3
$ cp /etc/i3/config ~/.config/i3/config
```

Use the **Super/Windows key** as the modifier instead of Alt:

```bash
$ sed -i 's/^set \$mod Mod1/set $mod Mod4/' ~/.config/i3/config
```

Remove the built-in i3bar. Open the config, find the `bar { ... }` block near the bottom and
**delete the whole block**:

```bash
$ nano ~/.config/i3/config
```

Replace the dmenu binding with rofi:

```bash
$ sed -i 's|^bindsym \$mod+d exec.*|bindsym $mod+d exec --no-startup-id rofi -show drun|' ~/.config/i3/config
```

The default config also starts `nm-applet` and binds `$mod+Return` to `i3-sensible-terminal`.
Remove both so they don't conflict with the lines below:

```bash
$ sed -i '/nm-applet/d; /i3-sensible-terminal/d' ~/.config/i3/config
```

Then add this to the **end** of `~/.config/i3/config`:

```bash
# ---------- stupidgentoo additions ----------

# Font for window titles
font pango:Noto Sans 10

# Terminal
bindsym $mod+Return exec xterm

# Launchers
bindsym $mod+Tab exec --no-startup-id rofi -show window
bindsym $mod+b exec firefox-bin     # use 'firefox' if you build it from source (step 25)
bindsym $mod+g exec steam

# Gaps / borders
gaps inner 6
gaps outer 2
default_border pixel 2
default_floating_border pixel 2

# Steam: keep it on workspace 9, float its pop-up windows,
# and put games fullscreen on workspace 10
assign [class="^steam$"] 9
for_window [class="^steam$" title="^(Friends List|Steam Settings|Properties|Screenshot Manager)"] floating enable
for_window [class="^steam_app_"] move to workspace 10, fullscreen enable

# Autostart
exec --no-startup-id xrdb -merge ~/.Xresources
exec --no-startup-id gentoo-pipewire-launcher restart
exec --no-startup-id dunst
exec --no-startup-id xss-lock --transfer-sleep-lock -- i3lock -n -c 1e1e2e
exec_always --no-startup-id feh --bg-fill ~/Pictures/wallpaper.jpg
exec_always --no-startup-id ~/.config/polybar/launch.sh

# Volume keys (PipeWire / WirePlumber)
bindsym XF86AudioRaiseVolume exec --no-startup-id wpctl set-volume -l 1.0 @DEFAULT_AUDIO_SINK@ 5%+
bindsym XF86AudioLowerVolume exec --no-startup-id wpctl set-volume @DEFAULT_AUDIO_SINK@ 5%-
bindsym XF86AudioMute        exec --no-startup-id wpctl set-mute @DEFAULT_AUDIO_SINK@ toggle
bindsym XF86AudioMicMute     exec --no-startup-id wpctl set-mute @DEFAULT_AUDIO_SOURCE@ toggle

# Brightness keys
bindsym XF86MonBrightnessUp   exec --no-startup-id brightnessctl set 5%+
bindsym XF86MonBrightnessDown exec --no-startup-id brightnessctl set 5%-

# Screenshots
bindsym Print exec --no-startup-id maim -s | xclip -selection clipboard -t image/png

# Lock
bindsym $mod+Escape exec --no-startup-id i3lock -c 1e1e2e

# Wi-Fi menu (iwd) in a terminal
bindsym $mod+n exec xterm -e iwctl
```

The default config already has `XF86Audio*` lines that use `pactl`. **Delete those** so they
don't conflict with the `wpctl` ones above:

```bash
$ sed -i '/XF86Audio.*pactl/d' ~/.config/i3/config
```

> **Wi-Fi tray icon (optional):** there's no `nm-applet` with iwd. If you want a tray icon,
> `net-wireless/iwgtk` (main tree, keyworded `~amd64`) is a small GTK front end for iwd.
> Keyword it in `/etc/portage/package.accept_keywords/`, install it, and add `exec --no-startup-id iwgtk -i`. Otherwise `Super + n` opens `iwctl`.

Put any image at `~/Pictures/wallpaper.jpg` for feh.

Check the config for errors:

```bash
$ i3 -C -c ~/.config/i3/config
```

---

## 22. Install polybar

```bash
$ echo "x11-misc/polybar i3wm ipc network pulseaudio alsa" | sudo tee /etc/portage/package.use/polybar
$ sudo emerge --ask x11-misc/polybar
```

Find your Wi-Fi interface and battery/AC names (needed for the config):

```bash
$ iwctl device list             # with iwd this is wlan0
$ ls /sys/class/power_supply/   # on the 3390: AC and BAT0
$ ls /sys/class/backlight/      # intel_backlight
```

### Launch script

```bash
$ mkdir -p ~/.config/polybar
$ nano ~/.config/polybar/launch.sh
```

```bash
#!/bin/sh
# Kill running bars and wait for them to exit
pkill -x polybar
while pgrep -u "$(id -u)" -x polybar >/dev/null; do sleep 0.3; done

# Start the bar (log to tmpfs /tmp, truncated each start)
polybar main > /tmp/polybar.log 2>&1 &
```

```bash
$ chmod +x ~/.config/polybar/launch.sh
```

### Config

```bash
$ nano ~/.config/polybar/config.ini
```

```ini
[colors]
background = #1e1e2e
foreground = #cdd6f4
primary    = #89b4fa
alert      = #f38ba8
dim        = #6c7086

[bar/main]
width  = 100%
height = 26
background = ${colors.background}
foreground = ${colors.foreground}

font-0 = "Noto Sans Mono:size=10;2"
font-1 = "Font Awesome 6 Free Solid:size=10;2"

padding-left  = 0
padding-right = 2
module-margin = 1
separator = |
separator-foreground = ${colors.dim}

modules-left   = i3
modules-center = date
modules-right  = pulseaudio backlight network cpu memory battery

enable-ipc   = true
wm-restack   = i3
cursor-click = pointer

[module/i3]
type = internal/i3
pin-workspaces = true
index-sort = true
label-focused = %index%
label-focused-background = ${colors.primary}
label-focused-foreground = ${colors.background}
label-focused-padding = 1
label-unfocused = %index%
label-unfocused-padding = 1
label-visible = %index%
label-visible-padding = 1
label-urgent = %index%
label-urgent-background = ${colors.alert}
label-urgent-padding = 1

[module/date]
type = internal/date
interval = 5
date = %a %b %d
time = %H:%M
label = %date%  %time%

[module/pulseaudio]
type = internal/pulseaudio
format-volume = VOL <label-volume>
label-volume = %percentage%%
label-muted = VOL muted
label-muted-foreground = ${colors.dim}

[module/backlight]
type = internal/backlight
card = intel_backlight
format = BRI <label>
label = %percentage%%

[module/network]
type = internal/network
; iwd names the interface wlan0
interface = wlan0
interval = 5
label-connected = WIFI %essid% %signal%%
label-disconnected = WIFI off
label-disconnected-foreground = ${colors.dim}

[module/cpu]
type = internal/cpu
interval = 3
label = CPU %percentage:2%%

[module/memory]
type = internal/memory
interval = 5
label = RAM %percentage_used:2%%

[module/battery]
type = internal/battery
battery = BAT0
adapter = AC
full-at = 99
poll-interval = 10
label-charging    = CHG %percentage%%
label-discharging = BAT %percentage%%
label-full        = FULL

[settings]
screenchange-reload = true
```

> Text labels are used so the bar works even if Font Awesome's font name is different on your
> system. Check the installed font names with `fc-list | grep -i awesome` if you want to add
> icons. The polling intervals are a bit longer than the defaults to cut idle CPU wake-ups.

Polybar starts automatically from the `exec_always` line in the i3 config. Restart i3 in place
with **$mod+Shift+r** to reload it.

---

## 23. Install rofi

```bash
$ sudo emerge --ask x11-misc/rofi
```

Config:

```bash
$ mkdir -p ~/.config/rofi
$ nano ~/.config/rofi/config.rasi
```

```css
configuration {
    modi: "drun,run,window";
    show-icons: true;
    icon-theme: "Papirus-Dark";
    font: "Noto Sans 11";
    drun-display-format: "{name}";
    display-drun: "apps";
    display-run: "run";
    display-window: "windows";
}

@theme "Arc-Dark"
```

Try other built-in themes with:

```bash
$ rofi-theme-selector
```

Keybinds (from the i3 section):

| Key | Action |
|---|---|
| `Super + d` | App launcher |
| `Super + Tab` | Window switcher |

---

## 24. (Optional) XFCE desktop

XFCE is a full, traditional desktop (panel, start menu, file manager, settings GUI). It's
still light, but it uses roughly **400–550 MB** at idle versus **250–350 MB** for i3, so i3
stays the default in this guide. You can install XFCE **instead of** i3 (skip steps 21–23) or
**alongside** it and pick either one in ly at login.

### Install

```bash
$ sudo emerge --ask xfce-base/xfce4-meta xfce-extra/xfce4-pulseaudio-plugin xfce-extra/xfce4-whiskermenu-plugin xfce-extra/xfce4-notifyd
```

- **xfce4-meta** – the core desktop: xfwm4, panel, Thunar, settings, session manager
- **xfce4-pulseaudio-plugin** – volume control in the panel (works with PipeWire)
- **xfce4-whiskermenu-plugin** – a better start menu
- **xfce4-notifyd** – notifications (don't also run dunst in XFCE)

If you skipped step 20's tools, also install a terminal: `sudo emerge --ask x11-terms/xterm`
(or `x11-terms/xfce4-terminal` for a nicer one that uses a bit more memory).

### Session

Installing XFCE puts `xfce.desktop` in `/usr/share/xsessions/`, so **Xfce Session** shows up in
ly's session list (step 26). To try it right now from a text console instead:

```bash
$ echo "exec startxfce4" > ~/.xinitrc
$ startx
```

### Audio

Gentoo's PipeWire normally starts itself in XFCE through XDG autostart. Check with:

```bash
$ wpctl status
```

If it isn't running, open **Settings → Session and Startup → Application Autostart → Add** and
add the command `gentoo-pipewire-launcher restart`.

### Keep it slim and game-friendly

In **Settings → Session and Startup → Application Autostart**, untick anything you don't use
(e.g. Blueman if you have no Bluetooth devices, the screensaver if you use only `xflock4`).

In **Settings → Window Manager Tweaks → Compositor**:

- Either **untick "Enable display compositing"** (lowest RAM and input lag), or
- keep it on but make sure **"Display fullscreen overlay windows directly"** is ticked, so
  fullscreen games bypass the compositor.

### Wi-Fi

XFCE has no built-in iwd applet. Either use `iwctl` in a terminal (step 15), or install
`net-wireless/iwgtk` (`~amd64`, see the note in step 21) and add `iwgtk -i` to Application
Autostart for a tray icon.

---

## 25. Install firefox

You have two options:

**Option A – `firefox-bin` (recommended for this laptop).** This is Mozilla's official build,
repackaged by Gentoo. It installs in a minute or two and nothing gets compiled.

```bash
$ sudo emerge --ask www-client/firefox-bin
```

**Option B – `firefox` (built from source, or from the binhost if your USE flags match).**
Building from source on the 8350U takes **1–3+ hours**, and the laptop will get hot and loud.

```bash
$ sudo emerge --ask www-client/firefox
```

The commands differ: `firefox-bin` installs as **`firefox-bin`**, the source build as
`firefox`. The i3 config in step 21 binds `Super + b` to `firefox-bin`; change it if you pick
Option B.

### Hardware video decoding (saves a lot of battery on YouTube)

```bash
$ sudo emerge --ask media-libs/libva-intel-media-driver media-video/libva-utils
$ vainfo          # should list H264/HEVC/VP9 profiles via the iHD driver
```

In Firefox, open `about:config` and make sure these are set:

| Key | Value |
|---|---|
| `media.ffmpeg.vaapi.enabled` | `true` |
| `media.hardware-video-decoding.force-enabled` | `true` |

If `vainfo` errors out, add `export LIBVA_DRIVER_NAME=iHD` to `~/.profile`.

### Make Firefox use less RAM

Firefox is usually the biggest thing in memory after a game. In `about:config`:

| Key | Value | Effect |
|---|---|---|
| `dom.ipc.processCount` | `4` | fewer content processes |
| `browser.tabs.unloadOnLowMemory` | `true` | unloads background tabs when RAM is low |
| `browser.sessionhistory.max_total_viewers` | `0` | doesn't keep old pages in memory for back/forward |

Close Firefox before launching heavier games.

---

## 26. Install ly

ly is a small TUI display manager. It's in the **GURU** overlay (enabled in step 20), not the
main tree.

### Install ly

ly is written in Zig. Without help, Portage builds Zig itself from source (which also needs
LLVM – hours of compiling). Install the prebuilt `zig-bin` first; ly's build accepts it:

```bash
$ sudo emerge --ask --oneshot dev-lang/zig-bin:0.16
```

GURU packages are usually only keyworded `~amd64` (testing), so unmask ly:

```bash
$ echo "x11-misc/ly ~amd64" | sudo tee /etc/portage/package.accept_keywords/ly
$ sudo emerge --ask x11-misc/ly
```

> Portage picks the newest ly that works with stable Zig (1.4.x with `zig-bin:0.16` at the
> time of writing). ly 1.5 needs Zig 0.17, which is still `~amd64`; if you want it, also
> keyword `dev-lang/zig-bin` and install `zig-bin:0.17` instead. Check
> <https://gpo.zugaina.org/x11-misc/ly> if the package name or category has changed.

### Give ly its TTY

ly runs on **tty2** by default (`tty = 2` in `/etc/ly/config.ini`). On OpenRC, a normal login
prompt (agetty) already uses tty2, so turn that one off:

```bash
$ sudo nano /etc/inittab
```

Comment out the `c2` line (`c3`–`c6` are already off from step 16):

```
c1:12345:respawn:/sbin/agetty 38400 tty1 linux
#c2:2345:respawn:/sbin/agetty 38400 tty2 linux
#c3:2345:respawn:/sbin/agetty 38400 tty3 linux
...
```

> Keep `c1`, so you always have a plain text login on **Ctrl+Alt+F1** if X ever breaks.

### Enable the ly service

```bash
$ ls /etc/init.d/ | grep -i ly       # should show "ly"
$ sudo rc-update add ly default
```

If the ebuild didn't install an OpenRC script, create `/etc/init.d/ly`:

```bash
#!/sbin/openrc-run

name="ly"
description="TUI display manager"
command="/usr/bin/ly"
command_background=true
pidfile="/run/ly.pid"

depend() {
    need localmount elogind
    after bootmisc dbus
}

start_pre() {
    # make sure ly owns tty2
    chvt 2
}
```

```bash
$ sudo chmod +x /etc/init.d/ly
$ sudo rc-update add ly default
```

> If the custom script misbehaves, the most reliable fallback is to run ly from inittab
> instead:
> replace the `c2` line with `c2:2345:respawn:/usr/bin/ly` and **don't** add the rc service.

### Configure ly (optional)

```bash
$ sudo nano /etc/ly/config.ini
```

Useful settings:

```ini
animation = none          ; the matrix/doom animations keep a CPU core busy at the login screen
clock = %c
hide_borders = false
save = true               ; remember last user and session
```

ly reads the sessions in `/usr/share/xsessions/`. Installing i3 put `i3.desktop` there (and
XFCE put `xfce.desktop`), so **i3** and/or **Xfce Session** will show up in the session list.

### Reboot and log in

```bash
$ sudo reboot
```

Use the arrow keys in ly to pick **i3** (or **Xfce Session**) as the session, type your
password, and you'll land in your desktop.

---

## 27. Gaming tweaks

Be realistic: the UHD 620 is a low-end iGPU. Indie games, older titles, emulators and lighter
esports games run well; recent AAA games mostly won't. Everything below is about squeezing out
as much as the hardware has.

### Vulkan check

The `vulkan` USE flag from step 8 already built Mesa's Intel Vulkan driver (ANV). Check it:

```bash
$ sudo emerge --ask dev-util/vulkan-tools
$ vulkaninfo --summary          # should list "Intel(R) UHD Graphics 620 (KBL GT2)"
```

### GameMode

[GameMode](https://github.com/FeralInteractive/gamemode) switches the CPU to performance mode,
raises the game's priority, and pauses power saving while a game is running.

```bash
$ sudo emerge --ask games-util/gamemode
$ sudo usermod -aG gamemode dakota       # log out and back in after this
$ gamemoded -t                           # self-test
```

Use it per game in Steam: **right-click the game → Properties → Launch Options**:

```
gamemoderun %command%
```

### MangoHud (FPS / temperature overlay)

MangoHud is in GURU (step 20) and only keyworded `~amd64`, along with two of its libraries:

```bash
$ printf '%s\n' "games-util/mangohud ~amd64" "media-libs/imgui ~amd64" "media-libs/implot ~amd64" \
    | sudo tee /etc/portage/package.accept_keywords/gaming
$ sudo emerge --ask games-util/mangohud
```

Launch option (combine with GameMode):

```
gamemoderun mangohud %command%
```

### Kernel and system limits for Proton

Many Windows games (through Proton) need a lot of memory mappings and file descriptors:

```bash
$ sudo nano /etc/sysctl.d/99-gaming.conf
```

```ini
# Many Proton/DXVK games crash without this (same value SteamOS uses)
vm.max_map_count = 2147483642
```

```bash
$ sudo nano /etc/security/limits.d/99-gaming.conf
```

```
# More file descriptors for Wine/Proton esync
dakota  soft  nofile  524288
dakota  hard  nofile  524288
```

**ntsync** (newer, faster Windows-style sync used by recent Proton versions). Load the module
at boot and let normal users open it:

```bash
$ sudo mkdir -p /etc/modules-load.d /etc/udev/rules.d     # neither exists on a fresh install
$ echo ntsync | sudo tee /etc/modules-load.d/ntsync.conf
$ echo 'KERNEL=="ntsync", MODE="0666"' | sudo tee /etc/udev/rules.d/60-ntsync.rules
$ sudo modprobe ntsync && ls -l /dev/ntsync
```

### Kernel command line

```bash
$ sudo nano /etc/default/grub
```

```bash
GRUB_CMDLINE_LINUX_DEFAULT="quiet zswap.enabled=0 preempt=full"
```

- `zswap.enabled=0` – zram is doing compressed swap already (step 16)
- `preempt=full` – lower latency / smoother frame pacing (gentoo-kernel-bin supports switching
  this at boot)

> **Optional, trade-off:** adding `mitigations=off` gives a noticeable speed-up on this
> 8th-gen Intel CPU, but it turns off protection against Spectre/Meltdown-style attacks
> (including from JavaScript in your browser). Only add it if you understand that risk.

```bash
$ sudo grub-mkconfig -o /boot/grub/grub.cfg
```

### CPU on AC power

TLP (install it from step 29 now – note the `-rdw` flag there) saves battery, but on AC you want full speed. In `/etc/tlp.conf`:

```ini
CPU_ENERGY_PERF_POLICY_ON_AC=performance
CPU_BOOST_ON_AC=1
PLATFORM_PROFILE_ON_AC=performance
```

Then `sudo rc-service tlp restart`. Play plugged in – the iGPU and CPU share a small power
budget, and battery mode throttles both.

### Intel GPU and in-game settings

- Don't run a compositor while gaming: i3 in this guide has none; for XFCE, see step 24.
- Run games at **1280×720** or use **FSR** (Proton: launch option `WINE_FULLSCREEN_FSR=1
  %command%` with a lower in-game resolution) – it's the biggest single FPS gain on UHD 620.
- Dual-channel RAM matters a lot for iGPUs. If the laptop has one 16 GB stick, two 8 GB sticks
  will noticeably raise FPS.
- Close Firefox and anything else heavy before playing; `ps_mem` (step 16) shows what's using RAM.

### Controllers

Steam (next step) pulls in `games-util/game-device-udev-rules`, which makes Xbox/PlayStation/
Switch/Steam controllers work without root. Your user is already in the `input` group.

---

## 28. Install Steam

There are two ways. **Option A** is the "Gentoo way" (native, uses less disk and a bit less
RAM, but builds 32-bit versions of many libraries). **Option B** (Flatpak) avoids all the
32-bit work, at the cost of a ~1–2 GB runtime download.

### Option A – native Steam from steam-overlay (recommended)

1. Enable the overlay (`eselect-repository` was installed in step 20):

   ```bash
   $ sudo eselect repository enable steam-overlay
   $ sudo emerge --sync steam-overlay
   ```

2. Accept its keywords and the Steam license:

   ```bash
   $ echo "*/*::steam-overlay ~amd64" | sudo tee /etc/portage/package.accept_keywords/steam
   $ echo "games-util/game-device-udev-rules ~amd64" | sudo tee -a /etc/portage/package.accept_keywords/steam
   $ echo "games-util/steam-launcher ValveSteamLicense" | sudo tee /etc/portage/package.license/steam
   ```

   (`game-device-udev-rules` comes from the main Gentoo tree, so the `::steam-overlay` line
   doesn't cover it.)

3. Steam is a 32-bit program, so a lot of libraries (Mesa, Vulkan, PipeWire/libpulse, X11
   libs, …) need the `abi_x86_32` USE flag. Let Portage work out the list for you, written to
   its own file so it's easy to review:

   ```bash
   $ sudo touch /etc/portage/package.use/zz-autounmask
   $ sudo emerge --ask --autounmask-write=y --autounmask-use=y games-util/steam-launcher
   $ sudo dispatch-conf            # review, then press "u" to accept the new USE flags
   $ cat /etc/portage/package.use/zz-autounmask
   ```

   > This is the one place where `--autounmask-write` is the right tool – the list of
   > `abi_x86_32` flags is long and changes over time. Look it over: it should only add
   > `abi_x86_32` flags (about 20 lines).
   >
   > If `zz-autounmask` is still empty afterwards, Portage hit another problem (usually a
   > missing keyword) and didn't write anything. Fix that first, or copy the
   > `>=category/package-version abi_x86_32` lines it printed into the file by hand.

4. Install it. The binhost has no 32-bit builds, so about 24 packages compile (32-bit Mesa,
   spirv-tools, libdrm, the X11 libraries, …). Expect **about 3.5 hours** on the 8350U –
   spirv-tools and Mesa (built twice, 64- and 32-bit) take most of it. Run it in `tmux` or
   overnight, or use Option B if you don't want to wait.

   ```bash
   $ sudo emerge --ask games-util/steam-launcher
   ```

   > Older guides use `games-util/steam-meta`. That package no longer exists in the
   > steam-overlay; `steam-launcher` is the one to install.

5. Run it:

   ```bash
   $ steam
   ```

   The first start downloads the Steam runtime (a few hundred MB). In i3, `Super + g` also
   starts it.

### Option B – Steam from Flathub

```bash
$ sudo emerge --ask sys-apps/flatpak games-util/game-device-udev-rules
$ flatpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
$ flatpak install --user flathub com.valvesoftware.Steam
$ flatpak run com.valvesoftware.Steam
```

To make `steam` (and `Super + g`) work with the Flatpak:

```bash
$ mkdir -p ~/.local/bin
$ printf '#!/bin/sh\nexec flatpak run com.valvesoftware.Steam "$@"\n' > ~/.local/bin/steam
$ chmod +x ~/.local/bin/steam
$ echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.profile
```

> GameMode and MangoHud installed on the host don't reach inside the Flatpak. Install their
> Flatpak versions instead (`flatpak search mangohud`, `flatpak search gamemode`), or use
> Option A.

### Turn on Proton for Windows games

In Steam: **Steam → Settings → Compatibility → Enable Steam Play for all other titles**, and
pick the newest **Proton** (or **Proton Experimental**). Then use the launch options from
step 27, e.g.:

```
gamemoderun mangohud %command%
```

Check how a game runs before buying it at <https://www.protondb.com/>.

### Steam memory tips

- **Steam → Settings → Interface:** turn off "Enable smooth scrolling" and "Enable GPU
  accelerated rendering in web views" – the Steam client's web views use a surprising amount
  of RAM on an iGPU.
- **Steam → Settings → Downloads:** turn off "Enable Shader Pre-caching" if disk space or
  background CPU use matters more than first-launch stutter.
- Start a game, then close the Steam window (it keeps running in the background with less memory).

---

## 29. Laptop extras

### Battery life

TLP's `rdw` USE flag (on by default) pulls in **NetworkManager** and wpa_supplicant, which this
guide replaced with iwd. Turn it off first:

```bash
$ echo "sys-power/tlp -rdw" | sudo tee /etc/portage/package.use/tlp
$ sudo emerge --ask sys-power/tlp
$ sudo rc-update add tlp default
$ sudo rc-service tlp start
```

See step 27 for the AC performance settings.

### Suspend on lid close

elogind handles this by default. To change it, edit `/etc/elogind/logind.conf`:

```ini
HandleLidSwitch=suspend
HandleLidSwitchExternalPower=suspend
```

### Bluetooth

Only install this if you use Bluetooth devices – it's another daemon in RAM.

```bash
$ sudo emerge --ask net-wireless/bluez net-wireless/blueman
$ sudo rc-update add bluetooth default
$ sudo rc-service bluetooth start
```

Add `exec --no-startup-id blueman-applet` to your i3 config (XFCE autostarts it). Bluetooth
controllers (Xbox, DualShock/DualSense) pair with `bluetoothctl` or Blueman.

### Screen rotation (2-in-1 tablet mode)

Rotate manually:

```bash
$ xrandr --output eDP-1 --rotate left     # normal | left | right | inverted
```

Map the touchscreen to the rotated screen with `xinput map-to-output <touchscreen-id> eDP-1`
(find the ID with `xinput list`). For automatic rotation you'll need
`gnome-extra/iio-sensor-proxy` (GURU) plus a small script. That's out of scope here.

---

## 30. Troubleshooting

| Problem | Fix |
|---|---|
| Live CD can't see `/dev/sda` | BIOS **SATA Operation** is still on RAID. Set it to **AHCI**. |
| Laptop boots straight past GRUB / "no bootable device" | Make sure you ran `grub-install ... --removable` and Secure Boot is **off**. |
| No Wi-Fi after reboot | Check `linux-firmware` is installed and `rc-service iwd status`. Run `iwctl device list`; if the device shows as off, `iwctl device wlan0 set-property Powered on`. Check `rfkill list` for a hardware block. |
| Wi-Fi connects but no internet / no DNS | Make sure `EnableNetworkConfiguration=true` is in `/etc/iwd/main.conf`, `net-dns/openresolv` is installed, and `NameResolvingService=resolvconf` is set. Then `sudo rc-service iwd restart` and check `cat /etc/resolv.conf`. |
| Wi-Fi drops / two things fighting over it | Make sure `wpa_supplicant`, `NetworkManager` and dhcpcd-for-Wi-Fi aren't running: `rc-update show`. |
| NetworkManager or wpa_supplicant got installed again | Something pulled it in as a dependency. Find out what with `equery depends net-misc/networkmanager` (TLP's `rdw` flag is the usual culprit, see step 29), turn that USE flag off, rebuild, then `sudo emerge --ask --depclean`. |
| `iwctl` says "Operation not permitted" | Your user must be in `wheel` (or use `sudo iwctl`). |
| zram not in `swapon --show` | Check `rc-service local status` and that `/etc/local.d/zram.start` is executable. Run it by hand to see errors. |
| Black screen / ly not showing | Switch to **Ctrl+Alt+F1**, log in, check `rc-service ly status` and `/var/log/Xorg.0.log`. Make sure `c2` is commented in `/etc/inittab`. |
| ly shows but login drops back to ly | Check `~/.local/share/xorg/Xorg.0.log`. Make sure `x11-apps/xauth` is installed and `i3 -C` passes. |
| No sound | Run `wpctl status`. Is PipeWire running? Make sure the `gentoo-pipewire-launcher` line is in the i3 config (or XFCE autostart), then log out and back in. |
| PipeWire/notifications complain about D-Bus | Run `echo $DBUS_SESSION_BUS_ADDRESS` inside i3. If it's empty, create `/usr/share/xsessions/i3-dbus.desktop` with `Exec=dbus-launch --exit-with-session i3`, and pick that session in ly. |
| Polybar doesn't appear | Run `~/.config/polybar/launch.sh` in a terminal and read `/tmp/polybar.log`. Usually the interface name (`wlan0`) or a font is wrong. |
| Brightness keys don't work | Make sure your user is in the `video` group (`groups`), then log out and back in. |
| Steam won't start / "missing 32-bit libraries" | Rerun step 28.3 – some library is missing `abi_x86_32`. Run `steam` from a terminal and read the error. |
| Steam games: black screen or "Vulkan not supported" | `vulkaninfo --summary` must show the Intel GPU. Make sure `media-libs/mesa` and `media-libs/vulkan-loader` have both `vulkan` and `abi_x86_32` (`equery uses media-libs/mesa`). |
| Proton game crashes on start | Check `sysctl vm.max_map_count` (should be 2147483642) and `ulimit -n` (should be 524288). Try a different Proton version in the game's Properties → Compatibility. |
| GameMode does nothing | `gamemoded -t` shows what's failing. Make sure you're in the `gamemode` group and polkit is installed. |
| `emerge` complains about masked/keyworded packages | Add the package with `~amd64` to `/etc/portage/package.accept_keywords/`. |
| `emerge` wants USE changes | Put the suggested line in a file under `/etc/portage/package.use/`. Don't use `--autounmask-write` blindly (Steam's 32-bit list in step 28 is the exception). |

---

## 31. Keeping it updated

Run this every week or two:

```bash
$ sudo emerge --sync                 # also syncs GURU and steam-overlay
$ sudo emerge --ask --verbose --update --deep --newuse @world
$ sudo emerge --ask --depclean
$ sudo dispatch-conf                 # review config file changes
```

If you used the Flatpak Steam:

```bash
$ flatpak update --user
$ flatpak uninstall --user --unused   # remove old runtimes
```

Read the news when Portage tells you there are unread items:

```bash
$ eselect news read
```

Kernel updates through `gentoo-kernel-bin` automatically rebuild the initramfs and update
GRUB (thanks to `installkernel[dracut,grub]`). To clean up old kernels and downloaded files:

```bash
$ sudo emerge --ask app-admin/eclean-kernel app-portage/gentoolkit
$ sudo eclean-kernel -n 2      # keeps the 2 newest kernels
$ sudo eclean-dist --deep      # deletes old source tarballs
$ sudo eclean-pkg --deep       # deletes old binary packages
```

---

### Cheat sheet

| Key | Action |
|---|---|
| `Super + Enter` | Terminal (xterm) |
| `Super + d` | rofi app launcher |
| `Super + Tab` | rofi window switcher |
| `Super + b` | Firefox |
| `Super + g` | Steam |
| `Super + n` | Wi-Fi (`iwctl`) |
| `Super + Shift + q` | Close window |
| `Super + 1…0` | Switch workspace |
| `Super + Shift + 1…0` | Move window to workspace |
| `Super + f` | Fullscreen |
| `Super + Shift + Space` | Toggle floating |
| `Super + Shift + r` | Restart i3 (reloads polybar too) |
| `Super + Shift + e` | Exit i3 (back to ly) |
| `Super + Escape` | Lock screen |
| `Print` | Screenshot region to clipboard |

References: [Gentoo AMD64 Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64) ·
[Binary package guide](https://wiki.gentoo.org/wiki/Binary_package_guide) ·
[iwd](https://wiki.gentoo.org/wiki/Iwd) · [Zram](https://wiki.gentoo.org/wiki/Zram) ·
[Steam](https://wiki.gentoo.org/wiki/Steam) · [Xfce](https://wiki.gentoo.org/wiki/Xfce) ·
[i3](https://wiki.gentoo.org/wiki/I3) · [Polybar](https://github.com/polybar/polybar/wiki) ·
[Rofi](https://github.com/davatorium/rofi) · [ly](https://github.com/fairyglade/ly) ·
[PipeWire](https://wiki.gentoo.org/wiki/PipeWire)
