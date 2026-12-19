# Open points in 0.1

What `SPEC.md` leaves open: more than one answer is sensible, and the answer changes what an implementation does. None of these has a case in `examples/invalid/` or `examples/valid/`, so two implementations may differ here and both pass. Each point gives the options and what the reference implementation (flock-factory-tools, crate `orf`) does today. Closing a point means: a sentence in `SPEC.md`, and a case.

## Folding

1. **After an error.** Does a log with an error still have a view? Options: no view; the view of the events that could be applied. Today: the fold returns that view next to its errors; the command-line tools refuse to use it, except the review page, which shows it with its errors; and a writer refuses every further append. The log is append-only, so one bad event (two machines both adding comment `c1`) freezes it for good: there is no repair event.
2. **Which event keeps a reused `eid`.** Options: the first in source order; the first by `at`; neither. Today: the first in source order; the later one is ignored and reported.
3. **Source order across sources.** "Ties keep source order" and point 2 depend on the order in which sources are collected, which nothing defines. Options: the caller's order; a rule (by source name, by first `at`). Today: the events are folded in the order they are handed in; the tools read one log at a time.
4. **Number equality.** Is `0` the same as `0.0` in "equal as JSON values"? Options: compare by value; compare as written. Today: by value (`0`, `0.0` and `0e0` are equal; two integers compare exactly).
5. **Order among deferred events** when a released event has events waiting for it too. Options: depth-first (what waits for the released event goes before its later siblings); breadth-first. Today: depth-first; a comment that then waits for a second target keeps its place among those waiting.
6. **Where a replaced tag goes.** Options: the place of the tag it replaces; the end of the list. Today: its place.
7. **Null or absent.** Only `reply_to` says `null` = absent. Open for `review_id`, `status_reason` and `applied_in`, which may be `null` too: is a `null` root-only field on a reply an error; does `status_reason: null` in a `status` event remove the reason or store `null`; is a `null`, empty or blank reason a reason for `wontfix`. Today: `null` counts as absent in all three; a blank reason is no reason; a `null` in a comment's payload is kept in the view as written.
8. **`defined_by` for an actor with a `version`.** "The actor's name": `name`, or `name@version` as in a tag's `by`? Today: `name`.
9. **Tags on the diff and a new head.** A later `diff` event replaces `diff` only, so a `risk` given to the old head describes the new one; reviews have staleness, tags don't. Options: keep; drop; mark stale. Today: keep (as the `rework` example shows). A `tag` on `diff` with an earlier `at` than the first `diff` event is applied as well.
10. **`x_` fields of an `anchor` event.** Options: they go onto the comment; they stay in the log. Today: onto the comment; the comment's other `x_` fields stay.
11. **The view as bytes.** Key order, indentation and how numbers are written are not fixed, so two correct views can differ as text. Options: leave it (compare views as JSON values); fix one form. Today: a fixed form: `format`, `version`, `diff`, `definitions`, `reviews`, `tags`, `comments`; a comment as `id`, `author`, `timestamp`, then the event's keys in their order; a review as `id`, `author`, the event's keys, `submitted_at`; empty sections left out except `comments`; two-space indentation, one trailing newline; numbers written anew (`0.50` becomes `0.5`), strings as they were. The example views are this output.
12. **Lines of a log file that are no event.** Options for a blank line: skip; error. Options for a line that is JSON but not an object: `invalid-json`; `event-schema`. Today: a blank line is skipped; a JSON line that is not an object is `invalid-json`.

## Validation

13. **More than one finding.** Which codes are reported when input breaks several rules, and how often one code is reported, is not fixed; the cases break one rule each. Today: a view that fails the schema is not checked further; `tag-undefined` and `tag-not-namespaced-or-core` are reported once per tag id; a cycle once; a duplicate id at each later occurrence; a path that is not in the diff without its lines.
14. **Bands and the ends of the scale.** Must bands cover 0 to 1? What is the band of a value outside every band, and does "the last band includes 1.0" hold when it ends below 1.0? Today: open ends are fine and give no warning; the last band includes its own `max`.
15. **Which diff, and `selected_text`.** Anchors must be in a hunk, but the diff is not in the log and its hunks depend on context size and algorithm. `selected_text` is "exact text at the anchor", while the examples hold parts of lines; nothing says how to match it, on which side, or who re-anchors. Today: anchors are checked against whatever diff is given; `selected_text` is never checked; re-anchoring is not implemented. How to read a unified diff (quoted paths, binary files, `\ No newline at end of file`) is left to the implementation.

## Writing

16. **Closing a blocking thread.** The spec calls it consumer policy, with a SHOULD. Options: keep it policy; make it a writer rule. Today: a writer rule with the code `close-not-allowed`: an actor of type `agent` whose name is not the root author's may not set `resolved` or `wontfix` on a root with `blocking: true`. Humans may; `open` and `orphaned` are free; versions are not compared; the actor's type is what the event says.
17. **The same event appended again** (same `eid`, equal event). Options: refuse; write it again (folding drops it); accept and write nothing. Today: accept and write nothing.
18. **What makes a redefinition different.** Options for a definition that leaves out `defined_by`, from another actor: different (the default would differ); the same. Today: the same; `defined_by` is compared only when the new event states it, and any other difference (an added `x_` field, added bands) refuses.
19. **A log without a `diff` event.** It has no view, so can an event make that view invalid? Options: check as if a diff were there; accept until the first `diff`. Today: checked as if a diff were there, so a duplicate id is refused at once and cannot block the first `diff` later.
20. **`by` and the actor.** Nothing ties a tag's `by` to the event's actor, and `by` cannot hold a space while a name can. Options: `by` MUST be the actor (`name` or `name@version`); leave it free. Today: not checked.

## Not decided by the format

No option was chosen here, in the spec or in the reference implementation:

- A review of `WORKTREE` can never become stale; a review can be written for a head that is not the diff's head and is then stale from the start.
- Reviews never replace each other: which of two reviews by one author on one head counts?
- A tag cannot be removed, only replaced.
- The first definition wins by `at`, so merging in another source can change a review's definition afterwards.
- Core tags have a name, but no meaning in the spec; every review defines them again.
- A comment can start with a `status`; anyone may set `orphaned` or reopen a thread.
- `applied_in` when the head is `WORKTREE`.
- The GitHub mapping has no cases in the shared set.
