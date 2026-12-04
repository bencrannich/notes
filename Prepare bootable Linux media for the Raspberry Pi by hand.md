# How to prepare bootable Linux media for the Raspberry Pi by hand

## Overview

1. Partition media
2. Create boot (vfat) and root (ext4) filesystems
3. Mount root and boot filesystems
4. Run `debootstrap` to install the base system
5. Update APT sources
6. Install additional (including Raspberry Pi-specific) packages
7. Update `/etc/fstab`, check `/boot/firmware/config.txt` and `/boot/firmware/cmdline.txt`
8. Create a user account
9. Unmount and remove media

## Prerequisites

You will need a Linux host with a card reader, and `qemu-user-static` installed if your architecture
isn't the same as the target's (`armhf` or `arm64` depending on generation). If you don't have a card
reader, you can use the `nbd` device with `qemu-nbd` utility (in the `qemu-utils` Debian package) to
prepare an image file instead. If you don't have a Linux host, you can perform the process in a
container, but using `qemu-nbd` requires a `privileged` container because the `nbd` kernel module
isn't typically loaded by default in the VMs of Docker Desktop and comparable alternatives.

The easiest host to use is the Raspberry Pi you intend to boot (or another of the same model/generation),
with a USB card reader attached.

# Partitioning the media

You can identify the media with the help of `/proc/partitions` and, if necessary, `dmesg` or `journalctl`.

Once you have the base device (e.g. `/dev/sdX`), you can partition it with `fdisk`, `gparted`, or whatever
else you like to use for partitioning.

The first partition should be `vfat` and large enough to hold the Linux kernel and initial RAMdisk
image (initrd). Note that this partition is mounted at `/boot/firmware` and so unlike `/boot` itself,
only contains a copy of the latest kernel and initrd, but allocating a gigabyte is recommended if
you can afford to.

The next partition should be the root filesystem. For most workloads, a single root filesystem (filling
the media) and no swap space will be sufficient, but this is up to you.

If you mark the `/boot/firmware` partition as being an EFI System Partition rather than a standard FAT
partition, the Raspberry Pi will still happily boot from it, particularly if it's the only FAT partition
on the media. This may be useful if you're preparing arm64 media you intend to boot on multiple systems
(not just the Raspberry Pi).

# Create the filesystems

Use `mkfs.vfat` and `mkfs.ext4` to create the partitions:—

```
$ sudo mkfs.vfat -n BOOT /dev/sdX1
$ sudo mkfs.ext4 -L ROOT /dev/sdX2
```

## Mount the filesystems

```
$ sudo mount /dev/sdX2 /mnt
$ sudo mkdir -p /mnt/boot/firmware
$ sudo mount -t vfat /dev/sdX1 /mnt/boot/firmware
```

## Run `debootstrap` to install the base system

If you're running Debian, and on the on the same architecture as the target system, you can just run:—

```
$ sudo debootstrap --include=gnupg,ca-certificates,apt-transport-https stable /mnt http://ftp.uk.debian.org/debian
```

If you're on a Linux host, but not running Debian, you can perform the partitioning and filesystem creation on the
host, and then once you've mounted it, run `debootstrap` within a Debian container via:—

```
$ docker run -v /mnt:/mnt debian:stable -it
Unable to find image 'debian:stable' locally
stable: Pulling from library/debian
...
root@4c56cb67a71f:/# apt update -y && apt install -y debootstrap
...
root@4c56cb67a71f:/# debootstrap --include=gnupg,ca-certificates,apt-transport-https stable /mnt http://ftp.uk.debian.org/debian
...
```

If you invoke `debootstrap` this way, it's up to you whether you run `chroot` inside the container or on
the host in the subsequent steps.

You'll need the `--arch=arm64` option (or `--arch=armhv` if targeting an old Pi) if not. You may
need to use `--foreign` and then `sudo chroot /mnt /debootstrap/debootstrap --second-stage` to
complete the process successfully in this case.

`debootstrap` has various options which you might want to employ: by default all packages marked
`required` or `important` are installed. If you want to restrict that to only `required` packages,
you can do so via `--variant=minbase`. See `debootstrap(8)` for details.

## Update APT sources

The below is for Trixie, the current stable release at the time of writing; be sure to adjust the
`Suites` entries appropriately.

