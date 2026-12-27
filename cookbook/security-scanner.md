# Pre-install security scanner

Triage installers, executables, and libraries before running them.

## How to

1. Inspect files in read-only plan mode:
   ```sh
   pony --mode plan --max-iter 10 \
     -p "Inspect the downloaded installer and library files; identify risky behavior, obfuscation, and network calls. Do not execute them."
   ```
2. Collect evidence with `read`, `glob`, `grep`, and `webfetch` against hashes or
   package metadata.
3. Review findings, then execute only in an isolated `PONY_HOME`/container.

## Notes

- Use `--mode plan` to keep write/edit/patch disabled.
- Never expose credentials while scanning untrusted artifacts.
