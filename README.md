# Sound BlasterX G6 Audio for Omarchy

An Omarchy Shell audio widget for Creative Sound BlasterX G6 owners. It keeps
the built-in Omarchy Audio panel and changes its bar and panel icon to match the
G6's actual output mode:

- Speakers use the normal volume-dependent speaker icon.
- Headphones use the matching Nerd Font headphones icon.

PipeWire exposes both physical G6 outputs as the same sink, so the stock audio
widget cannot distinguish them by device name. This plugin watches the state
persisted by `soundblaster-x-g6-cli` instead.

## Requirements

- Omarchy with the Quickshell-based Omarchy Shell plugin system.
- A Creative Sound BlasterX G6 connected over USB.
- [`soundblaster-x-g6-gui`](https://github.com/nils-skowasch/soundblaster-x-g6-gui),
  which installs `soundblaster-x-g6-cli`.
- USB HID access configured as described in the upstream G6 project's udev
  instructions.
- Output switching performed through `soundblaster-x-g6-cli` without
  `--no-persist`.

Install the G6 software using its upstream-recommended pipx package:

```bash
pipx install soundblaster-x-g6-gui
command -v soundblaster-x-g6-cli
```

Follow the upstream project documentation before controlling the device. Its
firmware compatibility and hardware-risk disclaimer apply.

## Install

Review the repository, then add the plugin:

```bash
omarchy plugin add https://github.com/VillainRU/omarchy-soundblaster-g6.git
```

Accept the prompt to enable the plugin during installation. It replaces the
built-in `omarchy.audio` widget while enabled.

For an unattended install from a repository you already trust:

```bash
omarchy plugin add https://github.com/VillainRU/omarchy-soundblaster-g6.git --enable --yes
```

## Add the output toggle keybinding

The plugin does not mutate Hyprland configuration automatically. The following
copy-paste command checks that `SUPER+SHIFT+H` is free, backs up
`~/.config/hypr/bindings.lua`, adds the binding, reloads Hyprland, and reports
configuration errors:

```bash
bindings_file="$HOME/.config/hypr/bindings.lua"
binding_command='soundblaster-x-g6-cli --toggle-output'

if rg -Fq "$binding_command" "$bindings_file"; then
  echo "Sound BlasterX G6 output binding is already installed."
elif hyprctl binds -j | jq -e '
  .[] | select(.modmask == 65 and ((.key // "") | ascii_downcase) == "h")
' >/dev/null; then
  echo "SUPER+SHIFT+H is already in use; edit $bindings_file manually."
  exit 1
else
  cp -a "$bindings_file" "$bindings_file.bak.soundblaster-g6.$(date +%Y%m%d%H%M%S)"
  printf '\n%s\n' \
    'o.bind("SUPER + SHIFT + H", "Sound Blaster output", "soundblaster-x-g6-cli --toggle-output")' \
    >> "$bindings_file"
  hyprctl reload
  hyprctl configerrors
fi
```

The equivalent line for manual editing is:

```lua
o.bind("SUPER + SHIFT + H", "Sound Blaster output", "soundblaster-x-g6-cli --toggle-output")
```

## How it works

The widget watches:

```text
~/.soundblaster-x-g6/g6.json
```

When the active PipeWire sink identifies as a Sound BlasterX G6, the widget
reads `playback.is_speakers` from that file. It uses a file watcher rather than
polling or starting a background process. Transient incomplete JSON is ignored
while the G6 CLI rewrites the file.

The plugin does not execute external commands, access the network, or write
files. The optional user-owned keybinding executes
`soundblaster-x-g6-cli --toggle-output`, which communicates with the G6 over
USB HID and updates the state file after a successful switch.

## Limitation

The physical output button on the G6 does not update the CLI state file. The
icon is guaranteed to stay synchronized when switching with the documented CLI
command or keybinding. Switching with another tool that does not update
`g6.json` can leave the icon stale.

If the state file is missing or invalid, the widget safely falls back to the
speaker icon.

## Update

Review and apply the next fast-forward update:

```bash
omarchy plugin update villainru.soundblaster-g6-audio
```

Or update all Git-managed plugins:

```bash
omarchy plugin update --all
```

## Remove

```bash
omarchy plugin remove villainru.soundblaster-g6-audio
```

Removing the plugin restores the built-in `omarchy.audio` widget when the
custom widget was enabled.

## Validate from source

```bash
omarchy plugin validate .
qmllint -I "$OMARCHY_PATH/shell" Panel.qml
```

## Security

Omarchy plugins run unsandboxed inside `omarchy-shell` when enabled. Review the
source before installing it. This plugin only reads the local G6 state file;
the separately installed G6 CLI and its USB HID behavior are governed by the
upstream G6 project.

## Attribution and license

`Panel.qml` and `Model.js` are derived from Omarchy's built-in Audio widget.
Omarchy and this modification are distributed under the MIT License. See
[`LICENSE`](LICENSE).
