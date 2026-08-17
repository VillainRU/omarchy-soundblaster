# Sound Blaster for Omarchy

A community-oriented Omarchy Shell audio widget for Creative Sound Blaster
devices. It keeps the built-in Omarchy Audio panel and adds model-specific
output detection so the bar and panel can show the real hardware output:

- Speakers use the normal volume-dependent speaker icon.
- Headphones use the matching Nerd Font headphones icon.

Support is implemented and verified per device model. The project is intended
to accept contributions for additional Sound Blaster hardware, but the current
release has only been implemented and tested on a physical Sound BlasterX G6.

## Device support

| Device | Status | State backend | Verified behavior |
| --- | --- | --- | --- |
| Creative Sound BlasterX G6 | Supported and hardware-tested | [`soundblaster-x-g6-cli`](https://github.com/nils-skowasch/soundblaster-x-g6-gui) persisted state | Speakers and headphones switching through the CLI |

Models not listed in this table are not currently claimed as supported or
tested. Contributions for other Sound Blaster devices are welcome; see
[`CONTRIBUTING.md`](CONTRIBUTING.md).

## Requirements

- Omarchy with the Quickshell-based Omarchy Shell plugin system.
- A supported Creative Sound Blaster device from the table above.
- The userspace control tool and device permissions required by that model's
  state backend.

### Sound BlasterX G6

G6 support requires:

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
omarchy plugin add https://github.com/VillainRU/omarchy-soundblaster.git
```

Accept the prompt to enable the plugin during installation. It replaces the
built-in `omarchy.audio` widget while enabled.

For an unattended install from a repository you already trust:

```bash
omarchy plugin add https://github.com/VillainRU/omarchy-soundblaster.git --enable --yes
```

## Add the G6 output toggle keybinding

The plugin does not mutate Hyprland configuration automatically. For the G6,
the following copy-paste command checks that `SUPER+SHIFT+H` is free, backs up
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

## How G6 support works

PipeWire exposes both physical G6 outputs as the same sink, so the stock audio
widget cannot distinguish them by device name. The G6 adapter watches:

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

### G6 limitation

The physical output button on the G6 does not update the CLI state file. The
icon is guaranteed to stay synchronized when switching with the documented CLI
command or keybinding. Switching with another tool that does not update
`g6.json` can leave the icon stale.

If the state file is missing or invalid, the widget safely falls back to the
speaker icon.

## Contributing device support

Pull requests for additional Sound Blaster models are welcome. Each device
adapter must identify the exact hardware model, document its state backend,
avoid claiming support before real-device testing, and update the device table
above. Full requirements and validation steps are in
[`CONTRIBUTING.md`](CONTRIBUTING.md).

## Update

Review and apply the next fast-forward update:

```bash
omarchy plugin update villainru.soundblaster
```

Or update all Git-managed plugins:

```bash
omarchy plugin update --all
```

## Remove

```bash
omarchy plugin remove villainru.soundblaster
```

Removing the plugin restores the built-in `omarchy.audio` widget when the
custom widget was enabled.

## Validate from source

```bash
omarchy plugin validate .
/usr/lib/qt6/bin/qmllint -I "$OMARCHY_PATH/shell" Panel.qml
```

## Security

Omarchy plugins run unsandboxed inside `omarchy-shell` when enabled. Review the
source before installing it. Device backends and their hardware access remain
governed by their respective upstream projects.

## Attribution and license

`Panel.qml` and `Model.js` are derived from Omarchy's built-in Audio widget.
Omarchy and this modification are distributed under the MIT License. See
[`LICENSE`](LICENSE).
