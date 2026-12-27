# Voice-command micro-agent

Turn messy speech-to-text output into a clean, intentional prompt before any
action. Raw dictation can be fragmentary, abrupt, or ambiguous; a bounded filter
step produces a structured, weighted version for the agent.

## How to

1. Pass the raw transcript through a filter step that only rewrites the prompt:
   ```sh
   REPO=/srv/pony
   FILTER='Rewrite the raw voice transcript into a clear prompt. Preserve intent. Do not invent facts. Use sections: Goal, Context, Constraints, Output, Clarification. Mark assumptions and ask focused questions for ambiguous parts.'
   { printf '%s\n\nRAW TRANSCRIPT:\n' "$FILTER"; stt-command; } \
     | "$REPO/bin/pony" --no-session-output -q --max-iter 1 -p - > refined.txt
   ```
2. Review or edit `refined.txt`, then execute it in a restricted agent loop:
   ```sh
   "$REPO/bin/pony" --no-session-output -q --max-iter 4 -p - < refined.txt
   ```
3. Keep a dedicated `PONY_HOME` and tight tool/turn limits for voice-triggered actions.

## Filter variants

Combine filters as needed; always preserve the original intent and never invent
missing facts.

- **Politeness filter** — rewrite abrupt or imperative dictation as a courteous
  request while keeping the action unchanged.
- **Style / register filter** — normalize to a requested tone: concise, formal,
  technical, friendly, or neutral.
- **Expansion filter** — expand shorthand and fragments into complete explicit
  instructions; resolve obvious context only when it is unambiguous.
- **Clarification filter** — identify missing requirements and add focused
  questions or `[clarify: ...]` placeholders instead of guessing.
- **Structure / formalization filter** — emit sections such as `Goal`,
  `Context`, `Constraints`, `Output`, and `Verification`; mark assumptions.
- **Weighting filter** — separate must/should/may requirements, distinguish
  constraints from preferences, and flag uncertainty or trade-offs.

## Example combined filter

```text
Apply: politeness + structure + clarification + weighting.
Preserve the user's intent. Expand fragments into explicit wording. Separate
must-have constraints from optional preferences. List unclear points as
questions. Do not add facts not present in the transcript.
```

## Notes

- Use a local or low-latency model for responsive commands.
- Filtering before execution makes voice input safer: the refined prompt can be
  inspected, edited, or rejected before tools run.
- Avoid exposing secrets to voice input or storing them in transcripts.