```
$ sudo chroot /mnt
# echo '# See /etc/apt/sources.list.d/*' > /etc/apt/sources.list
# cat >/etc/apt/sources.list.d/debian.sources <<EOF
Types: deb
URIs: http://ftp.uk.debian.org/debian
Suites: trixie trixie-updates
Components: main contrib non-free non-free-firmware
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg

Types: deb
URIs: http://security.debian.org/debian-security
Suites: trixie-security
Components: main contrib non-free non-free-firmware
Signed-By: /usr/share/keyrings/debian-archive-keyring.gpg
EOF
# cat >/etc/apt/sources.list.d/raspberrypi.sources <<EOF
Types: deb
URIs: http://archive.raspberrypi.org/debian/
Suites: trixie
Components: main
Signed-By: /usr/share/keyrings/raspberrypi-archive-keyring.gpg
EOF
# cat >/etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/debian
Suites: trixie
Components: stable
Signed-By: /usr/share/keyrings/docker-archive-keyring.gpg
EOF
# gpg --dearmor >/usr/share/keyrings/raspberrypi-archive-keyring.gpg <<EOF
-----BEGIN PGP PUBLIC KEY BLOCK-----
Comment: raspberry-pi-archive-keyring.gpg

mQENBE/d7o8BCACrwqQacGJfn3tnMzGui6mv2lLxYbsOuy/+U4rqMmGEuo3h9m92
30E2EtypsoWczkBretzLUCFv+VUOxaA6sV9+puTqYGhhQZFuKUWcG7orf7QbZRuu
TxsEUepW5lg7MExmAu1JJzqM0kMQX8fVyWVDkjchZ/is4q3BPOUCJbUJOsE+kK/6
8kW6nWdhwSAjfDh06bA5wvoXNjYoDdnSZyVdcYCPEJXEg5jfF/+nmiFKMZBraHwn
eQsepr7rBXxNcEvDlSOPal11fg90KXpy7Umre1UcAZYJdQeWcHu7X5uoJx/MG5J8
ic6CwYmDaShIFa92f8qmFcna05+lppk76fsnABEBAAG0IFJhc3BiZXJyeSBQaSBB
cmNoaXZlIFNpZ25pbmcgS2V5iQE4BBMBAgAiBQJP3e6PAhsDBgsJCAcDAgYVCAIJ
CgsEFgIDAQIeAQIXgAAKCRCCsSmSf6MwPk6vB/9pePB3IukU9WC9Bammh3mpQTvL
OifbkzHkmAYxzjfK6D2I8pT0xMxy949+ThzJ7uL60p6T/32ED9DR3LHIMXZvKtuc
mQnSiNDX03E2p7lIP/htoxW2hDP2n8cdlNdt0M9IjaWBppsbO7IrDppG2B1aRLni
uD7v8bHRL2mKTtIDLX42Enl8aLAkJYgNWpZyPkDyOqamjijarIWjGEPCkaURF7g4
d44HvYhpbLMOrz1m6N5Bzoa5+nq3lmifeiWKxioFXU+Hy5bhtAM6ljVb59hbD2ra
X4+3LXC9oox2flmQnyqwoyfZqVgSQa0B41qEQo8t1bz6Q1Ti7fbMLThmbRHiuQEN
BE/d7o8BCADNlVtBZU63fm79SjHh5AEKFs0C3kwa0mOhp9oas/haDggmhiXdzeD3
49JWz9ZTx+vlTq0s+I+nIR1a+q+GL+hxYt4HhxoA6vlDMegVfvZKzqTX9Nr2VqQa
S4Kz3W5ULv81tw3WowK6i0L7pqDmvDqgm73mMbbxfHD0SyTt8+fk7qX6Ag2pZ4a9
ZdJGxvASkh0McGpbYJhk1WYD+eh4fqH3IaeJi6xtNoRdc5YXuzILnp+KaJyPE5CR
qUY5JibOD3qR7zDjP0ueP93jLqmoKltCdN5+yYEExtSwz5lXniiYOJp8LWFCgv5h
m8aYXkcJS1xVV9Ltno23YvX5edw9QY4hABEBAAGJAR8EGAECAAkFAk/d7o8CGwwA
CgkQgrEpkn+jMD5Figf/dIC1qtDMTbu5IsI5uZPX63xydaExQNYf98cq5H2fWF6O
yVR7ERzA2w33hI0yZQrqO6pU9SRnHRxCFvGv6y+mXXXMRcmjZG7GiD6tQWeN/3wb
EbAn5cg6CJ/Lk/BI4iRRfBX07LbYULCohlGkwBOkRo10T+Ld4vCCnBftCh5x2OtZ
TOWRULxP36y2PLGVNF+q9pho98qx+RIxvpofQM/842ZycjPJvzgVQsW4LT91KYAE
4TVf6JjwUM6HZDoiNcX6d7zOhNfQihXTsniZZ6rky287htsWVDNkqOi5T3oTxWUo
m++/7s3K3L0zWopdhMVcgg6Nt9gcjzqN1c0gy55L/g==
=mNSj
-----END PGP PUBLIC KEY BLOCK-----
EOF
# gpg --dearmor >/usr/share/keyrings/docker-archive-keyring.gpg <<EOF
-----BEGIN PGP PUBLIC KEY BLOCK-----
Comment: docker-archive-keyring.gpg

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
YT90qFF93M3v01BbxP+EIY2/9tiIPbrd
=0YYh
-----END PGP PUBLIC KEY BLOCK-----
EOF
# apt update -qq -y
# exit
```

## Install additional (including Raspberry Pi-specific) packages

You will probably want `ifupdown` unless you prefer `NetworkManager`; you will also
want the Raspberry Pi kernel and firmware packages, the `raspi-config` utility,
and the EEPROM updater.

