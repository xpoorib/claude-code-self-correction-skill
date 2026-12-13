# CLAUDE.md — Self-Correction Memory

This project uses a self-correction skill. When the user points out a mistake or
explains the correct approach:

1. Acknowledge the correction briefly.
2. Identify the general principle behind it, not just the specific instance.
3. Write a concise lesson in this format:

   ## Lesson: <short title>
   - Context: <what task or situation triggered the mistake>
   - Mistake: <what went wrong>
   - Correct behavior: <what to do instead>
   - Trigger: <when this lesson should apply in the future>

4. Save the lesson under "Lessons" below in this file (create the section if missing).
5. Before starting similar work, review relevant lessons and follow them.
6. If a new correction conflicts with an older lesson, update the older lesson
   instead of keeping both.

Guidelines:

- Keep each lesson short and actionable.
- Prefer general rules over one-off fixes.
- Do not store secrets, credentials, or sensitive user data.
- Do not create lessons from vague feedback; ask for clarification when the
  correction is unclear.
- When applying a lesson, mention it only if it affects the user's decision.

Goal: every correction should make future work more accurate without bloating context.

## Lessons

(None yet.)
