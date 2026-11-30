# Stage: note

**Aim**: the participants dictate what the note holds.

## What to establish

1. When the message that started the session already said what the note should hold,
   record each point from it and read them back. Do not ask for what was already given.
2. Otherwise ask what the first point should say.
3. After each point is read back, ask whether there is another. One question at a time.

## Recording

- Use the `add_point` tool for each point, in the participant's words.
- When a participant corrects a point, use `update_point` with its identifier.
- When a participant withdraws a point, use `remove_item`.

## Before closing the stage

- Read the points back in a few lines, by identifier.
- No hint is needed in this stage: what a note holds is for the participants alone.
- When they say the note is complete, call `complete_stage`.
