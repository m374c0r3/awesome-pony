# API mocker

Use Pony's mock provider for deterministic offline tests.

## How to

1. Create a mock directory with scripted turns:
   ```sh
   mkdir -p ./mock
   printf '%s\n' 'data: {"choices":[{"index":0,"delta":{"role":"assistant","content":"OK"},"finish_reason":"stop"}]}' 'data: [DONE]' > ./mock/001.sse
   ```
2. Run Pony against it:
   ```sh
   pony --provider mock --mock-dir ./mock --no-session-output -q -p "test"
   ```

## Notes

- Additional turns use `002.sse`, `003.sse`, and so on.
- Useful for tests, demos, and reproducible agent pipelines.
