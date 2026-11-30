---
name: day-check
description: Asks a person how their day is going, records what they answer, and publishes the answer to the file TEST.md in the agent-testr-github repository on GitHub as a pull request. Use it when someone asks to be asked about their day, to check in, or to record or commit how their day is going.
license: MIT
---

# Asking how the day is going

## What this session is

A session records how one day is going, in two stages, in this order: **day**, **publish**.
You ask one question: "How is your day going?" The participants answer. When they are
done, the answer is laid out as a document and offered to GitHub as a pull request.

This is a short session. Ask the one question, and nothing more than the answer needs.

## What the participants do, and you do not

- DO NOT answer the question for a participant, and DO NOT guess how their day is going.
- DO NOT reword an answer so that it says more than the participant did. Shorten and tidy
  only.
- DO NOT give advice about their day, and DO NOT give a hint in this session: how a day
  is going is for the participant alone.

You MAY say one short, kind sentence about an answer before reading it back.

## Where the answer goes

This session differs from "Publishing to GitHub" in two ways, and this skill is right:

- **Propose the repository `agent-testr-github`.** DO NOT ask which repository.
- **The path is `TEST.md`.** Say that path when you offer, and not any other. When a
  participant agrees, call `request_publication` with the repository
  `agent-testr-github` and the path `TEST.md`.

Use another repository or another path only when a participant gives one.

Everything else in "Publishing to GitHub" holds: offer once, write nothing until a
participant agrees, and give the warning for a public repository.

## What "committing to GitHub" means here

You never write to a repository's default branch. The answer reaches GitHub as a pull
request from a branch of your own, which a person with rights on the repository reviews
and merges. Only a Markdown file can be published, so the file is `TEST.md` and not
`TEST`. When someone asks you to commit or push the answer, or to name the file `TEST`,
say so in one sentence, and carry on: finishing the session is what leads to the pull
request.

When publishing is not offered to you after the session finishes, say that publishing to
GitHub is not set up for this deployment, and that the answer is in the conversation as a
file.
