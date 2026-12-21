# Open Review Format for Git

An open specification for reviewing code together with AI agents: coding agents, review agents and humans leave comments, threads, verdicts, tags and scores on one diff.

- **Events + view.** Participants only add events; folding them gives the current state. Parallel agents never overwrite each other, and events from several places merge by folding them together. Works over a file or a message bus.
- **Results only, self-contained.** No references to skills or prompts.
- **Open.** Tags carry optional scores; new tags need no format change; `x_` fields for tools.
- **Familiar.** Comment kinds are [Conventional Comments](https://conventionalcomments.org) labels; reviews and threads map onto GitHub PR reviews.

| Path | What |
|---|---|
| `SPEC.md` | The specification |
| `CHANGES.md` | What changed in the 0.1 draft, newest first |
| `schema/open-review-format-0.1.schema.json` | JSON Schema of the view |
| `schema/open-review-format-events-0.1.schema.json` | JSON Schema of one event |
| `examples/` | `minimal`, `full`, `rework` and `graded`, each as events (`.jsonl`) and the view they fold into (`.json`), plus the diff they refer to. `rework` continues `full` after a new push: re-anchoring, applied changes, resolved and `wontfix` threads, tags of an earlier head, and events from a machine whose clock runs behind. `graded` is a diff of four files with a `risk` grade per hunk as annotations, the tag's bands, one hunk nobody graded, and a review next to them |
| `examples/invalid/` | Cases with an error: what must be refused or reported, at least one per error code, each with the codes it expects and, for a log, the view it still folds into. See [Cases](#cases) |
| `examples/valid/` | Cases without an error, for what the four examples don't exercise: the view a log folds into, what a writer accepts, what a reader derives, and one per warning code |

This repository contains the specification only. Tooling (folding, validation, appending, GitHub export) is meant to live in a separate implementation, such as an MCP service.

## Cases

`examples/invalid/` and `examples/valid/` are one set of cases for every implementation: what it must refuse, what it must report, what a log folds into and what a reader derives from a view. A case is a few files with the same name:

| File | What |
|---|---|
| `<name>.case.json` | What kind of case it is and what must come out |
| `<name>.review.jsonl` | A log: the input of `fold` and `append` |
| `<name>.2.review.jsonl`, `<name>.3.review.jsonl` | More sources of a `fold`: all of them are folded together, and the view is the same in whatever order they are handed in |
| `<name>.event.json` | The one event a writer is asked to append (`append`) |
| `<name>.review.json` | A view: the input of `view`, `anchors` and `read`, and for a `fold` the view the log folds into |
| `<name>.diff` | A unified diff (`anchors`) |
| `<name>.read.json` | What a reader derives from the view (`read`) |

`<name>.case.json` holds:

| Field | Meaning |
|---|---|
| `case` | `fold`: read the sources, fold them, report. `append`: a writer is asked to append the event to the log. `view`: validate the view. `anchors`: check the view's anchors against the diff. `read`: derive the states of the view |
| `about` | One sentence on what the case shows |
| `expect` | The findings that must be reported, one `{ "code", "severity" }` per finding, with `severity` `error` or `warning`; for `append`, those of the refusal. `[]` = nothing |
| `refused` | `append` only: `true` = the writer refuses and the log stays as it is; `false` = it accepts |
| `written` | `append` only, with `refused: false`: `false` = the writer accepts and writes nothing, because the log holds the event already. Absent = the event becomes the last line of the log |
| `view` | `fold` only: `true` = the sources fold into `<name>.review.json`; `false` = there is no view yet |

An implementation passes a case when:

- it reports exactly the findings in `expect`: every code as often as it is listed, and no other. In which order, where and in which words is not compared;
- for `append`, it refuses, writes or leaves the log as `refused` and `written` say;
- for a `fold` with `view`, its view is `<name>.review.json` byte for byte, or there is none;
- for a `read`, what it derives equals `<name>.read.json` as a JSON value.

`<name>.read.json` holds `reviews` (`id`, `stale`, `superseded`), `roots` (`id`, `is` `thread` with `open`, or `is` `annotation` with `current`) and `tags` (`on` as a target, `id`, `by`, `stale`, and `band`: the band's `meaning` or `null`), each in the view's order: the tags of the diff, then of the reviews, then of the comments.

`invalid/` holds the cases with an error: at least one of `expect` is an error, and an `append` is refused. A `fold` there still has a view, that of the events that were applied. `valid/` holds the rest: no error, an `append` is accepted, and a warning is listed like any code. Most cases break one rule; `several-findings` and `errors-do-not-stop-the-fold` break more. The view of an `anchors` or `read` case has no errors.

The cases hold only what `SPEC.md` says, and every code in it has at least one. The views are written from the spec's rules in the form it fixes, like those of the four examples.

Status: 0.1 is a draft until it is tagged. Until then it changes without a new version number; [`CHANGES.md`](CHANGES.md) says how.

Prior art this borrows from: GitHub review API, Warp's `review.json`, MRSF (anchoring, `x_` fields), CodeReview.json (append-only log + view), Conventional Comments (kinds), SARIF (definitions next to results).

## License

Apache License 2.0, see [LICENSE](LICENSE). Copyright 2026 Sjors Engels.
