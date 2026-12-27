# Self-modification and hot reload

Let Pony edit its own prompts, config, skills, and extensions safely.

## How to

1. Edit the relevant file under `$PONY_HOME` (for example a system prompt,
   `pony.conf`, or `extensions/<name>.sh`).
2. Reload without restarting:
   ```text
   pony tool action:"reload"
   ```
   or `/reload` in the TUI.
3. Verify the new behavior with tests and a short bounded prompt.

## Notes

- Keep changes small, reversible, and covered by tests.
- The `full` system prompt profile enables meta-harness guidance.
- [Network-aware model switching](../cases/network-aware-model-switching.md) is
  an auto-created extension built after a request to continue on a local model
  when the network model fails.
