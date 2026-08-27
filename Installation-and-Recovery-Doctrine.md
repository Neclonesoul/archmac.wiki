# Installation and Recovery Doctrine

ARCHMAC separates **desktop configuration** from **boot recovery**.

This is deliberate.

## Golden rule

> A working boot configuration is infrastructure. Do not modify it to solve an unrelated desktop or installation-media problem.

ARCHMAC does **not** automate EFI or bootloader modification.

## Diagnose before modify

Use this order:

1. Observe the failure.
2. Record current state.
3. Identify the failing layer.
4. Test the least invasive hypothesis.
5. Change one thing.
6. Verify.
7. Commit the known-good state or roll back.

## Installation-media failures

If an Arch installer USB does not boot normally:

- stop
- verify the ISO
- recreate the USB
- check firmware/boot selection
- try another standard supported media path

Do **not** immediately:

- rewrite EFI entries
- replace a working bootloader
- install another boot manager
- stack GRUB + rEFInd + custom EFI workarounds
- alter NVRAM merely to force one installer image to boot

## Existing dual-boot state

ARCHMAC was developed on a Mac that already had a known-good Apple EFI/dual-boot arrangement.

That existing boot arrangement should be preserved unless a boot-specific problem has been positively identified.

## Recovery evidence

Before modifying anything boot-related, capture:

```bash
lsblk -f
findmnt
sudo efibootmgr -v 2>/dev/null || true
find /boot -maxdepth 3 -type f | sort
find /boot/efi/EFI -maxdepth 3 -type f 2>/dev/null | sort
```

Also record exactly what currently boots and what does not.

## Package/desktop problems are not EFI problems

Examples:

- Hyprland fails to launch → inspect Hyprland/session logs.
- Wi-Fi fails → inspect NetworkManager/driver state.
- Waybar fails → inspect Waybar config/logs.
- clipboard history fails → inspect `wl-paste`, `cliphist`, launcher pipeline.
- installer USB white-screens → diagnose media/graphics/boot path first.

Escalate layers only when evidence points upward.
