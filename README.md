# http-spec-agent

A command-line research agent that answers questions about HTTP by locating and
reading the relevant RFC section, and cites what it used.

When the specification does not answer the question, it says so instead of
producing a plausible answer.

## Scope

Four documents, and nothing else:

| RFC | Covers |
| --- | --- |
| 9110 | HTTP semantics — methods, status codes, headers |
| 9111 | HTTP caching |
| 6265 | Cookies |
| 7519 | JSON Web Tokens |

The agent searches for sources itself rather than reading from a fixed index.
Finding the authoritative section is part of the task being measured.

## How this is evaluated

`eval/questions.md` holds 20 questions written before the agent existed. Each
has an expected answer, an RFC section, and the quoted sentence it comes from.
Five have no answer in these documents; the expected result for those is a
refusal.

Three measurements:

- **Accuracy** — answers matching the expected answer, out of 20
- **Citation validity** — cited sections that actually contain the answer
- **Refusal** — correct refusals out of the 5 unanswerable questions

## Results

Not yet measured. Numbers appear here once the baseline runs, and are updated
at each stage, with the earlier figures kept for comparison.

## Status

Phase 0 — setup.
