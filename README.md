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

This repository contains the specification only. Tooling (folding, validation, appending, GitHub export) is meant to live in a separate implementation, such as an MCP service.

Status: 0.1 draft.

Prior art this borrows from: GitHub review API, Warp's `review.json`, MRSF (anchoring, `x_` fields), CodeReview.json (append-only log + view), Conventional Comments (kinds), SARIF (definitions next to results).

## License

Apache License 2.0, see [LICENSE](LICENSE). Copyright 2026 Sjors Engels.
