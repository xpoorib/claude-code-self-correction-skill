# CLAUDE.md — Self-Correction Memory

All project documents and responses are written in English.

## Purpose

This project runs a self-correction skill: every correction the user makes is
captured as a concise, reusable lesson, stored below, and applied to future
work — so mistakes are not repeated and context stays lean.

## Workflow

When the user points out a mistake or explains the correct approach:

1. **Acknowledge** the correction briefly — no over-apologizing.
2. **Generalize** — identify the principle behind the specific instance.
3. **Write a lesson** using the format below.
4. **Save it** under [Lessons](#lessons) in this file.
5. **Review** relevant lessons before starting similar work and follow them.
6. **Reconcile** — if a new correction conflicts with an older lesson, update
   the older lesson instead of keeping both.

## Lesson format

```markdown
## Lesson: <short title>
- Context: <what task or situation triggered the mistake>
- Mistake: <what went wrong>
- Correct behavior: <what to do instead>
- Trigger: <when this lesson should apply in the future>
```

Example:

```markdown
## Lesson: Keep all deliverables in English
- Context: User requested repo documentation in Persian.
- Mistake: Non-English text appeared in project files.
- Correct behavior: Write all documents, commits, and PR text in English.
- Trigger: Whenever creating or updating any text in this repository.
```

## Guidelines

- Keep each lesson short and actionable — one principle per lesson.
- Prefer general rules over one-off fixes.
- Do not store secrets, credentials, or sensitive user data.
- Do not create lessons from vague feedback; ask for clarification when the
  correction is unclear.
- When applying a lesson, mention it only if it affects the user's decision.
- Prune stale lessons during updates; the file should never bloat.

**Goal:** every correction makes future work more accurate without bloating context.

## Lessons

### Lesson: Keep all deliverables in English
- Context: User asked for better quality work with all texts in English.
- Mistake: Risk of mixing languages or delivering under-polished text.
- Correct behavior: Write every file, commit message, PR title/body, and reply
  in English; hold output to a high quality bar (clear structure, complete
  coverage, no placeholder content).
- Trigger: Whenever producing any text for this repository or the user.
