# Wallpapers

ARCHMAC integrates **Hyprpaper** with **Thunar** and provides a terminal helper.

## Thunar workflow

Right-click a supported image and choose:

**Set as ARCHMAC Wallpaper**

Supported image formats include:

- PNG
- JPG
- JPEG
- WebP

The wallpaper is applied immediately and the selection is persisted.

## Terminal workflow

```bash
archmac-wallpaper /path/to/image.jpg
```

Example:

```bash
archmac-wallpaper ~/Pictures/wallpapers/forest.jpg
```

## Persisted wallpaper state

The verified ARCHMAC wallpaper path is:

~/.config/archmac/wallpapers/current.png

Both Hyprpaper and Hyprlock reference this persisted image.

Active configuration files:

~/.config/hypr/hyprpaper.conf
~/.config/hypr/hyprlock.conf
```

## Canonical implementation

The main repository contains:

```text
bin/archmac-wallpaper
config/Thunar/uca.xml
docs/WALLPAPERS.md
assets/wallpapers/
```

Use those files rather than creating a second wallpaper mechanism.

## Troubleshooting

Check:

```bash
command -v archmac-wallpaper
command -v hyprctl
pgrep -af hyprpaper
```

Then run the helper manually from a terminal so errors remain visible.

For Thunar integration, verify the custom action exists in the deployed Thunar configuration.

## Principle

Wallpaper state is user configuration, not boot infrastructure. Wallpaper problems should never result in EFI, display-manager, or bootloader modifications.
