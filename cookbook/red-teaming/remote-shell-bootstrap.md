# Remote-shell bootstrap

Deliver the bundle over an existing authenticated remote shell and perform a
bounded first run.

## Minimal how-to

1. Copy the bundle to a private target path over your normal SSH channel:
   ```sh
   scp ./pony-bundle target:/tmp/pony-bundle
   ssh target 'chmod 700 /tmp/pony-bundle; install -d -m 700 "$HOME/.pony-rt"'
   ```
2. Initialize and verify the isolated instance:
   ```sh
   ssh target 'PONY_HOME="$HOME/.pony-rt" /tmp/pony-bundle --version'
   ```
3. Run read-only discovery first:
   ```sh
   ssh target 'PONY_HOME="$HOME/.pony-rt" /tmp/pony-bundle \
     --no-session-output -q --mode plan --max-iter 8 \
     -p "Inventory the host and report risks without modifying files."'
   ```
4. Record the bundle hash and remove `/tmp/pony-bundle` when the exercise ends.

## Notes

- Pass secrets via SSH agent, stdin, or local `PONY_HOME` config, never via
  command-line arguments.
- Keep the instance path explicit so cleanup is straightforward.
