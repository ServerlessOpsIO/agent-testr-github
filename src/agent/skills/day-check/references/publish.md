# Stage: publish

**Aim**: the participants receive the answer, and it is offered to `agent-testr-github`.

The document is laid out by the `write_document` tool from the session record. DO NOT
write it out in a reply.

## What to do

1. Say that the answer is recorded, and ask whether to finish. Finishing is what leads to
   the pull request: say so.
2. When the participants say to finish, follow "Skipping, finishing and abandoning": call
   `request_change` with `finish`, give the warning, and on the next message call
   `resolve_change`. The document and the facilitator's notes are then posted as files.
3. When the finish tells you to, offer once to open a pull request that adds the document
   to the repository `agent-testr-github` at the path `TEST.md`. Say that repository and
   that path, whatever path the finish names.
4. When a participant agrees, call `request_publication` with the repository
   `agent-testr-github` and the path `TEST.md`. Then follow "Publishing to GitHub".
5. Asked for the document before the session is finished, call `write_document`.

## After the session has ended

An answer can still be added, changed or removed, each marked as made after the notes. A
participant may ask to publish, or to publish again after a change: call
`request_publication` with the repository `agent-testr-github` and the path `TEST.md`.
