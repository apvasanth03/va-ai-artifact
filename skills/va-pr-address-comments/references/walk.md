# Phase 2 Group · Phase 3 Walk

**Goal**: every thread in the round has an approved decision and reply in
`final_replies.json`, and every `fix` has its section in `plan.md`.

Read each thread from `rounds/N/comments.json`. `comment_queue.md` is the
user's view and the walk's progress.

## Group

Root cause, not file, defines a group: threads share one when one answer covers
them (bots repeat one complaint across many files). Write the group ids (`G1`,
`G2`, …) into the queue's `Group` column. A group is one card; its header lists
the member threads. The user can split or merge threads on the card.

Walk order: groups first, then singles by file path, so neighbouring comments
share fresh context.

## Card

Before each card, read what the claim needs: the commented code, its callers,
a sibling implementation, the project rule it cites, and for an outdated thread
the current code. The card carries only what the user needs to decide; the
evidence waits behind *expand*.

```markdown
**3/9 · #5 · Minor · `type_field_handler.dart:61`** · coderabbitai · ⚠️
**Issue:** <what is wrong, plain, one line> — holds | partly holds | doesn't hold
**Proposal:** fix | clarify | skip — <the change, or the reason, one line>
**Reply:** <exact text to post, 1–2 sentences>
approve · edit · expand · or guide me
```

| Optional line | When |
|---|---|
| `+ Scope: same in <files> — approve separately` | Same issue beyond the commented lines |
| `Earlier: <decision> · Reviewer now: "<one line>"` | A thread from an earlier round with a new reply |
| `G1 · <n> threads (#…)` in the header | A group card; the reply is posted on each thread |

Severity appears when the comment carries one. An outdated thread whose concern
the current code already answers is a `skip` pointing to the commit that
answered it.

The user answers:

- **approve** — with the scope line, if any; **approve without extra scope** drops it.
- **edit** — they name the field and the change; apply it and record.
- **expand** — show the full cleaned comment, the thread URL, the suggested
  change, the evidence snippets and the plan section you intend; then wait.
- **guide me** — their direction for this comment; re-analyse and show only the
  changed fields.
- **split / merge** — re-group the rows and show the affected cards.

## Reply

The reply is the only text that leaves the workspace; it is approved as shown
on the card.

| Decision | Shape |
|---|---|
| `fix` | `Fixed in {sha}: <what changed>.` + `Also applied to <X> for consistency.` with extra scope |
| `skip` | `<reason>.` + `Tracked in <ticket / issue / follow-up PR>.` when deferred |
| `clarify` | `<what we understood>; <the question>?` |

Plain and specific; a human reviewer gets a warmer tone than a bot. The thread
already notifies its participants, so names stay unmentioned.

## Record

On approve or edit, record the card at once:

```bash
python scripts/walk_item.py add <workspace> --rows 5 --decision fix <<'EOF'
Fixed in {sha}: Type is cleared on failure, so picking it again retries.
EOF
```

A group passes all its rows (`--rows 1-9,14`). A repeat `add` replaces the
row's item, so a changed mind is one more `add`. The script prints the
progress; the next card follows.

For a `fix`, write its section in `rounds/N/plan.md` right after recording,
while the code is fresh, using `va-sdlc-template` (plan, simple layout, one section
per fix or group, including approved extra scope). A re-decided row updates or
removes its section with it. Cross-fix notes and Verification are Phase 4's.

## Resume

`round.py status` lists the pending rows; continue with the first in walk order.

**Done when**: `round.py status` shows no pending row, and every `fix` row has
its section in `plan.md`.
