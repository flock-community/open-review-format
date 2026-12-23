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
| `diff` | ✓ | `{ repo?, base, head, ticket?, run? }`. `head` names the version of the change that is under review: a commit SHA, or for uncommitted changes `WORKTREE`, see below. `ticket` is the tracker key of the work (e.g. `PRICE-123`) and `run` the id of the run that produced the change; both are for tracing a review back to its origin |
| `definitions` | | Lookup table for tags |
| `reviews` | | One reviewer's pass over one `head`, with a verdict |
| `comments` | ✓ | Flat list; threads via `reply_to` |
| `tags` | | Tags about the whole diff |

**Uncommitted changes.** Each state of uncommitted work that is reviewed has a head of its own: `WORKTREE` for the first, `WORKTREE:<label>` after it, the label being the writer's (a counter, a digest of the changes). A writer that records changed uncommitted work with a new `diff` event MUST give it a head the log has not used. So what looked at an earlier state is stale like anything else: staleness is always a comparison of two heads.

## Author

`{ name, type: "human" | "agent", role?, model?, version? }`.

- `name` identifies the actor: a login, a handle, an agent's name. It has no white space and no `@`. A tool that wants a display name next to it keeps that in an `x_` field.
- `type`: a person is `human`; every program is `agent`, with a `model` or without one.
- `role` is free text; suggested `coder`, `reviewer`, `scorer`.
- `version` is the agent's own version (its instructions and configuration, not the model). It has no white space and no `@` either. It lets results of two versions of an agent be compared.

An actor's **id** is its `name`, or `name@version` when it has a `version`. Tags (`by`) and definitions (`defined_by`) name an actor by its id. Two authors are the same actor when their `name` is the same; the version tells its runs apart.

## Reviews

| Field | Req | Meaning |
|---|---|---|
| `id`, `author`, `head` | ✓ | `head` = the diff version this review looked at |
| `verdict` | ✓ | `APPROVE` · `REJECT` · `COMMENT` |
| `body`, `submitted_at`, `tags` | | |

Two states are read from the view; neither removes anything from it:

- A review whose `head` differs from `diff.head` is **stale**. A review may be written for a head that is no longer the diff's; it is then stale from the start.
- Of the reviews by one author, the last in the view is that author's current review; the earlier ones are **superseded**.

Merge rules (who must approve, whether a stale approval counts) are consumer policy, not format.

## Comments

