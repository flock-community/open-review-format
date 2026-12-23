# Changes

0.1 is a draft until it is tagged; until then it changes without a new version number. Newest first.

## The points 0.1 left to its implementations

The earlier draft listed twenty points it did not decide, and a few more it did not touch. Each is now a rule in `SPEC.md` with a case, or a decision under "Left out on purpose". What changed for a log, a view or an implementation:

**Events**

- A tag's `by` MUST be the id of the event's actor: `name`, or `name@version` for an actor with a version (`by-not-actor`).
- An actor's `name` and `version` have no white space and no `@`.
- New event `untag`: removes a tag by `id` and `by`.
- `selected_text` needs a `line`.
- A time has no second 60, the leap second: libraries differ on where it is allowed and how it is ordered.
- A JSON line that is not an object is `event-schema`; blank lines are skipped, that of a Windows line end too. A byte that is not UTF-8, half of a surrogate pair, a number with an exponent beyond 308, or nesting deeper than 64 levels makes a line `invalid-json`; a view may be nested 67 levels deep.

**Folding**

- The fold is total. An event that would give the view an error is not applied and is reported; the view is that of the other events and has no errors. A `define_tag` with another meaning for a defined id is such an event (`tag-redefined`), in a fold as for a writer, and it is reported as that alone.
- Sources are taken in the order of their eids, so the result does not depend on the order they are handed in. A reused `eid` keeps the event with the earliest `at`.
- Every event but a `diff` waits for the first `diff` event.
- Deferred events are released depth first.
- Numbers are equal by value, compared exactly.
- `defined_by` defaults to the actor's id, version included.
- What makes a definition different is its `description` and `bands`; `defined_by` does not count.
- `null` reads as absent for all four fields that allow it.
- `x_` fields of an `anchor` event go onto the comment.

**The view**

- Every tag has a `head`: the diff version it was given to. The fold fills it in. A tag of another head is stale.
- One form as text: key order, indentation, escapes, and one way to write a number (no exponent, no trailing zeros). Cases compare views byte for byte.
- Annotations: a root comment with an empty `body` and no `kind` holds tags for its location and is not a thread (`thread-field-on-annotation`, `reply-to-annotation`).
- An `orphaned` thread is open.
- Superseded reviews: the last review of an author is the current one.
- Uncommitted work: `WORKTREE`, then `WORKTREE:<label>` per state; `applied_in` may hold either.
- Core tags have a meaning each; `unexamined` is new.
- Bands need not cover 0 to 1; the last band includes its own `max`.

**Anchors**

- A line may be any line of the file. `line-not-in-hunk` and `start-line-not-in-hunk` are gone; `line-not-in-file` reports a line the diff shows the file does not have.
- `selected_text` is part of the text of the anchored lines (`selected-text-mismatch`).
- Closed and orphaned threads and annotations of an earlier head are not checked.
- The rules for reading the diff and the method for re-anchoring are in the spec. A copied file without `---` and `+++` lines takes its path from its `copy to` line.

**Writing**

- `close-not-allowed` is a rule of the format.
- The same event again is accepted and writes nothing.
- A log starts with its `diff` event: anything else on a log without one is `target-missing`.
- An `untag` that would remove nothing is `target-missing`.
- A log that holds events no fold applies can still be appended to.

**Validation and cases**

- Every broken rule is reported once per offending item; the tables say what the item is. Cases list one entry per finding.
- New case kind `read`; `fold` cases with several sources; `fold` cases in `invalid/` carry the view they still fold into; `written` for an `append` that writes nothing.

**Examples whose bytes changed**

- `full.review.jsonl`: its three agents have a `version`, as `by` must be the actor's id. It is again the first fourteen lines of `rework.review.jsonl`.
- `graded.review.jsonl`: the grades `g2` and `g3` have an empty `body` and are annotations; their questions moved into the `risk` tag's `reason`.
- `full.review.json`, `rework.review.json`, `graded.review.json`: every tag has a `head`, and the band ends `0.0` and `1.0` are written `0` and `1`.
