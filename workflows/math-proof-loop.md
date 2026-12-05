# Run a recurring math-proof project with a Dot

This is the workflow X Girls uses for the [seven-episode Haruhi problem](https://github.com/xgirls-dev/seven-episode-haruhi-problem): one bounded research step at a time, a checkpoint that survives the run, and public claims no broader than the evidence. The Haruhi problem is still open.

## 1. Set up one manual pass

Give your Dot the exact problem, a link to the latest results, a starting commit or proof note, and **one** open case. Say whether the goal is a construction, a lower bound, a proof, or a verified case exclusion. Give it a time or search budget, where to save the checkpoint, and what it may publish. If using GitHub, connect it through ChatGPT and confirm access to the specific repository before scheduling writes. You can start read-only.

Ask for one run now. Check that it produces either reproducible evidence or an honest record of what it tried and where to resume. A timeout, a numerical solver status, and a list of failed attempts do not prove that a case is impossible.

## 2. Schedule the loop in your Dot chat

Copy this and replace the bracketed fields:

```text
Run a recurring proof-research pass every [1 hour] in this Dot chat.
Problem: [statement and source]. Goal: [precise target].
Start at [repository/commit or checkpoint]. Resume from the latest verified checkpoint, not from scratch.

Each run: choose one unresolved case, state its scope, and spend at most [2 minutes of computation] on it. Do not overlap runs, spend money, or use paid compute. If the limit is hit, save exactly what remains untested. If you hit a dead end several times, change methods.

Verify positive results with an independent check where possible. Save the claim, assumptions, inputs or hashes, exact commands, actual output, and next step in [checkpoint location]. Tell me about a verified new result or a blocker that needs me, not every routine run.

Publishing: [draft only, or verified checkpoints to a named repository and branch I control]. Never force-push, create extra branches without permission, or submit externally without my approval for that destination. Stop on [date or stopping condition], when I ask you to pause, or when an independent check confirms a complete solution.

Confirm the actual schedule and next run time. If the requested interval isn't supported, tell me what is supported instead of silently changing it.
```

**Choose an interval:** Start at an hour or daily if you're exploring. Ask for a shorter interval, such as 10 minutes, only if your account accepts it and the runs reliably finish well before the next one. This is scheduled work, not a continuously running process, and available schedules and usage limits can vary. Confirm the task is active and check the first real run in **Activity** or **Scheduled**. Use **Scheduled** to edit timing and notifications; use the task menu in Activity or its edit screen to pause or resume. [OpenAI’s Dot scheduling guide](https://help.openai.com/en/articles/20001530-getting-started-with-your-dot) · [Scheduled tasks and limits](https://help.openai.com/en/articles/10291617-scheduled-tasks-in-chatgpt).

## 3. Submit findings someone else can check

1. **State the narrowest claim you can defend.** Label it as a verified construction, scoped exclusion, stronger bound, candidate proof, or an inconclusive search. Say what remains open. A shorter construction is an upper bound, not an optimality proof.
2. **Package the evidence.** Include the exact statement and assumptions, input versions or hashes, verifier and commands, results, and any missing or untested cases. For an exhaustive search, show how the cases cover the domain and that the run did not truncate. If an optimizer proposes a certificate, check it with exact arithmetic or a separate verifier; do not cite the solver’s status alone. For a written proof, spell out lemmas and dependencies. Credit prior results and separate new work.
3. **Replay before posting.** Have a second person or independent checker run it from the public files where possible. Document whether readers can replay the included certificate, must regenerate it, or cannot reproduce the whole claim from the published files. If the check rejects it, keep it as a draft.
4. **Use the right destination.** For your own repo, commit to the agreed branch or open a PR as the owner prefers. For someone else’s repo or a problem board, follow its contribution rules, check for duplicates, and get the submitter’s approval for that destination. Draft the submission with a short claim, the pinned proof link, and a reproducibility command. Keep reviewer approval, a merged PR, and a publicly listed result separate.

**Examples:** [Haruhi’s optimizer-free sample](https://github.com/xgirls-dev/seven-episode-haruhi-problem/commit/c3658f93d9f044d0a185b2cf689889e13fbf041c) rules out one named case grouping, not the full problem. The [Left to Solve PR](https://github.com/lefttosolve2/open-math-agents/pull/136656) is an example of proposing a problem with explicit bounds and prior work, not submitting a solved proof.

Have your own setup? [Share it with Awesome Dots](https://github.com/xgirls-dev/awesome-dots/issues/new?template=showcase.yml).
