# Troubleshooting

ARCHMAC troubleshooting is state-first and layer-specific.

## 1. Capture state

```bash
uname -a
pacman -Q hyprland 2>/dev/null || true
hyprctl version 2>/dev/null || true
systemctl --user --failed
systemctl --failed
journalctl -b -p warning
```

## 2. Hyprland

```bash
hyprctl version
hyprctl systeminfo
hyprctl monitors
hyprctl devices
```

If the compositor is not running, inspect the launch/session logs rather than changing boot infrastructure.

## Hyprland binding registration

Because ARCHMAC uses Lua configuration, verify bindings against the live compositor:

```bash
hyprctl binds

A binding that parses successfully is not necessarily registered if it was placed in the wrong Lua structural scope.

For the clipboard-related V bindings:

hyprctl binds | grep -A8 -B3 -E 'key: V'

The known-good ARCHMAC system has both Super + V and Super + Shift + V registered.

Clipboard history is:

Super + Shift + V
```

## 3. Graphics

```bash
lspci -k | grep -A4 -Ei 'vga|display'
lsmod | grep i915
journalctl -b -k | grep -iE 'i915|drm|gpu'
```

Expected ARCHMAC graphics driver: `i915`.

## 4. Network

```bash
nmcli general
nmcli device
lspci -k | grep -A4 -i network
```

Preserve a working Broadcom driver configuration.

## 5. Audio

```bash
wpctl status
systemctl --user status pipewire wireplumber --no-pager
```

## 6. Clipboard

```bash
command -v wl-copy wl-paste cliphist
pgrep -af 'wl-paste|cliphist'
cliphist list | head
```

Clipboard history binding: **Super + Shift + V**.

## 7. Wallpaper

```bash
command -v archmac-wallpaper
pgrep -af hyprpaper
```

Test:

```bash
archmac-wallpaper /absolute/path/to/test-image.jpg
```

## 8. Failed services

```bash
systemctl --failed
systemctl --user --failed
```

Do not treat every failed optional user service as a system failure. Determine whether it belongs to the failing feature.

## 9. Regression discipline

If a previously working feature breaks:

```bash
cd ~/projects/archmac
git log --oneline --decorate -20
git diff
```

Prefer identifying the smallest regression and reverting/fixing it atomically over layering additional workarounds.
