# boot-splash

Windows-style boot on Ubuntu 26.04 for a Lenovo LOQ (Intel iGPU eDP + NVIDIA
dGPU): the firmware (OEM) logo stays on screen from power-on, plymouth adds
its spinner on top without a blink, and the screen goes black from the end
of the splash until the greeter (greetd + dms-greeter on labwc) draws.

Each blink had its own cause, and each piece here removes one.

| Piece | Removes |
|---|---|
| Direct EFI-stub boot (`henn-direct-efi-sync`) | shim/GRUB clearing the screen |
| `i915-dkms/` patched i915 | the full modeset (blank) when i915 takes over the firmware mode |
| `etc/dracut.conf.d/90-i915-early.conf` | plymouth starting on simpledrm and switching to i915 |
| `etc/dracut.conf.d/91-nvidia-late.conf` | nvidia init in the initramfs delaying the i915 udev event |
| `etc/plymouth/plymouthd.conf.henn` | plymouth drawing on simpledrm first (`UseSimpledrm=0`) |
| `retain-splash.conf` + plymouth fork | the black frame when plymouth quits |
| `greetd.service.d/vt1.conf` + greetd `vt = 1` | the VT switch between plymouth and the greeter |
| `fbdev-clear.conf` + `henn-fbdev-clear` | the BIOS logo coming back after the splash |

The plymouth patch lives in the fork
[henn-dotfiles/plymouth](https://github.com/henn-dotfiles/plymouth)
(`henn/drm-retain-scanout`); its `PATCHED.md` has the build and install
steps.

## i915 fastset patch (DKMS)

The firmware (GOP) lights the eDP panel at 347717 kHz, the EDID mode is
346850 kHz, and i915's exact state compare forces a full modeset that blanks
the logo. The patch keeps the running pixel clock and link M/N when they
differ by less than 1% on the same link, and does not count a max_bpc-only
connector change as a modeset, so the takeover is a fastset. The other hunks
point the trace headers at the DKMS build tree.

The module is built from the Ubuntu kernel's own i915 source and is pinned
to one kernel (`BUILD_EXCLUSIVE_KERNEL`). On a kernel update, the stock i915
loads (and the blink is back) until the source is refreshed:

```sh
KVER=7.0.0-44                      # kernel package version
TAG=Ubuntu-7.0.0-44.44             # its tag in the Ubuntu kernel tree
git clone --filter=blob:none --no-checkout --depth 1 --branch $TAG \
  https://git.launchpad.net/~ubuntu-kernel/ubuntu/+source/linux/+git/resolute ksrc
cd ksrc
git sparse-checkout set --no-cone /drivers/gpu/drm/i915/ /drivers/platform/x86/intel_ips.h
git checkout $TAG
git apply ../i915-dkms/i915-henn-fastset-near-clock.patch
cd ..

V=$(echo $KVER | tr - .)           # e.g. 7.0.0.44
sudo mkdir -p /usr/src/i915-henn-$V
sudo cp -r ksrc/drivers /usr/src/i915-henn-$V/
sed -e "s/^PACKAGE_VERSION=.*/PACKAGE_VERSION=\"$V\"/" \
    -e "s/^BUILD_EXCLUSIVE_KERNEL=.*/BUILD_EXCLUSIVE_KERNEL=\"^$(echo $KVER | sed 's/\./\\\\./g')-generic\$\"/" \
    i915-dkms/dkms.conf | sudo tee /usr/src/i915-henn-$V/dkms.conf >/dev/null
sudo dkms add i915-henn/$V
sudo dkms install i915-henn/$V -k $KVER-generic
sudo update-initramfs -u -k $KVER-generic
```

Check with `modinfo -n i915` (should be under `updates/dkms`) and, after a
boot with `drm.debug=0x4`, that i915 logs a fastset instead of a modeset.

## Direct EFI-stub boot

The firmware boots the kernel directly from the ESP, so neither shim nor
GRUB touches the screen. `henn-direct-efi-sync` copies the newest kernel and
initrd to `\EFI\henn-direct\` on the ESP; the two hooks run it after every
initramfs update and kernel removal. The Ubuntu GRUB entry stays as the
fallback in the boot menu.

```sh
sudo install -m755 usr/local/sbin/henn-direct-efi-sync /usr/local/sbin/
sudo install -m755 etc/initramfs/post-update.d/zz-henn-direct-efi /etc/initramfs/post-update.d/
sudo install -m755 etc/kernel/postrm.d/zz-henn-direct-efi /etc/kernel/postrm.d/
sudo /usr/local/sbin/henn-direct-efi-sync

# NVMe names can swap between boots: derive the ESP disk and partition
ESP=$(findmnt -no SOURCE /boot/efi)
DISK=/dev/$(lsblk -no PKNAME "$ESP"); PART=$(lsblk -no PARTN "$ESP")
ROOT=$(findmnt -no UUID /)
sudo efibootmgr -c -d "$DISK" -p "$PART" -L "Ubuntu direct" \
  -l '\EFI\henn-direct\vmlinuz.efi' \
  -u "root=UUID=$ROOT ro quiet splash initrd=\EFI\henn-direct\initrd.img"
```

Add any other kernel parameters you use to `-u`. `efibootmgr -c` puts the
new entry first in BootOrder.

## Initramfs, plymouth and greeter config

```sh
sudo cp etc/dracut.conf.d/*.conf /etc/dracut.conf.d/
cat etc/plymouth/plymouthd.conf.henn | sudo tee -a /etc/plymouth/plymouthd.conf
sudo install -m755 usr/local/sbin/henn-fbdev-clear /usr/local/sbin/
sudo mkdir -p /etc/systemd/system/plymouth-quit.service.d /etc/systemd/system/greetd.service.d
sudo cp etc/systemd/system/plymouth-quit.service.d/*.conf /etc/systemd/system/plymouth-quit.service.d/
sudo cp etc/systemd/system/greetd.service.d/vt1.conf /etc/systemd/system/greetd.service.d/
sudo sed -i 's/^vt *=.*/vt = 1/' /etc/greetd/config.toml
sudo systemctl daemon-reload
sudo update-initramfs -u
```

`henn-fbdev-clear` zeroes the i915 fbdev buffer just before plymouth quits.
That buffer still holds the BIOS logo, because fbcon takeover is deferred
(`CONFIG_FRAMEBUFFER_CONSOLE_DEFERRED_TAKEOVER=y`), and the kernel shows it
whenever no compositor holds the display.
