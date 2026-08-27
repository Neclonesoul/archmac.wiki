# Clipboard

ARCHMAC uses the Wayland clipboard stack:

- `wl-clipboard`
- `cliphist`
- an application launcher/menu pipeline
- Hyprland binding: **Super + Shift + V**

## Behaviour

Normal application copy/paste remains:

```text
Ctrl + C
Ctrl + V
```

Clipboard history is opened with:

```text
Super + Shift + V
```

## Wayland clipboard persistence

Wayland applications do not necessarily keep clipboard data alive after the source application exits.

A clipboard history service solves this by watching clipboard changes and storing entries.

The ArchWiki Hyprland guidance uses `wl-paste --watch` with `cliphist store` and a launcher pipeline that decodes the selected item back into `wl-copy`.

ARCHMAC follows that architecture while using its own binding.

## Inspect

```bash
command -v wl-copy
command -v wl-paste
command -v cliphist
cliphist list | head
pgrep -af 'wl-paste|cliphist'
```

## Manual text test

```bash
printf 'ARCHMAC clipboard test\n' | wl-copy
wl-paste
```

Expected:

```text
ARCHMAC clipboard test
```

## Clear history

Before clearing anything important, inspect it:

```bash
cliphist list
```

If you deliberately want to wipe clipboard history:

```bash
cliphist wipe
```

## Troubleshooting

If **Super + Shift + V** opens nothing:

1. confirm Hyprland saw the binding
2. confirm `cliphist` is installed
3. confirm one or more `wl-paste --watch ... cliphist store` watchers are running
4. confirm the menu/launcher used by ARCHMAC is installed
5. test the pipeline manually
6. only then edit the config

Do not change the binding to `Super + V` merely because that is used in upstream examples.
