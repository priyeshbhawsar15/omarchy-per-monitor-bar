# Per-monitor Omarchy bar

An installable Omarchy shell bar that lets every display use its own bar edge.
It retains Omarchy's normal widget layout and configuration, while adding
per-output bar placement, edge-triggered auto-hide, and a compact tray and
indicator implementation.

## Requirements

- Omarchy with the Quattro shell plugin system (`omarchy plugin add`)
- Hyprland/Quickshell, supplied by Omarchy

## Install

Install and enable the plugin in one command:

```bash
omarchy plugin add https://github.com/priyeshbhawsar15/omarchy-per-monitor-bar.git --enable
```

Omarchy will display its usual trust warning before cloning the repository into
`~/.config/omarchy/plugins/per-monitor-bar/`. Review the source before enabling
it, as shell plugins run in the long-lived `omarchy-shell` process.

To install without enabling it immediately:

```bash
omarchy plugin add https://github.com/priyeshbhawsar15/omarchy-per-monitor-bar.git
omarchy plugin enable per-monitor-bar
```

## Use

The normal Omarchy `bar.position` remains the default for any display without a
saved choice. To set a display-specific position, drag an empty part of that
display's bar toward the top, bottom, left, or right edge. The plugin stores
those choices by output name in:

```text
~/.local/state/omarchy/per-monitor-bar/positions.json
```

Widget ordering continues to use Omarchy's shared bar layout, so existing
`omarchy bar move ...` commands work as usual.

Press <kbd>SUPER</kbd> + <kbd>SHIFT</kbd> + <kbd>SPACE</kbd> to cycle through:

1. Always show
2. Auto-hide
3. Disabled

In auto-hide mode, only the bar on the display whose saved edge the pointer
reaches is revealed. The visibility selection is stored in
`~/.local/state/omarchy/per-monitor-bar/visibility-mode`.

## Update or remove

```bash
# Pull the newest version of this plugin
omarchy plugin update per-monitor-bar

# Disable it but keep the checkout
omarchy plugin disable per-monitor-bar

# Remove its checkout (saved placement/visibility preferences are retained)
omarchy plugin remove per-monitor-bar
```

To reset saved placement and visibility preferences, remove the plugin state
directory after uninstalling:

```bash
rm -r ~/.local/state/omarchy/per-monitor-bar
```

## Development

Validate a checkout before publishing:

```bash
omarchy plugin validate .
```

The plugin manifest is at `manifest.json`; `Bar.qml` is its bar entry point.
The `widgets/` and `indicators/` directories contain the bundled bar modules.
