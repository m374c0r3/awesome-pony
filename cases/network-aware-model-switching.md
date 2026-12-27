# Case: Network-aware model switching

## Summary

An auto-created Pony extension that selects a model profile based on the active
wireless network environment. It demonstrates Pony's extension hooks and local
self-modification without changing core code or requiring manual model flags.

## How it works

- The extension registers a `hook_model_request` callback.
- Before each model request, it detects the active wireless interface and reads
  its IPv4 subnet.
- It classifies the subnet into a local environment profile and maps that
  profile to a configured model.
- If the profile changed since the last request, it switches the active model
  with `config_switch_model`.
- Explicit CLI model selection (`-m`) takes precedence over the network rule.
- Switch events are appended to a local state log under `PONY_DATA_DIR`.

## Properties

- No core Pony changes: the behavior is implemented entirely as a shell
  extension using documented hooks and APIs.
- Works automatically across network changes while preserving explicit user
  overrides.
- Keeps state local to the instance data directory.
- Uses a small pre-check before switching to avoid unnecessary model changes.

## Review notes

- Hard-coded subnet and model mappings should be replaced by configuration
  placeholders when sharing the extension publicly.
- Network detection is local and best-effort; interfaces or `ip` output that are
  unavailable are treated as a no-op.
- Host-specific identifiers, addresses, and model names are intentionally omitted
  from this description.
