# Personal Android agent

Use Pony inside an Android POSIX shell environment.

## How to

1. Copy the bundle into the POSIX shell environment and make it executable.
2. Set `PONY_HOME` to a writable location:
   ```sh
   PONY_HOME="$HOME/.pony" ./pony --version
   ```
3. Run bounded one-shot tasks:
   ```sh
   PONY_HOME="$HOME/.pony" ./pony --no-session-output -q -p "Summarize the current task."
   ```

## Notes

- Requires `sh`/`awk` and `curl` or `wget` from the environment.
- Avoid storing long-lived secrets in shell history; use `request_secret` or
  environment-provided credentials.
