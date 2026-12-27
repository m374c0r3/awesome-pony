# Extensions and hooks

Extend Pony with plain shell extensions and hooks.

## How to

1. Create `$PONY_HOME/extensions/<name>.sh`.
2. Register tools with `tool_register NAME "DESC" '<schema>'` and implement
   `tool_NAME()`.
3. Add lifecycle functions such as `hook_tool_post`, `hook_model_request`, or
   `hook_session`.
4. Reload with `pony` tool `action:"reload"` or `/reload` in the TUI.

## Notes

- Available hooks: `hook_init`, `hook_tool_pre`, `hook_tool_post`,
  `hook_model_request`, `hook_model_response`, `hook_model_error`,
  `hook_stream_phase`, `hook_stream_end`, `hook_session`, `hook_background`,
  `hook_shutdown`.
- See `extensions/example.sh` and `config/pony.conf` in the main repository.