| Field | Req | Root only | Meaning |
|---|---|---|---|
| `id`, `author`, `body` | ✓ | | `body` may be `""` |
| `reply_to` | | | Parent comment id; absent = thread root |
| `review_id` | | ✓ | Review that produced this thread |
| `timestamp` | | | ISO 8601, see [Events](#events) |
| `kind` | | | Label, see [Kinds](#kinds) |
| `blocking` | | ✓ | `true` = must be addressed before merge; `false` = optional. Absent = not stated |
| `to` | | | Who should answer, e.g. `coding-agent` |
| `tags` | | | See [Tags](#tags-with-optional-score) |
| `path` | | ✓ | Repo-relative. No path = comment on the whole diff. For a renamed file: the new path, on both sides; for a deleted file: the old path |
| `side`, `line` | | ✓ | `LEFT` (old) / `RIGHT` (new), 1-based. No line = file comment. The line may be any line of the file, also one the diff does not show |
| `start_side`, `start_line` | | ✓ | Multi-line ranges |
| `selected_text` | | ✓ | Part of the text of the anchored lines, see [Anchors](#anchors); needs a `line` |
| `status` | | ✓ | `open` (default) · `resolved` · `wontfix` · `orphaned` |
| `status_reason` | | ✓ | Why, especially for `wontfix` |
| `suggestion` | | | Replacement for exactly the root's lines (GitHub suggestion block) |
| `applied_in` | | | Commit where the change was actually made; `WORKTREE` (or `WORKTREE:<label>`) while it is not committed |

Replies inherit location and status from their root. Comments are immutable and never deleted: `body`, `kind`, `blocking`, `to` and `suggestion` stay what their author wrote.

**`null`** is allowed for `reply_to`, `review_id`, `status_reason` and `applied_in` only, and reads as absent wherever a rule asks whether the field is there: a comment with `reply_to: null` is a root, a `null` root-only field on a reply is no error, a `null` reason is no reason. The view keeps a `null` as its event wrote it.

### Threads and annotations

A root comment is one of two things.

An **annotation** is a root comment with an empty `body` and no `kind`. It says nothing itself: it holds tags for its location, which is its lines, its file, or without a `path` the whole diff. A grade per hunk, a fact about a file and a person's mark on what they read are annotations. An annotation is not a thread:

- it is never open or closed, and carries none of `review_id`, `blocking`, `to`, `status`, `status_reason`, `suggestion`, `applied_in` (`thread-field-on-annotation`);
- it cannot be replied to (`reply-to-annotation`);
- readers don't count it among threads, and exporters list it as a grade.

Anyone may tag an annotation, also one they did not write; who has something to record where no annotation is writes their own. An annotation is **current** when at least one of its tags is not stale (see [Tags](#tags-with-optional-score)). One that isn't says nothing about this head: readers leave it out.

Every other root comment starts a **thread**, a root with an empty `body` and a `kind` included. A thread is **closed** when its `status` is `resolved` or `wontfix`, and **open** otherwise. `orphaned` says the thread lost its place in the diff, not that it was dealt with: an orphaned thread is still open. A comment may be written with a `status`; anyone may set `open` or `orphaned`; who may close is a [writer rule](#writing).

### Re-anchoring

A thread's anchor names lines of one head. After a new head, whoever has both versions of the files (usually the writer of the `diff` event) moves the open threads that have a `line`, and writes the result as `anchor` and `status` events. A fold never moves anything, and closed threads keep the place they had. A tool that re-anchors MUST do it this way, so two tools put a thread in the same place:

1. With `selected_text`: find every place where it occurs in the new text of the file, on the thread's side. Take the one whose first line is nearest to the thread's first line (`start_line`, else `line`); of two equally near, the earlier. The new anchor is the lines that hold it, with the same `selected_text`.
2. Without `selected_text`, or when it occurs nowhere: keep the line numbers when the file still has those lines. The `anchor` event then leaves `selected_text` out, since the text is no longer there.
3. Otherwise, and when the file is no longer in the diff: the thread becomes `orphaned`.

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
  { "id": "assumption", "by": "coding-agent@0.3", "head": "d4e5f6a" },
  { "id": "security/input-validation", "by": "security-review@1.2", "value": 0.55,
    "reason": "Endpoint requires login", "factors": { "exploitability": 0.4, "impact": 0.7 },
    "head": "d4e5f6a" },
  { "id": "noise", "by": "sjors", "value": 0.1, "head": "d4e5f6a" }
]
```

- `by` is the id of the actor that applied it: `name@version` for an actor with a version, `name` for one without. Humans tag and score too. In an event, `by` MUST be the id of the event's actor (`by-not-actor`).
- `value` is always **0–1; higher = more of what the tag is named** (`risk`, `noise`, not `quality`). `factors` (also 0–1) show how a value came about and need a `value`.
- Several actors may apply the same tag to the same item; one actor applies a tag once. A `tag` event with the same `id` + `by` replaces the earlier tag; the same `id` + `by` twice in the `tags` of one comment or review is an error (`tag-applied-twice`). An `untag` event removes a tag.
- Values are **raw**. Calibration, weighting and combining happen in the consumer, per `by`.

**Head.** `head` is the diff version the tag was given to. A writer MAY state it; the fold gives every tag without one the `diff.head` in effect when the tag is applied. A tag whose `head` differs from `diff.head` is **stale**, as a review is; a tag without `head`, as a hand-written view may have, is not. Stale is not wrong, and it is no warning: it says the tag was given at an earlier head.

- On the diff or on an annotation a tag describes code. A reader MUST NOT show or count a stale one as describing the current head: a stale grade is no grade.
- On a thread or a review a tag describes that thread or review, which carries its own status or head. Readers may show it as it is.

**Core tags.** These need no namespace, and mean the same in every review:

| Tag | Meaning |
|---|---|
| `assumption` | The author chose something the request does not say |
| `untested` | No test covers this |
| `attention` | How much a reviewer should look at this |
| `risk` | How carefully a person should read this |
| `confidence` | How sure its author is of what the item says |
| `noise` | How little this added for its reader |
| `unexamined` | Whoever applied it did not look at this; `reason` says why. On the diff: at any of it; on an annotation: at its lines or file |

Agents namespace their own (`security/…`, `perf/…`). Without `unexamined`, silence reads as "nothing found": a reader MUST NOT show a location with a current `unexamined` tag as examined by that tag's `by`.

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

- One definition per tag id: same id, same meaning, same scale in a review. The first one applied stays.
- A definition's meaning is its `description` and its `bands` (each band's `min`, `max` and `meaning`, numbers compared by value). Repeating a definition with the same meaning is reuse, whoever does it and whatever `defined_by` or `x_` fields the repeat carries: it changes nothing. `bands`, when there, has at least one band: an empty list does not match the schema, so leaving `bands` out is the one way to have none. A definition with another meaning for a defined id is refused (`tag-redefined`). When sources that defined a tag differently are folded together, the definition with the earlier `at` stays and the other is reported.
- `defined_by` is the id of the actor that defined it; left out, it is the id of the event's actor.
- `bands` (optional) explain values: listed from low to high, not overlapping, `min` inclusive, `max` exclusive; the last band includes its own `max`. Bands need not cover 0 to 1. The band of a value is the first band that holds it; a value that no band holds has no band, and a reader shows the value alone.
- A tag without definition is allowed; readers just show the id. Core tags are defined in a review like any other: the definition carries the bands, and the log stays readable on its own.

## Openness

- Fields starting with `x_` are tool-specific. Readers ignore them and keep them when writing back.
- Any other unknown field is an error (catches typos).
- Unknown `kind` and tag ids are allowed: show them, keep them, don't act on them.

## Events

An event is `{ "eid", "type", "at", "actor", …payload }`. `eid` is unique per review (`<actor>-<random>` works), `at` is ISO 8601 in its RFC 3339 form (date, time and offset: `2026-12-18T10:05:40+01:00`) and has no second 60: in a leap second a writer writes 59. `actor` is an [author](#author). The view keeps time strings exactly as written.

| `type` | Payload | Effect in the view |
|---|---|---|
| `diff` | `diff` | Sets `diff`; a later one replaces it and nothing else (new `head` after a push). The first event of a log |
| `define_tag` | `tag` (a definition) | Adds it, `defined_by` defaulting to the actor's id; a later one for the same id changes nothing, see [Definitions](#definitions) |
| `review` | `review` (no author/time) | Adds a review; `author` = actor, `submitted_at` = at |
| `comment` | `comment` (no author/time) | Adds a comment; `author` = actor, `timestamp` = at |
| `tag` | `target`, `tag` | Adds a tag to `diff`, `review:<id>` or `comment:<id>`; same `id` + `by` again replaces it, in its place |
| `untag` | `target`, `tag` (`id` and `by` only) | Removes the tag with that `id` and `by` from the target. `by` MUST be the actor's `name`, alone or followed by `@` and any version (`by-not-actor`), so an actor removes its own tags, those of its earlier versions included. Where there is no such tag, nothing happens |
| `status` | `comment`, `status`, `status_reason?` | Sets status and reason on a thread root; without `status_reason`, an earlier reason is removed |
| `anchor` | `comment`, `anchor` | Replaces all location fields of a root (`path`, `side`, `line`, `start_side`, `start_line`, `selected_text`): re-anchoring |
| `applied` | `comment`, `applied_in` | Records the commit where a change was made, on a thread's root or on a reply |

- **Comments are immutable.** Corrections are replies; state changes are `status`, `anchor`, `applied`, `tag`, `untag`.
- **Append only.** Events are never edited or removed. A copy of an event keeps its keys in their order. How a copy spells a number does not matter: numbers are equal by value, and the view writes them in one form.
- **Every tag in the view has a `head`.** The tags a `comment` or `review` event carries get one like the tag of a `tag` event.

### Folding

To build the view, an implementation MUST:

1. **Collect.** Leave out and report every event that is not valid on its own (`invalid-json`, `event-schema`, `by-not-actor`, see [Validation](#events-1)). Take the sources in the order of their eids: two sources are compared event by event, `eid` in byte order, and a source that is the start of another goes first. Go through all events in that order and drop every event that was met before. Two events are the same when they are equal as JSON values: key order and white space don't count, and numbers are equal by value (`0`, `0.0` and `0e0` are one number, `0.5` and `0.50` too). Numbers are compared exactly, not as floating-point numbers: two numbers are equal when their [one form](#the-view-as-text) is the same. An `eid` on events that are not the same is reused: the event with the earliest `at` is kept, in the place where that `eid` was first met; every other is left out and reported (`eid-reused`); when two share the earliest instant, none is kept.
2. **Order** the events by `at`, as a point in time (not as text: offsets may differ, and every digit of a fraction counts). Ties keep the order of step 1.
3. **Apply** them in that order as in the table above. Each event is applied, deferred or refused.
   - **Deferred**: an event whose target is not in the view yet waits for it. Every event but a `diff` waits for the first `diff` event; a `tag`, `untag`, `status`, `anchor` or `applied` waits for its comment or review; a `comment` waits for its `reply_to` and its `review_id`. A deferred event is applied right after the event it waited for. Events that waited for the same event keep their order, and what waited for one of them is applied right after it, before the others (depth first). A comment that names both waits for both, and is then refused: a reply carries no `review_id`.
   - **Refused**: an event is not applied when the view would then have an error of the [view's rules](#view); it is reported with the code of every error it would cause. Two more are refused: a `status` or `anchor` on a reply (`status-on-reply`, `anchor-on-reply`), and a `define_tag` with another meaning for a defined id (`tag-redefined`). These two are judged first and reported alone: such an event would change nothing in the view, so it causes no view error. A refused event changes nothing, and the fold goes on.
   - `x_` fields inside a payload go into the view with it, those of an `anchor` onto its comment; `x_` fields on the event itself stay in the log.
4. **End.** An event that still waits for a comment or review is reported (`target-never-appeared`). A log with no `diff` event has no view yet, and what waits for the diff is not reported: such a log is incomplete, not invalid. Then report the [warnings](#view) of the view.

The fold is total: it always ends, the view is that of the events that were applied, and that view has no errors. What the fold reports says which events were left out. One bad event never makes a review unusable, and nothing has to be repaired before the next event can be added.

The result does not depend on the order in which sources are handed in, and a single source is folded in its own order. An implementation MAY fold as events arrive: applying one more event to what a fold left behind gives the same view as folding again, as long as the event's `eid` is new and its `at` is after that of every event folded before; otherwise it folds again.

Deferring is needed because `at` comes from the writer's clock, and clocks on different machines differ: a reply or status change from a machine whose clock runs behind can carry an earlier `at` than the comment it is about.

### The view as text

A view is written in one form, so two implementations can compare the bytes of their views:

- UTF-8 without a byte order mark. Two spaces per level, one member or item per line, `"key": value`. An empty object is `{}`, an empty array `[]`. One line feed ends the text.
- A string escapes `"` and `\` as `\"` and `\\`, and the characters below U+0020 as `\b`, `\f`, `\n`, `\r`, `\t` or else `\u00xx` in lower case. Every other character is written as itself.
- A time is written as its event wrote it, character for character.
- A number is written in one form, made from the text of its literal without any floating-point step: `-` when the number is below zero; the digits before the point without leading zeros, `0` when there are none; then, only when the fraction is not zero, `.` and the digits of the fraction without trailing zeros. There is no exponent: an exponent in the literal moves the point by that many places first. Zero is `0`, without a sign. So `2.50` is `2.5`, `1.0` is `1`, `1e2` is `100`, `1E-1` is `0.1`, `0.10e1` is `1` and `-0.0` is `0`.
- Top level: `format`, `version`, `diff`, `definitions`, `reviews`, `tags`, `comments`. `definitions`, `reviews` and `tags` are left out when empty; `comments` is always there.
- `diff`, a definition and a tag keep the keys of their event in its order; a `defined_by` or `head` that the fold fills in comes last.
- A review is `id`, `author`, the other keys of its payload in their order, `submitted_at`. A comment is `id`, `author`, `timestamp`, the other keys of its payload in their order. `author` is the event's `actor` as written.
- Definitions, reviews and comments are listed in the order they were applied, tags in the order they were added.
- A later event changes an item in place: a key that is there keeps its place and takes the new value, a new key goes to the end. `tag` adds a `tags` list to an item that has none; `untag` takes the tag out and leaves the item its list, also when it is empty. `status` sets `status`, then `status_reason`. `anchor` removes the six location fields, then sets the keys of the anchor in their order. `applied` sets `applied_in`.
- Two folds of the same events give the same bytes. Where a copy did not keep the key order of an event, their views are still equal as JSON values.

### Writing

A writer appends one event to a log. It MUST check, in this order, and refuse at the first check that fails:

1. The event is valid on its own (`event-schema`, `by-not-actor`).
2. Its `eid` is new. When the log holds the same event already, the writer accepts it and writes nothing; an `eid` the log uses for another event is refused (`eid-reused`).
3. Its target is there (`target-missing`): the log has a `diff` event, for every event but a `diff`; the view of the log has the comment or review of a `tag`, `untag`, `status`, `anchor` or `applied`, and the `reply_to` and `review_id` of a `comment`. An `untag` that removes nothing when the log is folded with it is refused the same way. A writer doesn't wait for a target to arrive: deferring is for folding sources whose clocks differ. A target with a later `at` than the event is in the view all the same.
4. It doesn't close a thread against the close rule below (`close-not-allowed`).
5. Folding the log with the event as its last line reports no error that folding the log alone does not report. Otherwise the event is refused with the codes of those errors.

Warnings never refuse. A log that holds events no fold applies can still be appended to: they are reported at every fold and stand in nobody's way. A writer that has the diff or the files SHOULD also run the [anchor check](#anchors) on a `comment` or `anchor` event and refuse on its errors.

**Who may close a thread.** An actor of type `agent` may set `resolved` or `wontfix` on a thread with `blocking: true` only when it is the thread's author (the same `name`). A human may close any thread; threads that are not blocking, and `open` and `orphaned`, are free to all. So whoever made a change cannot close the findings against it. Identity is what the event says: whoever runs the writer stamps the actor.

### Transport

The format doesn't prescribe one. Two expected options:

- **A file:** one event per line, `*.review.jsonl`, with the view as `*.review.json`. A line ends at a line feed. Lines that are empty or hold only spaces, tabs and carriage returns are skipped. Writers append whole lines and MUST NOT interleave (e.g. use a lock).
- **A message bus:** each event is one message, one stream or topic per review. `eid` makes redelivery harmless.

Merging sources (fragments from parallel agents, copies from several machines) is just folding them together. A fragment starts with a copy of the `diff` event it is about; the fold drops the copy.

## Validation

Every error and warning has a stable code, written next to its rule. An implementation reports these codes, so the cases in `examples/invalid/` and `examples/valid/` can be run against any implementation. Every broken rule is reported, once for each item that breaks it; the tables say what that item is. The order of findings is not fixed. A warning never makes anything invalid.

### View

A hand-written view is checked against these rules, and a fold applies no event that would break one. A view that does not match the schema is reported once (`view-schema`) and not checked further: the other rules assume its shape.

Errors:

| Code | Rule | Reported once per |
|---|---|---|
| `view-schema` | Is not JSON as a log line must be (see [Events](#events-1)), or does not match the view schema (including unknown non-`x_` fields) | view |
| `duplicate-review-id` | Duplicate review id | review after the first with that id |
| `duplicate-comment-id` | Duplicate comment id | comment after the first with that id |
| `reply-to-missing` | `reply_to` points to nothing | comment |
| `review-id-missing` | `review_id` points to nothing | comment |
| `reply-to-cycle` | `reply_to` forms a cycle | cycle |
| `root-only-field-on-reply` | A "root only" field on a reply | field |
| `thread-field-on-annotation` | `review_id`, `blocking`, `to`, `status`, `status_reason`, `suggestion` or `applied_in` on an annotation | field |
| `reply-to-annotation` | `reply_to` points to an annotation | comment |
| `start-line-after-line` | `start_line` greater than `line` when both are on the same side | comment |
| `suggestion-without-line` | A `suggestion` in a thread whose root has no `line` | comment with a suggestion |
| `tag-defined-twice` | A tag id defined twice | definition after the first with that id |
| `band-min-not-below-max` | A band with `min` ≥ `max` | band |
| `bands-unsorted` | A band whose `min` is below the `min` of the band before it | band |
| `bands-overlap` | Bands that overlap: taken by `min` (bands with an equal `min` in the order of the list), a band that starts before the one before it ends | band |
| `tag-applied-twice` | The same tag id applied twice by the same `by` on one item | tag after the first |

Warnings:

| Code | Rule | Reported once per |
|---|---|---|
| `stale-review` | Stale review: a verdict that is about another head | review |
| `wontfix-without-reason` | `wontfix` without a reason: `status_reason` absent, empty, or only spaces, tabs and line breaks | comment |
| `band-gap` | A gap between two consecutive bands, taken by `min` | gap |
| `tag-undefined` | A tag without definition | tag id |
| `tag-not-namespaced-or-core` | A tag that is neither namespaced nor core | tag id |

What a reader derives from a view without a finding:

| State | Of | Rule |
|---|---|---|
| stale | a review, a tag | Its `head` is not `diff.head`; a tag without `head` is not stale |
| superseded | a review | A later review in the view has an author of the same `name` |
| annotation / thread | a root comment | Annotation: empty `body` and no `kind` |
| open | a thread | `status` is not `resolved` and not `wontfix` |
| current | an annotation | It has a tag that is not stale |
| band | a tag with a `value` | The `meaning` of the first band of its definition that holds the value; none when there is no such band |

### Anchors

A checker judges anchors by what it knows of the files. With only a unified diff it knows the lines in the hunks, and the whole file when the diff adds or deletes it; with a checkout it knows every line. Checked are the open threads that are not `orphaned` and the current annotations; a closed thread keeps the place it had when it was closed. For each of those roots that has a `path`:

| Code | Rule | Reported once per |
|---|---|---|
| `path-not-in-diff` | The path is not a file of the diff. Its lines are then not checked | root |
| `line-not-in-file` | `side` + `line`, or `start_side` + `start_line`, is a line the checker knows the file does not have. With only the diff: any line on the old side of an added file or the new side of a deleted one, and a line after the last line of such a file | line |
| `selected-text-mismatch` | The checker knows every anchored line, and `selected_text` is not part of their text | root |

All three are errors. A line the checker does not know is valid: people comment on lines outside the hunks, and an exporter that cannot place such a comment puts it in the body.

The **anchored lines** are `line` alone, or the lines from `start_line` to `line`: on one side, the lines of that side in between; from one side to the other, the lines of one hunk from the first to the last as the diff lists them. A range from one side to the other that is not inside one hunk is not known, so its text is not checked. Their **text** is those lines without the diff's first column and without line ends, joined by a line feed. `selected_text` is any part of that text: a whole line, a few words, the end of one line and the start of the next.

**Reading the diff.** The diff is git's unified format. A file's path is that of its `+++` line, or of its `---` line when the file is deleted, without the `a/` or `b/` prefix; `/dev/null` is no path; a path in quotes is read as git writes it (C escapes, bytes in octal). A file without those two lines takes its path from its `rename to` or `copy to` line, else from its `diff --git` line. A hunk has as many lines as its header counts, so a removed line that starts with `-- ` is not a new file. In a hunk, ` ` is a line of both sides, `-` of the old, `+` of the new; an empty line is an empty line of both sides (tools strip the single space); `\ No newline at end of file` is no line. A binary file and a file that was only renamed have a path and no known lines.

### Events

- A line of a log file that is not JSON is `invalid-json`. So is a line with
  - a byte that is not UTF-8: a reader neither replaces it nor refuses the other lines for it;
  - a `\u` escape that is half of a surrogate pair, whose text cannot be written as UTF-8;
  - a number whose exponent is above 308 or below -308, so that a short line cannot ask for a long view;
  - objects and arrays nested more than 64 levels deep, where the line's own object is level 1, so that every implementation reads the same lines. A view may be nested 67 levels deep: a fold puts what an event holds at most three levels deeper (a tag on a comment).
- A JSON line that is not an object, or an event that does not match the event schema, is `event-schema`. It and `invalid-json` are reported once per line.
- Where an object has a key twice, the last value counts, in the place of the first: what most parsers do. This holds for a view too.
- `by-not-actor`: a tag in a `tag`, `comment` or `review` event whose `by` is not the id of the event's actor, reported once per tag; an `untag` whose `by` is not the actor's `name`, alone or with a version, once per event.
- `invalid-json`, `event-schema` and `by-not-actor` keep an event out of the fold. Folding further reports `eid-reused`, once per event left out, and `tag-redefined`, `status-on-reply`, `anchor-on-reply`, `target-never-appeared` and the view's errors, each for the event that was not applied, see [Folding](#folding).
- A writer reports the same codes, and `target-missing` and `close-not-allowed`, see [Writing](#writing).
- A source with no `diff` event yet is incomplete, not invalid.

## GitHub mapping

| This format | GitHub |
|---|---|
| Review, verdict | PR review; `APPROVE` → `APPROVE`, `REJECT` → `REQUEST_CHANGES`, `COMMENT` → `COMMENT`; `head` → `commit_id` (omitted for a `WORKTREE` head) |
| Thread root with `line` and a `review_id` | Inline review comment (`path`, `line`, `side`, `start_line`, `start_side`) |
| Thread root without `line` | A line in the review body |
| Reply | Reply to the inline comment (`in_reply_to`), posted after the review exists |
| Annotation | A line in the body of the exporter's own review: its location and its tags, as a grade |
| `kind`, `blocking` | Conventional Comments prefix: `**issue (blocking):** …` |
| `suggestion` | A ```` ```suggestion ```` block |
| Tags | A small line `<sub>tag 0.55: reason · tag</sub>`; the reason only when the tag has one |
| Everything GitHub lacks (`id`, `kind`, `blocking`, `to`, `tags`, `status`, `status_reason`, `applied_in`, author) | A hidden `<!-- open-review-format: {…} -->` block at the end of the body |

Threads that belong to no review (e.g. a coding agent's attention notes) stay local unless put in a review.

The mapping goes one way: an exporter posts, it never reads GitHub back into a log. What an exporter does beyond the table:

- **Which reviews.** A review is posted only when its `head` is the diff's head. A stale review isn't posted: its lines may no longer exist. A superseded review of the diff's head is posted like any other, in the view's order, so GitHub's latest is the author's current one.
- **Threads without a review, and annotations.** An exporter MAY post the open threads as one `COMMENT` review of its own, with the diff's tags and the current annotations in its body. They never join someone else's review. Stale tags on the diff and annotations that are not current are not posted.
- **Where a comment goes.** Inline only when the pull request's diff has its line, and for a range its start line in the same hunk: GitHub refuses a range across hunks. Otherwise a line in the review body, with its path and line. An `orphaned` thread is such a line too.
- **Replies are flat on GitHub.** A reply to a reply is posted as a reply to the root's comment; the hidden block keeps its real `reply_to`.
- **Closed threads** (`resolved`, `wontfix`) aren't posted; the body says how many there were. GitHub's own "resolved" isn't set.
- **A refused verdict.** GitHub refuses `APPROVE` and `REQUEST_CHANGES` from the pull request's author. The exporter then posts `COMMENT` and writes the verdict as the first line of the body.
- **Who wrote it.** One GitHub user posts for every author, so each review and comment body starts with its author: name, type, and model if any.
- **Posting twice** MUST NOT duplicate. The hidden block of a review holds its `id` and `head`, that of a comment its `id`; the exporter's own review has no `id` and holds its `head` and the ids of its threads. An exporter reads what the pull request already has and posts only what is missing.

## Left out on purpose

What 0.1 does not have, and what a consumer does instead. Each is a decision, taken to keep the format small until a second user shows the shape of the need.

- **Groups, reading order and links between hunks.** A product that groups hunks, orders them or relates two of them writes that as its own namespaced tags on annotations (`<product>/group/…`), with `x_` fields where a tag cannot hold it. Other readers show the tags and the hunks in the diff's order.
- **Targets for a file or a hunk.** Tags go on the diff, a review or a comment. A fact about lines or a file is a tag on an annotation there.
- **Changing a comment.** `blocking`, `kind` and `body` cannot change. Who disagrees with a finding replies, tags it (`noise`), or closes it with a reason.
- **Findings before the verdict.** A review needs its verdict when it is written, and a comment cannot join a review later. An agent's grades arrive as annotations as soon as each is known; its findings follow its `review` event, one event each.
- **Drafts.** The log holds what was said. A draft lives in the tool that edits it.
- **A patch over several places.** A `suggestion` replaces one range; several places are several threads.
- **Evidence.** A screenshot or a test's output is not in the log. The comment says what was seen; a tool links more through an `x_` field.
- **The diff itself.** The log names the diff by `base` and `head` and does not hold its text, its context size or a digest. Anchors are lines of the files, so they do not depend on how the diff was made.
- **A third actor type.** A deterministic tool is an `agent` without a `model`.
- **Who may do what.** Beyond the close rule, the format has no permissions: an event's actor is what the writer stamped, and whoever runs the writer answers for it.
- **Merge policy and scores.** Who must approve, what a stale or superseded review counts for, and how values of several `by` combine are the consumer's.
- **Cases for the GitHub mapping.** What an exporter posts depends on what the pull request already has; exporters test that themselves.
