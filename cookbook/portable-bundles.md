# Portable bundles

Build one self-extracting script and run it on another machine.

## How to

1. Configure an isolated `PONY_HOME`.
2. Build:
   ```sh
   ./bin/pony --bundle ./out/pony
   ```
3. Copy `out/pony` to the target and run it:
   ```sh
   PONY_HOME=/srv/pony-instance ./out/pony --version
   ```
4. Re-package after edits:
   ```sh
   PONY_HOME=/srv/pony-instance /srv/pony-instance/bin/pony --bundle ./out/pony-next
   ```

## Notes

- Includes runtime (`bin/`, `lib/`, `prompts/`) and current `PONY_HOME` config,
  secrets, skills, extensions, systems, and `AGENTS.md`.
- First extraction is verbose and writes `$PONY_HOME/.bundle-id`; matching ids
  execute directly, changed ids re-extract with overwrite/add.
- Typically ~100 KB with 5–10 model connectors; secrets are compressed, not
  encrypted, and the bundle is mode `700`.
