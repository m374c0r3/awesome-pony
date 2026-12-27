# Git hooks

Use Pony as a commit or push hook.

## How to

1. Create an executable hook in `.git/hooks/` (for example `pre-commit`):
   ```sh
   #!/bin/sh
   exec pony --no-session-output -q --mode plan -p "Review staged changes with git diff --cached and report blocking issues only."
   ```
2. Give the hook an isolated `PONY_HOME` and explicit model/provider config.
3. Adjust the prompt and exit policy for your repository.

## Notes

- Keep hooks fast; use `--max-iter` and `--max-tool-calls`.
- Do not pass secrets into hook prompts; use the secret store.
