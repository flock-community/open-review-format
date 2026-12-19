# Open Review Format for Git 0.1

A format for reviewing a diff together: humans, coding agents and review agents leave comments, threads, verdicts, tags and scores on it.

It has two shapes:

- **Events — the log.** Source of truth. Participants only *add* events. See [Events](#events).
- **The view.** Current state, derived by folding the events. Participants *read* it; only the folding implementation produces it.

Both hold **results only** and are **self-contained**: nothing in them needs a skill, prompt or file outside them to be understood. Machine-readable definitions: `schema/open-review-format-0.1.schema.json` (view) and `schema/open-review-format-events-0.1.schema.json` (one event). The key words MUST, SHOULD and MAY are used as in RFC 2119.

## Top level (view)

| Field | Req | Meaning |
|---|---|---|
| `format` | ✓ | Always `"open-review-format"` |
| `version` | ✓ | `"0.1"` |
| `diff` | ✓ | `{ repo?, base, head, ticket?, run? }`. `head` is a commit SHA, or `"WORKTREE"` for uncommitted changes. `ticket` is the tracker key of the work (e.g. `PRICE-123`) and `run` the id of the run that produced the change; both are for tracing a review back to its origin |
| `definitions` | | Lookup table for tags |
| `reviews` | | One reviewer's pass over one `head`, with a verdict |
| `comments` | ✓ | Flat list; threads via `reply_to` |
| `tags` | | Tags about the whole diff |

## Author

`{ name, type: "human" | "agent", role?, model?, version? }`. `role` is free text; suggested `coder`, `reviewer`, `scorer`. `version` is the agent's own version (its instructions and configuration, not the model), the same one tags write as `by: name@version`. It lets results of two versions of an agent be compared.

## Reviews

| Field | Req | Meaning |
|---|---|---|
| `id`, `author`, `head` | ✓ | `head` = the diff version this review looked at |
| `verdict` | ✓ | `APPROVE` · `REJECT` · `COMMENT` |
| `body`, `submitted_at`, `tags` | | |

A review whose `head` differs from `diff.head` is **stale**. Merge rules (who must approve) are consumer policy, not format.

## Comments

| Field | Req | Root only | Meaning |
|---|---|---|---|
| `id`, `author`, `body` | ✓ | | `body` may be `""` for tag-only annotations |
| `reply_to` | | | Parent comment id; `null`/absent = thread root |
| `review_id` | | ✓ | Review that produced this thread |
| `timestamp` | | | ISO 8601, see [Events](#events) |
| `kind` | | | Label, see [Kinds](#kinds) |
| `blocking` | | ✓ | `true` = must be addressed before merge; `false` = optional. Absent = not stated |
| `to` | | | Who should answer, e.g. `coding-agent` |
| `tags` | | | See [Tags](#tags-with-optional-score) |
| `path` | | ✓ | Repo-relative. No path = comment on the whole diff. For a renamed file: the new path, on both sides; for a deleted file: the old path |
| `side`, `line` | | ✓ | `LEFT` (old) / `RIGHT` (new), 1-based. No line = file comment |
| `start_side`, `start_line` | | ✓ | Multi-line ranges |
| `selected_text` | | ✓ | Exact text at the anchor; used to re-anchor after edits |
| `status` | | ✓ | `open` (default) · `resolved` · `wontfix` · `orphaned` |
| `status_reason` | | ✓ | Why, especially for `wontfix` |
| `suggestion` | | | Replacement for exactly the root's lines (GitHub suggestion block) |
| `applied_in` | | | Commit where the change was actually made |

Replies inherit location and status from their root.

**Who may close a thread** is consumer policy, not format. A consumer SHOULD let only the thread's author or a human set `resolved` or `wontfix` on a `blocking` thread, so whoever made a change cannot close the findings against it.

**Re-anchoring:** after edits, find `selected_text` first (nearest match to the old line), then fall back to the line. If neither works, the thread becomes `orphaned`. Comments are never deleted.

## Kinds

`kind` uses the [Conventional Comments](https://conventionalcomments.org) labels, plus one of our own:

| Kind | Use |
|---|---|
| `attention` | Agent → reviewer: look here (our addition; usually from the coding agent) |
| `issue` | A problem in the code |
| `suggestion` | A proposed improvement |
| `todo` | Small, necessary change |
| `nitpick` | Trivial, preference-based |
| `question` | Needs an answer, not necessarily a change |
| `thought` | An idea, no action required |
| `chore` | Process task (e.g. update changelog) |
| `note` | Information for the reader |
| `praise` | Something done well |

Conventional Comments' `(blocking)` / `(non-blocking)` decoration is the `blocking` field. Other kinds are allowed.

## Tags (with optional score)

A tag is a label. A tag with a `value` is a score. Same thing, one list.

```json
"tags": [
  { "id": "assumption", "by": "coding-agent@0.3" },
  { "id": "security/input-validation", "by": "security-review@1.2", "value": 0.55,
    "reason": "Endpoint requires login", "factors": { "exploitability": 0.4, "impact": 0.7 } },
  { "id": "noise", "by": "sjors", "value": 0.1 }
]
```

- `by` is who applied it: `name@version` for agents, a name for humans. Humans tag and score too.
- `value` is always **0–1; higher = more of what the tag is named** (`risk`, `noise`, not `quality`). `factors` (also 0–1) show how a value came about and need a `value`.
- Several actors may apply the same tag to the same item; one actor applies a tag once.
- Core tags without namespace: `assumption`, `untested`, `attention`, `risk`, `confidence`, `noise`. Agents namespace their own (`security/…`, `perf/…`).
- Values are **raw**. Calibration, weighting and combining happen in the consumer, per `by`.

## Definitions

Snapshots, added by whoever first uses a tag. Its own skill stays the source; nothing here points outside the review.

```json
"definitions": { "tags": [
  { "id": "security/input-validation", "description": "Untrusted input is used without checking it",
    "defined_by": "security-review@1.2",
    "bands": [ { "min": 0.0, "max": 0.3, "meaning": "No reachable untrusted input" },
               { "min": 0.3, "max": 0.7, "meaning": "Reachable after login" },
               { "min": 0.7, "max": 1.0, "meaning": "Exploitable without login" } ] }
] }
```

- One definition per tag id: same id, same meaning, same scale in a review. Later writers reuse it, never redefine it.
- `bands` (optional) explain values: sorted, non-overlapping, `min` inclusive, `max` exclusive (last band includes 1.0). A reader finds the band from `value`.
- A tag without definition is allowed; readers just show the id.

## Openness

- Fields starting with `x_` are tool-specific. Readers ignore them and keep them when writing back.
- Any other unknown field is an error (catches typos).
- Unknown `kind` and tag ids are allowed: show them, keep them, don't act on them.

## Events

An event is `{ "eid", "type", "at", "actor", …payload }`. `eid` is unique per review (`<actor>-<random>` works), `at` is ISO 8601 in its RFC 3339 form (date, time and offset: `2026-12-18T10:05:40+01:00`), `actor` is an [author](#author). The view keeps time strings exactly as written.

| `type` | Payload | Effect in the view |
|---|---|---|
| `diff` | `diff` | Sets `diff`; a later one replaces it (new `head` after a push) |
| `define_tag` | `tag` (a definition) | Adds it, `defined_by` defaulting to the actor's name; first definition of an id wins, later ones are ignored |
| `review` | `review` (no author/time) | Adds a review; `author` = actor, `submitted_at` = at |
| `comment` | `comment` (no author/time) | Adds a comment; `author` = actor, `timestamp` = at |
| `tag` | `target`, `tag` | Adds a tag to `diff`, `review:<id>` or `comment:<id>`; same `id` + `by` again replaces it |
| `status` | `comment`, `status`, `status_reason?` | Sets status and reason on a thread root; without `status_reason`, an earlier reason is removed |
| `anchor` | `comment`, `anchor` | Replaces all location fields of a thread root (`path`, `side`, `line`, `start_side`, `start_line`, `selected_text`): re-anchoring |
| `applied` | `comment`, `applied_in` | Records the commit where a change was made |

- **Comments are immutable.** Corrections are replies; state changes are `status`, `anchor`, `applied`, `tag`.
- **Append only.** Events are never edited or removed.

### Folding

To build the view, an implementation MUST:

1. Collect events from all sources, drop exact duplicates by `eid`, and reject an `eid` reused for a different event (`eid-reused`). Two events are the same when they are equal as JSON values; key order and whitespace don't count.
2. Order events by `at`, as a point in time (not as text: offsets may differ); ties keep source order.
3. Apply them in that order as in the table above. An event whose target is not in the view yet is **deferred** and applied right after its target: a `tag`, `status`, `anchor` or `applied` on a comment or review that doesn't exist yet, or a `comment` whose `reply_to` or `review_id` doesn't exist yet. Deferred events keep their relative order. A `status` or `anchor` on a reply is an error (`status-on-reply`, `anchor-on-reply`). `x_` fields inside a payload go into the view with it; `x_` fields on the event itself stay in the log.
4. Validate the result as a [view](#validation). An event still deferred when folding ends is an error (`target-never-appeared`): its target never appeared. A source with no `diff` event has no view yet.

Deferring is needed because `at` comes from the writer's clock, and clocks on different machines differ: a reply or status change from a machine whose clock runs behind can carry an earlier `at` than the comment it is about.

### Transport

The format doesn't prescribe one. Two expected options:

- **A file:** one event per line, `*.review.jsonl`, with the view as `*.review.json`. Writers append whole lines and MUST NOT interleave (e.g. use a lock).
- **A message bus:** each event is one message, one stream or topic per review. `eid` makes redelivery harmless.

Merging sources (fragments from parallel agents, copies from several machines) is just folding them together.

## Validation

Every error and warning has a stable code, written next to its rule. An implementation reports these codes, so the cases in `examples/invalid/` and `examples/valid/` can be run against any implementation. An error makes a view or a log invalid; a warning doesn't. What this version leaves open is in `OPEN-POINTS.md`.

### View

Errors:

| Code | Rule |
|---|---|
| `view-schema` | Does not match the view schema (including unknown non-`x_` fields) |
| `duplicate-review-id` | Duplicate review id |
| `duplicate-comment-id` | Duplicate comment id |
| `reply-to-missing` | `reply_to` points to nothing |
| `review-id-missing` | `review_id` points to nothing |
| `reply-to-cycle` | `reply_to` forms a cycle |
| `root-only-field-on-reply` | A "root only" field on a reply |
| `start-line-after-line` | `start_line` greater than `line` when both are on the same side |
| `suggestion-without-line` | A `suggestion` in a thread whose root has no `line` |
| `tag-defined-twice` | A tag id defined twice |
| `band-min-not-below-max` | A band with `min` ≥ `max` |
| `bands-unsorted` | Bands that are unsorted |
| `bands-overlap` | Bands that overlap |
| `tag-applied-twice` | The same tag id applied twice by the same `by` on one item |

Warnings:

| Code | Rule |
|---|---|
| `stale-review` | Stale review |
| `wontfix-without-reason` | `wontfix` without `status_reason` |
| `band-gap` | A gap between two consecutive bands |
| `tag-undefined` | A tag without definition |
| `tag-not-namespaced-or-core` | A tag that is neither namespaced nor core |

Against a unified diff, for every root that has a `path` and isn't `orphaned`: the path MUST be in the diff (`path-not-in-diff`), and `side` + `line` (`line-not-in-hunk`) and `start_side` + `start_line` (`start-line-not-in-hunk`) MUST be a line in one of its hunks. All three are errors. Context lines count on both sides. An empty line inside a hunk is an empty context line (tools strip the single space).

### Events

- Every event MUST match the event schema (`event-schema`). In a file, a line that is not JSON is an error too (`invalid-json`).
- Folding reports `eid-reused`, `status-on-reply`, `anchor-on-reply` and `target-never-appeared`, see [Folding](#folding).
- A writer MUST refuse an event that would make the folded view invalid: a duplicate comment or review id (`duplicate-comment-id`, `duplicate-review-id`), a different redefinition of a tag (`tag-redefined`), a target or comment that doesn't exist (`target-missing`), or `status` / `anchor` on a reply (`status-on-reply`, `anchor-on-reply`). Any other view error an event would cause refuses with that error's code. A writer MUST also refuse an event that does not match the event schema (`event-schema`) or that reuses an `eid` for a different event (`eid-reused`). A writer doesn't defer: deferring is for folding sources whose clocks differ, and what a writer appends must already have its target in the log.
- A source with no `diff` event yet is incomplete, not invalid.

## GitHub mapping

| This format | GitHub |
|---|---|
| Review, verdict | PR review; `APPROVE` → `APPROVE`, `REJECT` → `REQUEST_CHANGES`, `COMMENT` → `COMMENT`; `head` → `commit_id` (omitted for `WORKTREE`) |
| Root comment with `line` and a `review_id` | Inline review comment (`path`, `line`, `side`, `start_line`, `start_side`) |
| Root comment without `line` | A line in the review body |
| Reply | Reply to the inline comment (`in_reply_to`), posted after the review exists |
| `kind`, `blocking` | Conventional Comments prefix: `**issue (blocking):** …` |
| `suggestion` | A ```` ```suggestion ```` block |
| Tags | A small line `<sub>tag 0.55: reason · tag</sub>`; the reason only when the tag has one |
| Everything GitHub lacks (`id`, `kind`, `blocking`, `to`, `tags`, `status`, `status_reason`, `applied_in`, author) | A hidden `<!-- open-review-format: {…} -->` block at the end of the body |

Threads that belong to no review (e.g. a coding agent's attention notes) stay local unless put in a review.

The mapping goes one way: an exporter posts, it never reads GitHub back into a log. What the table leaves open:

- **Which reviews.** A review is posted only when its `head` is the diff's head. A stale review isn't posted: its lines may no longer exist.
- **Threads without a review.** An exporter MAY post the open ones as one `COMMENT` review of its own, with the diff's tags in its body. They never join someone else's review.
- **Where a comment goes.** Inline only when the pull request's diff has its line, and for a range its start line in the same hunk: GitHub refuses a range across hunks. Otherwise a line in the review body, with its path and line. An `orphaned` thread is such a line too.
- **Replies are flat on GitHub.** A reply to a reply is posted as a reply to the root's comment; the hidden block keeps its real `reply_to`.
- **Closed threads** (`resolved`, `wontfix`) aren't posted; the body says how many there were. GitHub's own "resolved" isn't set.
- **A refused verdict.** GitHub refuses `APPROVE` and `REQUEST_CHANGES` from the pull request's author. The exporter then posts `COMMENT` and writes the verdict as the first line of the body.
- **Who wrote it.** One GitHub user posts for every author, so each review and comment body starts with its author: name, type, and model if any.
- **Posting twice** MUST NOT duplicate. The hidden block of a review holds its `id` and `head`, that of a comment its `id`; the exporter's own review has no `id` and holds its `head` and the ids of its threads. An exporter reads what the pull request already has and posts only what is missing.
