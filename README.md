# german-daily

A Claude Code skill that gives you **one balanced German practice session per run** —
about 20–25 minutes, covering vocabulary, grammar, reading, A2–B1 revision, collocations
and translation-based writing. Reception at B2, production at A2–B1.5.

No audio, no listening, no speaking — written practice only, by design.

> **Status: under construction.** Stage 0 of [BUILD_PLAN.md](./BUILD_PLAN.md) is complete
> (repo skeleton and data guardrails). The skill is not yet functional. The full README —
> install steps, first run, arguments, data locations — lands in Stage 9.

## Your data never lives in this repo

Sessions are logged to `$GERMAN_DAILY_HOME`, or `~/.german-daily/` if that variable is unset.
Nothing personal is written inside this repository, and `.gitignore` blocks it as a backstop.

## Design documents

- [SPEC.md](./SPEC.md) — what the skill does, in detail
- [BUILD_PLAN.md](./BUILD_PLAN.md) — the nine build stages and their acceptance checks

## License

MIT — see [LICENSE](./LICENSE).