```
$ sudo chroot /mnt
# apt install -y ifupdown raspi-config raspi-firmware raspi-utils raspinfo rpi-eeprom rpi-update linux-image-rpi-2272 linux-image-rpi-v8 sudo zsh
...
# exit
```

For `arm64`: `linux-image-rpi-v8` targets the Raspberry Pi 3, 3+, CM3, CM3+, Pi 4, 400, CM4, and Pi Zero 2; `linux-image-rpi-2272` targets the Pi 5, 500, and CM5.

For `armhf` (using a 32-bit userland), the images are `linux-image-rpi-v6` (Pi 1, CM1, and Pi Zero), and `linux-image-rpi-v7` (Pi 2, as well as the Pi 3, 3+, CM3, and CM3+ in 32-bit mode).

Previously, 32-bit kernels (prior to Linux 6.18) were available for the Pi 4/400/CM4, but this is no longer the case.

If you know you're always going to use the image with one particular model, feel free to install only the relevant kernel image. Having multiple kernel variants installed slows down updates if you have any kernel modules that need to be built from source (such as ZFS).

## Update `/etc/fstab`, check `/boot/firmware/config.txt` and `/boot/firmware/cmdline.txt`

Use `blkid` to get the `PARTUUID`s and take a note of the values:—

```
$ sudo blkid /dev/sdX*
/dev/sdX: PTUUID="65166408-3340-f84d-9257-283ca15f9cbf" PTTYPE="gpt"
/dev/sdX1: LABEL_FATBOOT="BOOT" LABEL="BOOT" UUID="0969-EEC2" BLOCK_SIZE="512" TYPE="vfat" PARTUUID="BBBBBBBBBB"
/dev/sdX2: LABEL="ROOT" UUID="2aeb82bf-1b83-4272-b112-55ad5ad88704" BLOCK_SIZE="4096" TYPE="ext4" PARTUUID="XXXXXXXXXX"
$ sudo tee /mnt/boot/firmware/cmdline.txt <<EOF
console=serial0,115200 console=tty1 root=PARTUUID=XXXXXXXXXX rootfstype=ext4 fsck.repair=yes rootwait
EOF
$ sudo tee /mnt/etc/fstab <<EOF
PARTUUID=XXXXXXXXXX         /              ext4    errors=remount-ro   0   1
PARTUUID=BBBBBBBBBB         /boot/firmware vfat    errors=remount-ro   0   2
EOF
```

Note that `XXXXXXXXXX` and `BBBBBBBBBB` should be replaced with the actual `PARTUUID` as reported by `blkid`

If `/mnt/boot/firmware/config.txt` doesn't exist, create it with:—

```
$ sudo tee /mnt/boot/firmware/config.txt <<EOF
# For more options and information see
# http://rptl.io/configtxt
# Some settings may impact device functionality. See link above for details

# Uncomment some or all of these to enable the optional hardware interfaces
#dtparam=i2c_arm=on
#dtparam=i2s=on
#dtparam=spi=on

# Enable audio (loads snd_bcm2835)
dtparam=audio=on

# Additional overlays and parameters are documented
# /boot/firmware/overlays/README

# Automatically load overlays for detected cameras
camera_auto_detect=1

# Automatically load overlays for detected DSI displays
display_auto_detect=1

# Automatically load initramfs files, if found
auto_initramfs=1

# Enable DRM VC4 V3D driver
###dtoverlay=vc4-kms-v3d
max_framebuffers=2

# Don't have the firmware create an initial video= setting in cmdline.txt.
# Use the kernel's default instead.
disable_fw_kms_setup=1

# Disable compensation for displays with overscan
disable_overscan=1

# Run as fast as firmware / board allows
arm_boost=1

# PAL composite output
sdtv=2

[cm4]
# Enable host mode on the 2711 built-in XHCI USB controller.
# This line should be removed if the legacy DWC2 controller is required
# (e.g. for USB device mode) or if USB support is not required.
otg_mode=1

[cm5]
dtoverlay=dwc2,dr_mode=host

[all]

sdtv_mode=2
enable_tvout=1
EOF
```

(The above is taken from a standard Raspberry Pi OS image; adjust configuration options to suit).

## Create a user account

```
$ sudo chroot /mnt useradd -c 'My Name' -m -s /bin/zsh -U -G sudo me
$ sudo chroot /mnt password me
Enter new password:
Retype new password:
passwd: Password changed successfully.
```

## Update networking config

```
$ sudo tee /mnt/etc/network/interfaces.d/end0 <<EOF
allow-hotplug end0
iface end0 inet dhcp
EOF
```

## Unmount and remove media

```
$ sudo umount /mnt/boot/firmware
$ sudo umount /mnt
```

If the second command results in `target is busy`, check via `mount | grep /mnt` that other filesystems
haven't been mounted (such as `sysfs` or `procfs`) and unmount them if so, then try again. Otherwise, use
`fuser -m /mnt` to find the processes responsible.

