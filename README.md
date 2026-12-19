# Open Review Format for Git

An open specification for reviewing code together with AI agents: coding agents, review agents and humans leave comments, threads, verdicts, tags and scores on one diff.

- **Events + view.** Participants only add events; folding them gives the current state. Parallel agents never overwrite each other, and events from several places merge by folding them together. Works over a file or a message bus.
- **Results only, self-contained.** No references to skills or prompts.
- **Open.** Tags carry optional scores; new tags need no format change; `x_` fields for tools.
- **Familiar.** Comment kinds are [Conventional Comments](https://conventionalcomments.org) labels; reviews and threads map onto GitHub PR reviews.

| Path | What |
|---|---|
| `SPEC.md` | The specification |
| `schema/open-review-format-0.1.schema.json` | JSON Schema of the view |
| `schema/open-review-format-events-0.1.schema.json` | JSON Schema of one event |
| `examples/` | `minimal`, `full`, `rework` and `graded`, each as events (`.jsonl`) and the view they fold into (`.json`), plus the diff they refer to. `rework` continues `full` after a new push: re-anchoring, applied changes, resolved and `wontfix` threads, and events from a machine whose clock runs behind. `graded` is a diff of four files with a `risk` grade per hunk as tag-only comments, the tag's bands, one hunk nobody graded, and a review next to them |
| `examples/invalid/` | Cases that MUST be refused or reported: at least one per error code, each with the codes it expects. See [Cases](#cases) |
| `examples/valid/` | Small valid cases for what the four examples don't exercise, each with the view it folds into, and one per warning code |
| `OPEN-POINTS.md` | What 0.1 leaves open, with the options and what the reference implementation does today |

This repository contains the specification only. Tooling (folding, validation, appending, GitHub export) is meant to live in a separate implementation, such as an MCP service.

## Cases

`examples/invalid/` and `examples/valid/` are one set of cases for every implementation: what it must refuse, what it must report, and what a log folds into. A case is a few files with the same name:

| File | What |
|---|---|
| `<name>.case.json` | What kind of case it is and what must come out |
| `<name>.review.jsonl` | A log: the input of `fold` and `append` |
| `<name>.event.json` | The one event a writer is asked to append (`append`) |
| `<name>.review.json` | A view: the input of `view` and `anchors`, and for a `fold` in `valid/` the view the log folds into |
| `<name>.diff` | A unified diff (`anchors`) |

`<name>.case.json` holds:

| Field | Meaning |
|---|---|
| `case` | `fold`: read the log, fold it, validate the result. `append`: a writer is asked to append the event to the log. `view`: validate the view. `anchors`: check the view's anchors against the diff |
| `about` | One sentence on what the case shows |
| `expect` | The codes that must be reported, as `{ "code", "severity" }` with `severity` `error` or `warning`; for `append`, the codes of the refusal. `[]` = nothing |
| `refused` | `append` only: `true` = the writer refuses and the log stays as it is; `false` = it appends |
| `view` | `fold` in `valid/` only: `true` = the log folds into `<name>.review.json`; `false` = there is no view yet |

An implementation passes a case when:

- it reports exactly the codes in `expect`: each of them at least once and no other. How often, where and in which words is not compared;
- for `append`, it refuses or appends as `refused` says;
- for a `fold` with `view`, its view equals `<name>.review.json` as a JSON value (key order and whitespace don't count), or there is none.

`invalid/` holds the cases with an error: at least one of `expect` is an error, and an `append` is refused. What a fold still gives as a view next to an error is not part of a case. `valid/` holds the rest: no error, an `append` is accepted, and a warning is listed like any code. Every case breaks one rule at most. The log of an `append` case has no errors of its own; the view of an `anchors` case has no errors or warnings.

The cases hold only what `SPEC.md` says. What it leaves open has no case and is listed in [`OPEN-POINTS.md`](OPEN-POINTS.md). The views in `valid/` are the reference implementation's output byte for byte, like those of the four examples.

Status: 0.1 draft.

Prior art this borrows from: GitHub review API, Warp's `review.json`, MRSF (anchoring, `x_` fields), CodeReview.json (append-only log + view), Conventional Comments (kinds), SARIF (definitions next to results).

## License

Apache License 2.0, see [LICENSE](LICENSE). Copyright 2026 Sjors Engels.
