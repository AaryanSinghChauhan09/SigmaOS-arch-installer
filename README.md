# SigmaOS-arch-installer

Arch Linux installer configuration and orchestration.

## Description

SigmaOS component for configuring and orchestrating Arch Linux installations. Provides CLI commands to set hostname, username, disk configuration, network settings, bootloader, desktop environment, and package selection.

## Features

- Disk configuration with multiple filesystems (Ext4, Btrfs, Xfs, Reiserfs, F2fs)
- Network configuration (DHCP/static IP)
- Bootloader selection (systemd-boot, GRUB)
- Desktop environment selection (Gnome, Plasma, Xfce, i3, Hyprland)
- Package selection
- Locale and timezone configuration
- JSON persistence at `$XDG_STATE_HOME/sigmaos/arch-installer.json`

## Usage

```bash
# Initialize config
sigmaos-arch-installer init-config sigmaos user

# Add disk
sigmaos-arch-installer add-disk /dev/sda / ext4

# Set network
sigmaos-arch-installer set-network eth0 dhcp

# Set bootloader
sigmaos-arch-installer set-bootloader systemd-boot

# Set desktop
sigmaos-arch-installer set-desktop hyprland

# Show config
sigmaos-arch-installer show-config

# Save config
sigmaos-arch-installer save
```

## See Also

- [SigmaOS-pacman](https://github.com/AaryanSinghChauhan09/SigmaOS-pacman)
- [SigmaOS-arch-repo-add](https://github.com/AaryanSinghChauhan09/SigmaOS-arch-repo-add)
- [SigmaOS-installer](https://github.com/AaryanSinghChauhan09/SigmaOS-installer)
