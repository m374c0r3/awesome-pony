# Semantic Unix Pipelines

Embed Pony in shell pipelines with `|`.

## How to

1. Feed text as the prompt with `-p -`:
   ```sh
   { printf 'Summarize the following error log:\n'; tail -n 200 app.log; } \
     | pony --no-session-output -q -p -
   ```
2. Chain the result into another command:
   ```sh
   git diff | ... | pony --no-session-output -q -p - > summary.md
   ```
3. Use `plan` mode for read-only transformations and `--no-session-output -q`
   for clean machine-readable output.

## Notes

- `-p -` reads the full prompt from stdin.
- Keep prompts explicit about the desired output format.
