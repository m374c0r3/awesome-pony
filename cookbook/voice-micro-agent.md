# Voice-command micro-agent

Execute voice transcriptions through a tiny bounded agent loop.

## How to

1. Send speech-to-text output as the prompt:
   ```sh
   { printf 'Interpret this command and run the required safe action:\n'; stt-command; } \
     | pony --no-session-output -q --max-iter 4 -p -
   ```
2. Restrict tools with configuration or a dedicated `PONY_HOME`.
3. Verify the resulting command output before reporting success.

## Notes

- Use a local or low-latency model for responsive commands.
- Keep `--max-tool-calls` small and avoid exposing secrets to voice input.
