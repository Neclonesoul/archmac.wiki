# Hardware — MacBookPro9,2

ARCHMAC currently targets the **Apple MacBookPro9,2**, the 13-inch Mid-2012 non-Retina MacBook Pro.

## Known ARCHMAC machine

| Component | ARCHMAC target |
|---|---|
| Model | Apple MacBookPro9,2 |
| Display | 13-inch, 1280×800 |
| CPU | Intel Core i5-3210M |
| Graphics | Intel HD Graphics 4000 |
| Kernel graphics driver | `i915` |
| Wi-Fi | Broadcom |
| Keyboard/trackpad | Apple internal USB devices |
| Keyboard backlight | Apple SMC |
| Storage baseline | Kingston A400 SSD |
| Audio stack | PipeWire / WirePlumber |

## ArchWiki compatibility baseline

The ArchWiki MacBookPro9,x page covers both the 15-inch MacBookPro9,1 and 13-inch MacBookPro9,2.

It reports the following hardware as working on the family:

- touchpad
- keyboard
- Ethernet
- Broadcom Wi-Fi
- Bluetooth
- webcam
- microphone
- SD-card reader

Thunderbolt and the IR receiver have historically had less complete testing.

## Graphics

Intel HD Graphics 4000 is an Ivy Bridge integrated GPU and uses the in-kernel `i915` driver.

ARCHMAC intentionally starts with the polished Hyprland experience enabled. Do **not** disable animations, blur, transparency, shadows, or other visual features pre-emptively merely because the machine is old.

The 1280×800 desktop workload is modest. Optimise only after measuring actual behaviour.

For heavy workloads or games, switch to the **Performance** profile rather than permanently degrading the normal desktop.

## Broadcom Wi-Fi

The MacBookPro9,x ArchWiki notes that Wi-Fi may not work from the installer environment without the correct Broadcom driver/firmware.

For the installed ARCHMAC workstation, preserve whichever Broadcom driver is already proven functional.

Useful inspection commands:

```bash
lspci -k | grep -A4 -i network
ip link
nmcli device
lsmod | grep -E 'wl|b43|bcma|brcm'
```

Do not replace a working Wi-Fi driver merely because an upstream guide presents another valid option.

## Hardware inspection

```bash
hostnamectl
lscpu
lspci -nnk
lsusb
lsblk -f
findmnt
ip link
hyprctl monitors
hyprctl devices
```

Capture current state before making hardware-specific changes.
