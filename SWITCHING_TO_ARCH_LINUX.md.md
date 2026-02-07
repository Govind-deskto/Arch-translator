# Linux → Arch Linux
## Command, Concept & Language Translator Manual

A universal translator-style reference for users switching from any Linux distribution to Arch Linux.

This is not a tutorial.
This is not a step-by-step install guide.

It is a language and concept mapping manual for people who know Linux, but are new to Arch.

---

## Who This Is For

- Ubuntu / Debian users
- Fedora / RHEL / Rocky users
- Linux Mint / Pop!_OS users
- Any Linux user moving to Arch Linux (minimal install)

---

## Core Rule of Arch Linux

If something is missing in Arch, it is not broken — it is not installed.

---

## Package Manager Translation

| Other Distros | Arch Linux | Meaning |
|--------------|------------|--------|
| apt install pkg | pacman -S pkg | Install package |
| dnf install pkg | pacman -S pkg | Install package |
| yum install pkg | pacman -S pkg | Install package |
| apt remove pkg | pacman -R pkg | Remove package |
| apt purge pkg | pacman -Rns pkg | Remove + config |
| apt update | pacman -Sy | Refresh repos |
| apt upgrade | pacman -Su | Upgrade packages |
| apt update && upgrade | pacman -Syu | Full system update |
| apt search pkg | pacman -Ss pkg | Search package |
| apt show pkg | pacman -Si pkg | Package info |
| dpkg -l | pacman -Q | Installed packages |

---

## Package & File Ownership

| Other Distros | Arch Linux |
|--------------|------------|
| dpkg -S file | pacman -Qo file |
| rpm -qf file | pacman -Qo file |
| which app | which app |
| whereis app | whereis app |

---

## Service Management (systemd)

| Action | Arch Command |
|------|--------------|
| Start service | systemctl start service |
| Stop service | systemctl stop service |
| Enable at boot | systemctl enable service |
| Disable at boot | systemctl disable service |
| Restart service | systemctl restart service |
| Check status | systemctl status service |

---

## Networking Translation

| Other Distros | Arch Reality |
|--------------|-------------|
| Network auto-configured | Manual |
| netplan | Not used |
| ifconfig | ip a |
| nmcli | nmcli |
| Network works by default | Must enable NetworkManager |

---

## GUI / Desktop Translation

| What You Expect | What It Means in Arch |
|----------------|----------------------|
| Desktop | Desktop Environment |
| GNOME/KDE ready | Must be installed |
| Black screen | No WM or DE |
| Login screen | Display Manager |
| GUI missing | Display stack incomplete |

---

## Display Stack Vocabulary

| Term | Meaning |
|----|--------|
| Display Server | Xorg or Wayland |
| X11 | xorg |
| Wayland | wayland |
| Display Manager | gdm, sddm, lightdm |
| Window Manager | Controls windows |
| Desktop Environment | Full desktop suite |

---

## Window Manager vs Desktop Environment

| Desktop Environment | Window Manager |
|--------------------|---------------|
| Full system | Windows only |
| Panel, settings, apps | No extras |
| GNOME, KDE, XFCE | i3, bspwm, dwm |
| Preconfigured | Manual config |

---

## Status Bar & Launcher

| Feature | Arch Tools |
|-------|-----------|
| Taskbar | polybar / waybar |
| App launcher | rofi / dmenu |
| Wallpaper | feh / swaybg |
| Settings GUI | Config files |

---

## Users & Privileges

| Other Distros | Arch Linux |
|--------------|------------|
| sudo auto | Manual setup |
| root locked | root enabled |
| GUI user tools | CLI first |

---

## Common Misunderstandings

| User Thinks | Arch Reality |
|-----------|-------------|
| System broken | Package missing |
| Desktop deleted | Never installed |
| Wi-Fi gone | Service disabled |
| Blank screen | No WM |
| Nothing launches | No launcher |

---

## Filesystem Differences

| Path | Arch |
|----|------|
| /etc/apt | Not present |
| /etc/dnf | Not present |
| /etc/pacman.conf | Present |
| /var/cache/pacman | Present |

---

## AUR (Arch User Repository)

| Other Distros | Arch |
|--------------|------|
| PPA | AUR |
| Official repo | Community |
| GUI store | CLI helper |
| Example | yay -S package |

---

## Mental Model

Other Distros: Install OS → Use system
Arch Linux:    Install OS → Build system

---

## Purpose

This document is meant to be opened alongside the terminal as a translator while switching to Arch Linux.

---

Happy building.
