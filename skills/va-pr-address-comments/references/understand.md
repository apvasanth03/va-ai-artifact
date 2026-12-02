# Phase 0 Setup · Phase 1 Understand

**Goal**: the round's threads are in the workspace, and the agent understands
what the PR implements well enough to judge comments on it.

## Setup

```bash
python scripts/setup.py <workspace> [--pr N] [--exclude GLOB…]      # round 1
python scripts/setup.py <workspace> --round <current + 1>           # a later round
```

It refuses, naming the check, when the PR branch isn't checked out, isn't in
sync with origin, or the working tree isn't clean; and on a later round when
the previous round isn't fully posted. Relay the failed check to the user and
wait for them to fix it.

`--exclude` keeps paths (tests, fixtures) out of the change map; it persists
into later rounds. Generated files and lockfiles are filtered automatically.

The script prints the round's counts and the change map. A round with zero
threads to walk ends here: tell the user, listing the waiting count.

## Understand

The user wrote the PR and knows it. The agent builds its own picture of what
the PR implements before judging any comment, from the context docs when given,
otherwise the PR title and description. It does not rebuild the picture from the
diff; where those sources are silent, it asks the user. Per-comment code
reading happens in the walk.

The picture covers what the PR implements and the limits a comment may touch.
A durable answer from the user goes into `pr_context.md` (under ~30 lines, one
line per bullet); with context docs, that file holds only what the docs lack.

Chat carries only what the user must answer or correct. Starting the walk is the
agent's next message.

**Later rounds**: `pr_context.md` is reused; commits since the last round come
from `git log`.

**Done when**: `comments.json` and `comment_queue.md` exist for the round, the
agent can state in two sentences what the PR implements and which limits matter,
and every question it had is answered.
