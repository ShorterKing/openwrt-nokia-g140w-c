# Building the images

The port is the patch series of OpenWrt pull request
[#26932](https://github.com/openwrt/openwrt/pull/26932), on top of OpenWrt
`main`. The first three patches are Caleb James DeLisle's DSA switch
support from [#25330](https://github.com/openwrt/openwrt/pull/25330),
unchanged. The other four add the G-140W-C. With `config/diffconfig`, these
steps build the same images as the
[releases](https://github.com/ShorterKing/openwrt-nokia-g140w-c/releases).

## Requirements

A Linux system (or WSL2) with the usual OpenWrt build dependencies; see the
[OpenWrt build system guide](https://openwrt.org/docs/guide-developer/toolchain/install-buildsystem).
The first build takes about an hour on 16 threads and needs about 20 GB of
disk.

## Steps

```sh
git clone https://github.com/openwrt/openwrt.git
git clone https://github.com/ShorterKing/openwrt-nokia-g140w-c.git
cd openwrt
git checkout 22c74e201c          # the commit the patches were made against
git am ../openwrt-nokia-g140w-c/patches/*.patch
./scripts/feeds update -a
./scripts/feeds install -a
cp ../openwrt-nokia-g140w-c/config/diffconfig .config
make defconfig
make download -j8
make -j"$(nproc)"
```

For LuCI and the extras, copy `config/diffconfig-extras` instead, and add
the bring-up helper to the image before `make`:

```sh
mkdir -p files/usr/sbin && cp ../openwrt-nokia-g140w-c/tools/g140wc-probe files/usr/sbin/
```

On **WSL**, remove the Windows entries from `PATH` before running `make`.
Otherwise the last step fails with `find: The relative path ... is included
in the PATH environment variable`:

```sh
env PATH="$(echo "$PATH" | tr ':' '\n' | grep -vE '^/mnt/' | grep -E '^/' | paste -sd:)" make -j"$(nproc)"
```

## Output

In `bin/targets/econet/en751221/`:

| File | Use |
|---|---|
| `openwrt-econet-en751221-nokia_g140w-c-initramfs-kernel.bin` | RAM boot, for installing |
| `openwrt-econet-en751221-nokia_g140w-c-squashfs-sysupgrade.bin` | Installing from the RAM-booted image, and upgrading |

There is no factory image to flash from the bootloader or the stock web
interface: slot A also needs the bootloader's second stage, which only
the router has, so installing goes through `sysupgrade`. See
[install.md](install.md).

## Notes

- `config/diffconfig` is the release configuration: OpenWrt's default
  packages for the device, without LuCI, plus the RAM image.
  `config/diffconfig-extras` adds LuCI, the GPIO, MDIO, PCI and USB tools
  and `/dev/mem` for probing, and the extras: USB storage (FAT32, exFAT,
  NTFS, ext4) with Windows file sharing (`ksmbd`), WireGuard, USB
  tethering for Android and iPhone, and the USB LED trigger.
- RAM-boot images must stay under 11,394,032 bytes. The bootloader loads
  them at `0x80020000` and the kernel decompresses to `0x81000000`, so a
  bigger loader would overlap it. The image recipe checks this and drops
  an oversized image with a warning.
- The target is marked `source-only` in OpenWrt, so the official servers
  publish no kernel modules for it. Extra kernel modules have to come from
  your own build; userspace packages from the `mips_24kc` feeds work.
- The earlier series, with the port's own switch support, the speed fixes
  and a RAM-test image, is at the tag
  [`own-switch-series`](https://github.com/ShorterKing/openwrt-nokia-g140w-c/tree/own-switch-series).
  It applies to OpenWrt `7b46f9593e`.
