---
name: step
description: Do one numbered step of the current build plan with Talha
argument-hint: [step number]
disable-model-invocation: true
---

Do step $ARGUMENTS of the newest file in `docs/plan/`.

1. Read only that step, plus the files it names. If an earlier step is not ticked, say so and stop.
2. State the goal in one sentence, then list the files you will touch and why. Wait for a yes.
3. For each "You write" item, create the test first. Leave a `TODO(human)` with the signature and one hint. Wait for Talha's version, then review it honestly.
4. Write the rest in small edits. Explain anything new as it appears.
5. Run `npm run check`. If it fails, fix the cause and rerun only what failed.
6. Ask the step's "Explain it back" question. If the answer has a gap, correct it plainly in two or three sentences.
7. Tick the step in the plan. Suggest a commit message, and commit only after a yes.
8. Stop. Remind Talha to run `/clear` before the next step.
