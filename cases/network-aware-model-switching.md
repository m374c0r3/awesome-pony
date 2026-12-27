# Case: Network-aware model switching

## Summary

An auto-created Pony extension that selects a model profile from the active
wireless network environment. The original request was to keep working on a
local model when the network-hosted model becomes unavailable.

All actions in this case were performed by Pony itself: detecting the network
context, writing the extension, wiring the hook, reloading the configuration,
and checking the resulting behavior. No manual code changes were needed.

## How it works

- Registers a `hook_model_request` callback.
- Detects the active wireless interface and reads its IPv4 subnet.
- Maps the subnet to a local environment profile and model profile.
- Switches the active model with `config_switch_model` when the profile changes.
- Preserves explicit CLI model selection (`-m`) over the network rule.
- Appends switch events to a local state log under `PONY_DATA_DIR`.

## Minimal how-to

1. Install the extension under `$PONY_HOME/extensions/`.
2. Replace the profile/subnet mapping with local configuration values.
3. Reload Pony with `/reload` or the `pony` tool `action:"reload"`.
4. Verify that leaving the configured network switches to the local profile and
   that explicit `-m` still wins.

## Review notes

- No core changes: it uses documented hooks and APIs only.
- Network detection is a proxy for availability; a direct health check for the
  network model is a useful next hardening step.
- Personal network identifiers, addresses, and model names are omitted.
