# claude-code-self-correction-skill

A self-correction skill for Claude Code: corrections from the user are captured
as concise, reusable lessons and stored in [CLAUDE.md](CLAUDE.md), then applied
to future work.

## How it works

1. The user points out a mistake or explains the correct approach.
2. The correction is generalized into a principle — not just a one-off fix.
3. A short lesson is written and appended to the **Lessons** section of
   [`CLAUDE.md`](CLAUDE.md).
4. Before similar work, the relevant lessons are reviewed and followed.
5. If a new correction conflicts with an older lesson, the older lesson is
   updated rather than duplicated.

## Lesson format

```markdown
## Lesson: <short title>
- Context: <what task or situation triggered the mistake>
- Mistake: <what went wrong>
- Correct behavior: <what to do instead>
- Trigger: <when this lesson should apply in the future>
```

## Design principles

- **Short and actionable** — one principle per lesson, no essays.
- **General over specific** — rules that transfer, not incident reports.
- **No sensitive data** — never store secrets, credentials, or user data.
- **No vague lessons** — unclear corrections get clarified first.
- **Lean context** — stale lessons are pruned; the file never bloats.

## Repository layout

| File | Purpose |
| --- | --- |
| [`CLAUDE.md`](CLAUDE.md) | Memory file: skill workflow, guidelines, and accumulated lessons |
| [`README.md`](README.md) | This overview |
