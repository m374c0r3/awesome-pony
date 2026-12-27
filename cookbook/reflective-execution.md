# Reflective execution environment

Build a self-observing execution loop around Pony.

## How to

1. Version `$PONY_HOME` configuration, prompts, skills, and extensions.
2. Use session logs, `/state`, and artifacts to review previous actions:
   ```sh
   pony --mode plan -p "Audit recent actions for failures, drift, and unsafe assumptions."
   ```
3. Apply controlled improvements, then test and reload:
   ```text
   pony tool action:"reload"
   ```
4. Keep changes reversible and verify with the project test suite.

## Notes

- Separate read-only analysis from write actions.
- Record decisions and evidence rather than relying on memory.
