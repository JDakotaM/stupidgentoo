# stupidgentoo

A step-by-step guide to installing Gentoo Linux from the **minimal install CD** on a
**Dell Latitude 3390 (2-in-1)**, then setting up a lightweight desktop:

**ly** (display manager) → **i3** (window manager) → **polybar** (bar) → **rofi** (launcher) → **firefox** (browser)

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
- **Profile:** `default/linux/amd64/23.0/desktop`
- **Kernel:** `sys-kernel/gentoo-kernel-bin` (prebuilt distribution kernel, no manual config needed)
- **Bootloader:** GRUB (UEFI)
- **Binary packages:** the official Gentoo binhost is enabled to cut compile time a lot
- **Networking:** NetworkManager
- **Audio:** PipeWire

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
15. [Users and sudo](#15-users-and-sudo)
16. [Bootloader (GRUB)](#16-bootloader-grub)
17. [Reboot into Gentoo](#17-reboot-into-gentoo)
18. [Desktop: Xorg, fonts, audio](#18-desktop-xorg-fonts-audio)
19. [Install i3](#19-install-i3)
20. [Install polybar](#20-install-polybar)
21. [Install rofi](#21-install-rofi)
22. [Install firefox](#22-install-firefox)
23. [Install ly](#23-install-ly)
24. [Laptop extras](#24-laptop-extras)
25. [Troubleshooting](#25-troubleshooting)
26. [Keeping it updated](#26-keeping-it-updated)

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
| `/dev/sda2` | 8 GiB | Linux swap | swap | – |
| `/dev/sda3` | rest of disk | Linux filesystem | ext4 | `/` |

> 8 GiB of swap is plenty with 16 GB of RAM. Make it 17 GiB instead if you plan to set up
> hibernation later.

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
3. **Swap partition:** press **↓** to highlight "Free space", choose `[ New ]`, type `8G`,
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
flags set.

```bash
# cd /mnt/gentoo

# BASE=https://distfiles.gentoo.org/releases/amd64/autobuilds
# STAGE=$(wget -qO- $BASE/latest-stage3-amd64-desktop-openrc.txt | grep 'tar.xz' | awk '{print $1}')
# echo $STAGE
# wget $BASE/$STAGE $BASE/$STAGE.asc
```

*(Optional)* verify it (the Gentoo release keys are already on the live CD):

```bash
# gpg --verify stage3-*.tar.xz.asc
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
# Desktop profile already turns on X, alsa, dbus, elogind, etc.
USE="X elogind dbus pipewire pulseaudio networkmanager -wayland -gnome -kde -systemd"

# --- Licenses ---
# Free software plus redistributable firmware (needed for linux-firmware).
ACCEPT_LICENSE="-* @FREE @BINARY-REDISTRIBUTABLE"

# --- Bootloader ---
GRUB_PLATFORMS="efi-64"

# --- Locale ---
L10N="en en-US"
LC_MESSAGES=C.UTF-8
```

> Leaving out `-wayland` is fine if you might try Sway or Hyprland later. It's here to keep
> builds smaller because this is an X11/i3 setup.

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
ships a binhost config. Edit it:

```bash
# nano /etc/portage/binrepos.conf/gentoobinhost.conf
```

```ini
[gentoobinhost]
priority = 9999
sync-uri = https://distfiles.gentoo.org/releases/amd64/binpackages/23.0/x86-64-v3/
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

Make sure `default/linux/amd64/23.0/desktop` (**not** the `systemd` or `gnome`/`plasma`
variants) has the `*`. If it doesn't, set it by number:

```bash
# eselect profile set <NUMBER>
```

### Set CPU-specific flags

```bash
# emerge --ask --oneshot app-portage/cpuid2cpuflags
# echo "*/* $(cpuid2cpuflags)" > /etc/portage/package.use/00cpu-flags
```

### Update @world

```bash
# emerge --ask --verbose --update --deep --newuse @world
```

With the binhost this usually takes minutes, not hours. Afterwards:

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
C.UTF8 UTF-8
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

### installkernel (generates the initramfs and updates GRUB on every kernel install)

```bash
# echo "sys-kernel/installkernel dracut grub" > /etc/portage/package.use/installkernel
# emerge --ask sys-kernel/installkernel
```

### The kernel

`gentoo-kernel-bin` is a prebuilt, fully modular kernel with sensible defaults. It supports
all the 3390's hardware (i915, iwlwifi/ath10k, touchscreen, touchpad, sensors) without manual
configuration.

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
# <fs>                                     <mountpoint>  <type>  <opts>              <dump> <pass>
UUID=<UUID_OF_SDA1>                        /efi          vfat    umask=0077          0      2
UUID=<UUID_OF_SDA2>                        none          swap    sw                  0      0
UUID=<UUID_OF_SDA3>                        /             ext4    defaults,noatime    0      1
```

> Shortcut to append the UUIDs without retyping them, then fix up the lines in nano:
> `blkid -s UUID -o value /dev/sda1 >> /etc/fstab` (repeat for sda2/sda3).

---

## 14. System tools and services

```bash
# emerge --ask \
    app-admin/sysklogd \
    sys-process/cronie \
    net-misc/chrony \
    net-misc/networkmanager \
    sys-fs/dosfstools \
    sys-fs/e2fsprogs \
    app-shells/bash-completion \
    app-admin/sudo \
    sys-apps/mlocate \
    app-editors/vim \
    dev-vcs/git
```

Turn on the services:

```bash
# rc-update add sysklogd default
# rc-update add cronie default
# rc-update add chronyd default
# rc-update add NetworkManager default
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

## 15. Users and sudo

```bash
# useradd -m -G users,wheel,audio,video,input,usb,plugdev -s /bin/bash dakota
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

## 16. Bootloader (GRUB)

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

You should see it find `vmlinuz-...-gentoo-dist` and the initramfs. (Microcode is bundled into
the dracut initramfs automatically.)

---

## 17. Reboot into Gentoo

```bash
# exit                           # leave the chroot
# cd
# umount -l /mnt/gentoo/dev{/shm,/pts,}
# umount -R /mnt/gentoo
# reboot
```

Remove the USB stick when the screen goes black. If GRUB doesn't show up, press **F12** and
pick **gentoo** (or the SSD's UEFI entry).

Log in as **dakota** at the text console and connect to Wi-Fi:

```bash
$ nmtui                 # "Activate a connection" → pick your network
$ ping -c 3 gentoo.org
```

🎉 You now have a working base Gentoo system. Everything below is the desktop.

---

## 18. Desktop: Xorg, fonts, audio

Do this from your user account with `sudo`.

### Xorg

```bash
$ sudo emerge --ask \
    x11-base/xorg-server \
    x11-apps/xinit \
    x11-apps/xauth \
    x11-apps/xrandr \
    x11-apps/setxkbmap \
    x11-apps/xinput
```

With `VIDEO_CARDS="intel"`, Xorg uses the built-in **modesetting** driver with glamor, which is
the right choice for UHD 620. Don't install `xf86-video-intel`.

### Fonts

```bash
$ sudo emerge --ask \
    media-fonts/noto \
    media-fonts/noto-emoji \
    media-fonts/dejavu \
    media-fonts/liberation-fonts \
    media-fonts/fontawesome
```

### Audio (PipeWire)

```bash
$ sudo mkdir -p /etc/portage/package.use
$ echo "media-video/pipewire sound-server" | sudo tee /etc/portage/package.use/pipewire
$ sudo emerge --ask media-video/pipewire media-video/wireplumber media-sound/pavucontrol
```

On OpenRC, PipeWire runs per user and gets started from the i3 config with
`gentoo-pipewire-launcher` (covered in the i3 section).

### Small useful tools

```bash
$ sudo emerge --ask \
    x11-terms/alacritty \
    media-gfx/feh \
    x11-misc/picom \
    x11-misc/dunst \
    app-misc/brightnessctl \
    x11-misc/xss-lock \
    x11-misc/i3lock \
    media-gfx/maim \
    x11-misc/xclip \
    x11-themes/papirus-icon-theme
```

- **alacritty** – terminal (i3 needs one)
- **feh** – wallpaper
- **picom** – compositor (no screen tearing, transparency)
- **dunst** – notifications
- **brightnessctl** – screen brightness keys
- **i3lock / xss-lock** – lock the screen on suspend
- **maim / xclip** – screenshots
- **papirus-icon-theme** – icons for rofi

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

## 19. Install i3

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

Then add this to the **end** of `~/.config/i3/config`:

```bash
# ---------- stupidgentoo additions ----------

# Font for window titles
font pango:Noto Sans 10

# Terminal
bindsym $mod+Return exec alacritty

# Launchers
bindsym $mod+Tab exec --no-startup-id rofi -show window
bindsym $mod+b exec firefox

# Gaps / borders
gaps inner 6
gaps outer 2
default_border pixel 2
default_floating_border pixel 2

# Autostart
exec --no-startup-id gentoo-pipewire-launcher restart
exec --no-startup-id dunst
exec --no-startup-id picom -b
exec --no-startup-id nm-applet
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
```

The default config already has `XF86Audio*` lines that use `pactl`. **Delete those** so they
don't conflict with the `wpctl` ones above:

```bash
$ sed -i '/XF86Audio.*pactl/d' ~/.config/i3/config
```

`nm-applet` is optional. Install it with `sudo emerge --ask gnome-extra/nm-applet`, or remove
that line. Put any image at `~/Pictures/wallpaper.jpg` for feh.

Check the config for errors:

```bash
$ i3 -C -c ~/.config/i3/config
```

---

## 20. Install polybar

```bash
$ echo "x11-misc/polybar i3 ipc network pulseaudio alsa" | sudo tee /etc/portage/package.use/polybar
$ sudo emerge --ask x11-misc/polybar
```

Find your Wi-Fi interface and battery/AC names (needed for the config):

```bash
$ ip link                       # e.g. wlp1s0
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

# Start the bar
polybar main 2>&1 | tee -a /tmp/polybar.log &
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
interval = 1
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
; change to your interface from `ip link`
interface = wlp1s0
interval = 3
label-connected = WIFI %essid% %signal%%
label-disconnected = WIFI off
label-disconnected-foreground = ${colors.dim}

[module/cpu]
type = internal/cpu
interval = 2
label = CPU %percentage:2%%

[module/memory]
type = internal/memory
interval = 3
label = RAM %percentage_used:2%%

[module/battery]
type = internal/battery
battery = BAT0
adapter = AC
full-at = 99
poll-interval = 5
label-charging    = CHG %percentage%%
label-discharging = BAT %percentage%%
label-full        = FULL

[settings]
screenchange-reload = true
```

> Text labels are used so the bar works even if Font Awesome's font name is different on your
> system. Check the installed font names with `fc-list | grep -i awesome` if you want to add
> icons.

Polybar starts automatically from the `exec_always` line in the i3 config. Restart i3 in place
with **$mod+Shift+r** to reload it.

---

## 21. Install rofi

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

## 22. Install firefox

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

The command is `firefox` either way, and `Super + b` opens it.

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

---

## 23. Install ly

ly is a small TUI display manager. It's in the **GURU** overlay (the official Gentoo user
repository), not the main tree.

### Enable GURU

```bash
$ sudo emerge --ask app-eselect/eselect-repository
$ sudo eselect repository enable guru
$ sudo emerge --sync guru
```

### Install ly

GURU packages are usually only keyworded `~amd64` (testing), so unmask it:

```bash
$ sudo mkdir -p /etc/portage/package.accept_keywords
$ echo "x11-misc/ly ~amd64" | sudo tee /etc/portage/package.accept_keywords/ly
$ sudo emerge --ask x11-misc/ly
```

> If emerge says ly needs more `~amd64` packages (for example `dev-lang/zig`, which it's built
> with), add them to that same file the same way. Run `emerge --search ly` or check
> <https://gpo.zugaina.org/x11-misc/ly> if the package name or category has changed.

### Give ly its TTY

ly runs on **tty2** by default (`tty = 2` in `/etc/ly/config.ini`). On OpenRC, a normal login
prompt (agetty) already uses tty2, so turn that one off:

```bash
$ sudo nano /etc/inittab
```

Comment out the `c2` line:

```
c1:12345:respawn:/sbin/agetty 38400 tty1 linux
#c2:2345:respawn:/sbin/agetty 38400 tty2 linux
c3:2345:respawn:/sbin/agetty 38400 tty3 linux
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
animation = matrix        ; or doom, none
clock = %c
hide_borders = false
save = true               ; remember last user and session
```

ly reads the sessions in `/usr/share/xsessions/`. Installing i3 put `i3.desktop` there, so
**i3** will show up in the session list.

### Reboot and log in

```bash
$ sudo reboot
```

Use the arrow keys in ly to pick **i3** as the session, type your password, and you'll land
in i3 with polybar along the top.

---

## 24. Laptop extras

### Battery life

```bash
$ sudo emerge --ask sys-power/tlp
$ sudo rc-update add tlp default
$ sudo rc-service tlp start
```

### Suspend on lid close

elogind handles this by default. To change it, edit `/etc/elogind/logind.conf`:

```ini
HandleLidSwitch=suspend
HandleLidSwitchExternalPower=suspend
```

### Bluetooth

```bash
$ sudo emerge --ask net-wireless/bluez net-wireless/blueman
$ sudo rc-update add bluetooth default
$ sudo rc-service bluetooth start
```

Add `exec --no-startup-id blueman-applet` to your i3 config.

### Screen rotation (2-in-1 tablet mode)

Rotate manually:

```bash
$ xrandr --output eDP-1 --rotate left     # normal | left | right | inverted
```

Map the touchscreen to the rotated screen with `xinput map-to-output <touchscreen-id> eDP-1`
(find the ID with `xinput list`). For automatic rotation you'll need
`sys-apps/iio-sensor-proxy` plus a small script. That's out of scope here.

---

## 25. Troubleshooting

| Problem | Fix |
|---|---|
| Live CD can't see `/dev/sda` | BIOS **SATA Operation** is still on RAID. Set it to **AHCI**. |
| Laptop boots straight past GRUB / "no bootable device" | Make sure you ran `grub-install ... --removable` and Secure Boot is **off**. |
| No Wi-Fi after reboot | Check `linux-firmware` is installed and `rc-service NetworkManager status`. Use `nmtui`. |
| Black screen / ly not showing | Switch to **Ctrl+Alt+F1**, log in, check `rc-service ly status` and `/var/log/Xorg.0.log`. Make sure `c2` is commented in `/etc/inittab`. |
| ly shows but login drops back to ly | Check `~/.local/share/xorg/Xorg.0.log`. Make sure `x11-apps/xauth` is installed and `i3 -C` passes. |
| No sound | Run `wpctl status`. Is PipeWire running? Make sure the `gentoo-pipewire-launcher` line is in the i3 config, then log out and back in. |
| PipeWire/notifications complain about D-Bus | Run `echo $DBUS_SESSION_BUS_ADDRESS` inside i3. If it's empty, create `/usr/share/xsessions/i3-dbus.desktop` with `Exec=dbus-launch --exit-with-session i3`, and pick that session in ly. |
| Polybar doesn't appear | Run `~/.config/polybar/launch.sh` in a terminal and read the errors. Usually the interface name or a font is wrong. |
| Brightness keys don't work | Make sure your user is in the `video` group (`groups`), then log out and back in. |
| `emerge` complains about masked/keyworded packages | Add the package with `~amd64` to `/etc/portage/package.accept_keywords/`. |
| `emerge` wants USE changes | Put the suggested line in a file under `/etc/portage/package.use/`. Don't use `--autounmask-write` blindly. |

---

## 26. Keeping it updated

Run this every week or two:

```bash
$ sudo emerge --sync
$ sudo emerge --ask --verbose --update --deep --newuse @world
$ sudo emerge --ask --depclean
$ sudo dispatch-conf          # review config file changes
```

Read the news when Portage tells you there are unread items:

```bash
$ eselect news read
```

Kernel updates through `gentoo-kernel-bin` automatically rebuild the initramfs and update
GRUB (thanks to `installkernel[dracut,grub]`). To clean up old kernels:

```bash
$ sudo emerge --ask --depclean
$ sudo eclean-kernel -n 2      # needs app-admin/eclean-kernel; keeps the 2 newest
```

---

### Cheat sheet

| Key | Action |
|---|---|
| `Super + Enter` | Terminal (alacritty) |
| `Super + d` | rofi app launcher |
| `Super + Tab` | rofi window switcher |
| `Super + b` | Firefox |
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
[i3](https://wiki.gentoo.org/wiki/I3) · [Polybar](https://github.com/polybar/polybar/wiki) ·
[Rofi](https://github.com/davatorium/rofi) · [ly](https://github.com/fairyglade/ly) ·
[PipeWire](https://wiki.gentoo.org/wiki/PipeWire)
