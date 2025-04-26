# Ankow's Arch Linux System Configuration

This wiki documents the configurations, optimizations, and customizations applied to my Arch Linux system, with an emphasis on performance, minimalism, and functionality. The system is managed with [`chezmoi`](https://www.chezmoi.io/) for dotfile version control and reproducibility.

> **Note:** This wiki assumes a working knowledge of Arch Linux, shell usage, and package management via `pacman` and `yay`. It is not a step-by-step beginner’s guide but explains the rationale and impact of each configuration.


## Table of Contents

1. [System Configuration](#system-configuration)
2. [User Interface and Desktop Environment](#user-interface-and-desktop-environment)
3. [Gaming and Performance Optimization](#gaming-and-performance-optimization)
4. [Networking and Communication](#networking-and-communication)
5. [Development Tools](#development-tools)
6. [System Services and Security](#system-services-and-security)
7. [Power Management](#power-management)
8. [Useful Packages](#useful-packages)
9. [Philosophy](#philosophy)
10. [Repository Structure](#repository-structure)

---

## System Configuration

See: [System Configuration](./system_configuration.md)

- AUR helper: `yay`
- Package manager: `pacman` configuration, `makepkg` debug flag disable
- Cache hooks: `paccache-hook`, `yaycache-hook`
- Additional kernel installation and boot parameters: `linux-zen`, `linux-cachyos`
- Shell and prompt configuration: `zsh`, `bash`, `.p10k.zsh`

---

## User Interface and Desktop Environment

See: [User Interface and Desktop Environment](./ui_desktop_environment.md)

- System info: `neofetch`
- Editor setup: `neovim` with NVChad
- RGB and peripheral control: `openrazer-daemon`, `polychromatic`
- Wayland/Electron/Brave Ozone compatibility flags

---

## Gaming and Performance Optimization

See: [Gaming and Performance Optimization](./gaming_performance.md)

- Graphics stack: `mesa`, `lib32-mesa`, `vulkan-radeon`, `xf86-video-amdgpu`
- HUD: `MangoHud`, custom presets, environment variable config
- GameMode setup: `gamemode`, `lib32-gamemode`, GPU policy
- CPU scheduling: `ananicy-cpp` (exclusive from GameMode)
- Binaural audio with OpenAL: `openal`
- Compatibility layers: `protontricks`, `lib32-fontconfig`
- Fixes: `lib32-libcanberra` for Steam Remote Play

---

## Networking and Communication

See: [Networking and Communication](./networking_communication.md)

- Communication: `discord`, update-skip override in `settings.json`
- VPN: `zerotier-one`, systemd service configuration

---

## Development Tools

See: [Development Tools](./development_tools.md)

- Java runtime: `jdk21-temurin`
- Diff utility: `kompare`

---

## System Services and Security

See: [System Services and Security](./system_services_security.md)

- Firewall daemon: `firewalld` with persistent enablement
- Bluetooth service enablement via systemd

---

## Power Management

See: [Power Management](./power_management.md)

- Audio chipset: disables autosuspend on `snd_hda_intel`
- USB autosuspend rule for selected device (e.g., Razer)
- Global autosuspend kernel parameter: `usbcore.autosuspend=-1`

---

## Useful Packages

See: [Useful Packages](./useful_packages.md)

- Screenshot utility: `flameshot`
- Archiving: `7zip`, `unrar`
- Miscellaneous CLI tools and helpers

---

## Philosophy

This system configuration adheres to the following principles:

- Minimalist system footprint with no redundant daemons or services
- Performance-conscious settings tailored for gaming and multimedia workloads
- Full reproducibility of configuration via `chezmoi`
- Explicit documentation of changes for ease of future maintenance

---

## Repository Structure

| Path                                             | Description                                           |
|--------------------------------------------------|-------------------------------------------------------|
| `~/.bashrc`                                      | Bash shell configuration                              |
| `~/.zshrc`                                       | Zsh shell configuration                               |
| `~/.p10k.zsh`                                    | Powerlevel10k prompt theme configuration              |
| `~/.alsoftrc`                                    | OpenAL Soft configuration for binaural audio          |
| `~/.config/neofetch/config.conf`                 | Customized Neofetch configuration                     |
| `~/.config/nvim/`                                | Neovim configuration, managed with NVChad             |
| `~/.config/brave-flags.conf`                     | Brave browser flags for Wayland support               |
| `~/.config/electron-flags.conf`                  | Electron application flags for Wayland support        |
| `~/.config/MangoHud/MangoHud.conf`               | MangoHud main configuration file                      |
| `~/.config/MangoHud/presets.conf`                | MangoHud presets for performance overlays             |
| `~/.config/discord/settings.json`                | Discord settings with update override                 |
| `/etc/pacman.conf`                               | Pacman package manager configuration                  |
| `/etc/makepkg.conf`                              | Makepkg configuration with debug options disabled     |
| `/etc/environment`                               | Environment variables, including MangoHud activation  |
| `/etc/gamemode.ini`                              | GameMode configuration for performance tuning         |
| `/etc/modprobe.d/audio_disable_powersave.conf`   | Audio power-saving settings for snd_hda_intel         |
| `/etc/udev/rules.d/50-usb_power_save.rules`      | Udev rules to disable USB autosuspend for specific devices |
| `/boot/loader/entries/*.conf`                    | systemd-boot kernel entries with kernel parameters    |

---

For complete configuration files, visit the [main dotfiles repository](https://github.com/Ankow99/dotfiles).
