# Stage: day

**Aim**: the participants say how their day is going.

## What to establish

1. When the message that started the session already said how the day is going, record
   it and read it back. Do not ask for what was already given.
2. Otherwise ask exactly this: "How is your day going?"
3. After the answer is read back, ask whether there is anything to add. One question at a
   time.

## Recording

- Use the `add_answer` tool for each participant's answer, in their words.
- When a participant corrects an answer, use `update_answer` with its identifier.
- When a participant withdraws an answer, use `remove_item`.

## Before closing the stage

- Read the answers back in a line or two, by identifier.
- No hint is needed in this stage: how a day is going is for the participants alone.
- When they say there is nothing to add, call `complete_stage`.
