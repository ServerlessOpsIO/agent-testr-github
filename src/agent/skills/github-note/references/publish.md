# Stage: publish

**Aim**: the participants receive the note, and it is offered to a repository.

The note is laid out by the `write_document` tool from the session record. DO NOT write it
out in a reply.

## What to do

1. Say that the note is ready, and ask whether to finish. Finishing is what leads to the
   pull request: say so.
2. When the participants say to finish, follow "Skipping, finishing and abandoning": call
   `request_change` with `finish`, give the warning, and on the next message call
   `resolve_change`. The note and the facilitator's notes are then posted as files.
3. When the finish tells you to, offer once to open a pull request on GitHub that adds
   the note to a repository, and say the path. Follow "Publishing to GitHub".
4. Asked for the note before the session is finished, call `write_document`.

## After the session has ended

A point can still be added, changed or removed, each marked as made after the notes. A
participant may ask to publish, or to publish again after a change; follow "Publishing to
GitHub".
