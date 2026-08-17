# Contributing Sound Blaster device support

This project adds model-specific output detection to Omarchy's built-in Audio
widget. Contributions for additional Creative Sound Blaster devices are
welcome, but support claims must be tied to an exact model and real hardware.

## Device pull request requirements

A pull request adding a device must include:

1. The exact retail model name and the PipeWire properties used to identify it.
2. A documented, linkable userspace backend or state source for determining
   the active hardware output.
3. A device adapter in `Panel.qml` that returns a normalized `speakers` or
   `headphones` mode without changing behavior for unrelated audio sinks.
4. Setup instructions for required software and device permissions.
5. Real-hardware test results for every mode claimed as supported, including
   how the switch was triggered and whether physical controls remain in sync.
6. A new or updated row in the device support table in `README.md`.

Do not mark a device as supported based only on a similar model, a product
manual, or untested code. Experimental work is welcome, but it must be labelled
experimental and must not change the fallback behavior for other devices.

## Implementation guidance

- Keep the stock Omarchy Audio panel behavior intact.
- Add model detection and output-mode routing through
  `soundBlasterOutputMode()`.
- Prefer event-driven state such as a file watcher or a native signal over
  polling and background processes.
- Do not execute external commands, access the network, or write device state
  from the widget merely to determine the icon.
- Ignore transient or malformed state safely and retain or fall back to a
  conservative speaker icon.
- Keep global keybindings user-owned and documented; plugin installation must
  not edit Hyprland configuration automatically.

## Validation

Before submitting a pull request, run:

```bash
omarchy plugin validate .
/usr/lib/qt6/bin/qmllint -I "$OMARCHY_PATH/shell" Panel.qml
jq empty manifest.json
git diff --check
```

Also test the plugin in every documented output mode on the exact device and
check fresh `omarchy-shell` logs for new QML warnings or errors after each
transition.

In the pull request, list the device, firmware if known, backend version,
switching method, tested modes, and any synchronization limitations.
