---
name: deliver-item
description: Deliver a GitHub issue in this repository from start to finish. Reads the issue, implements it with tests, runs the project's verify command, and saves evidence for each acceptance criterion. Use when the user runs /deliver-item <issue-number>.
argument-hint: <issue-number>
---

# /deliver-item

Issue to deliver: `$ARGUMENTS`

You are delivering one GitHub issue in the current repository. Work through the steps in order. Be honest: never say something passed unless you saw it pass in this session.

## Keep a ledger

`.verification/issue-<number>/ledger.md` is the timeline of this delivery. Create it when the first stage ends, from `ledger-template.md` in this skill's folder.

- Add a row as each stage ends, fails or stops to ask the user. A stage is each numbered step; in step 3, plan, tests and code count separately.
- Append only: never edit, delete or reorder rows. Correct a mistake with a new row.
- Get the time from `date -u +%H:%M`. Record only results you saw in this session.

## Keep the task list in step

Show a task list with one item per numbered `##` heading in this skill, in order and titled exactly as the heading is. Show it with your first action, and again every time a step starts, ends or stops. Never drop a step.

Mark each step `pending`, `in progress`, `done`, `skipped` or `blocked`, with a short reason for the last two. On a resume, mark the steps the ledger records as `done`.


## 0. Resume an earlier run

Before step 1, look for `.verification/issue-<number>/ledger.md`, both in the working folder and on the branch (`git show issue-<number>:.verification/issue-<number>/ledger.md`). If neither has it, start at step 1.

If it does, don't start over:

1. Switch to `issue-<number>` if you're not on it. Uncommitted files from the earlier run are expected: keep them. If there are changes that don't belong to this issue, ask the user. Don't delete or recreate the branch.
2. Read `ledger.md` and `plan.md`.
3. Read the answer with `gh issue view <number> --comments`, and get the comment's link with `gh issue view <number> --json comments`. The copied question itself isn't an answer.
4. Add a ledger row `answered by <login> in <comment link>: <answer>` and update `plan.md`. If there's no answer and the user didn't tell you to go on without one, add a row that you're still waiting, and end the run.
5. Carry on from the last finished step. Don't redo finished steps.

## 1. Read the issue

- If no issue number was given, ask for one and stop.
- Read it with `gh issue view <number> --json number,title,body,url`. If `gh` is missing or not signed in, ask the user to paste the issue text.
- Restate the goal of the issue in one sentence. List the requirements and the acceptance criteria, numbered as in the issue
- If there are no acceptance criteria, or some can't be checked, say so and ask the user how to proceed before changing anything.

## 2. Check the starting point

- Run `git status`. If there are uncommitted changes other than this run's `.verification/issue-<number>/`, stop and ask the user what to do with them.
- Read the project's stack adapter: the `evidence-adapter` block in `AGENTS.md`. Note its `setup` and `verify` commands. If there's no adapter, ask the user which command verifies the project.
- Run `setup` if the project isn't set up yet (for example, `node_modules` is missing), then `verify`. If it fails before you have changed anything, stop and report it. Don't fix unrelated problems.
- Create a branch: `git switch -c issue-<number>`.
- Write `plan.md` in `.verification/issue-<number>/` before any code: for each criterion, describe its requirements, how it's met and the test that will prove it. Mark any open question.
- If the issue has a `[NEEDS CLARIFICATION]` item, or anything vague or missing (functional behaviour, layout, mockup, text, colours), **Stop**, or **Go on without an answer** if the user told you to.

## 3. Implement

- Make the smallest change that meets the acceptance criteria. Follow the existing code style.
- Add tests for every criterion that can be tested automatically, where and how `AGENTS.md` says tests live. If a criterion can't be tested automatically, write why in `plan.md` and in the report's **Evidence**, and use `runtime` or `static` evidence.
- Don't delete, skip or weaken existing tests.
- Write tasks.md next to `plan.md`, as a short checklist, and tick tasks off while working

## 4. Verify

- Create `.verification/issue-<number>/`.
- Run the adapter's `verify` command with its output saved: `<verify> > .verification/issue-<number>/verify.log 2>&1`. Read the result.
- If it fails, fix the problem and run it again. If it still fails after three attempts, stop and report what is failing.

## 5. Write the evidence

Write `.verification/issue-<number>/report.md` from `report-template.md` in this skill's folder, with one row per acceptance criterion. Fill in every section. `Met` needs evidence from this session; otherwise use `Not verified`.

For each criterion a person can see, record runtime evidence the way `AGENTS.md` describes, and cite it as `runtime`.

### Narrate the video

The recorder makes silent videos. Add a voiceover that speaks each caption, in step with the screen.

1. **Tools.** Check `ffmpeg -version` and `python -m edge_tts --help`. If either is missing, ask the user once, showing the install command (`winget install --id Gyan.FFmpeg -e`, `brew install ffmpeg`, or `python -m pip install --user edge-tts`). Install only after a clear yes, then reload PATH. If they decline or the install fails, mark narration `Not verified` in the report and carry on.
2. **Walkthrough.** For each criterion, in criterion order: do the step and wait for the result, then `caption('Criterion <n>: …')`, then `highlight()` and `shot()`. A caption says only what is on screen at that moment, never what comes next. Narration ahead of the frame is a false `Met`. Before each caption, assert what it says. For keyboard steps, check which element has focus (in Playwright, `toBeFocused()`); for a state or an element, check that state (`toHaveAttribute(...)`, `toBeVisible()`). Work out key presses from the page's tab order, not from memory.
3. **Timing.** Set `const t0 = Date.now()` at the top of the test. After each caption, ``console.log(`NARRATE ${test.info().project.name} ${Date.now() - t0} <caption text>`)``, so each line names its video (`desktop` or `small-screen`), then wait long enough for it to be spoken (about 400 ms per word).
4. **Record.** Narration makes a walkthrough long. Before running it, estimate its length: about 8 s per caption, plus 400 ms per word of each caption, plus 30 s spare. Compare it with the repo's test timeout (in Playwright, `timeout` in the config). If the timeout is shorter, set the estimate at the top of the walkthrough test (in Playwright, `test.setTimeout(...)`) without editing the config, and tell the user the repo's timeout and what you set, and suggest raising it. Keep working files in `.verification/issue-<number>/narration/`. Run the evidence command with its output saved there as `evidence.log`. Turn each `NARRATE` line into speech with edge-tts, saved in the same folder.
5. **Mix.** With ffmpeg, add each clip to the video its `NARRATE` line names, starting 300 ms after its `NARRATE` time, so the voice is never ahead of the picture. Save it as `video/<name>-narrated.webm`.
6. **Check.** Write `narration/narration.md`: the time and text of each line. Compare each line with its screenshot. If a line says more than the screenshot shows, reword the caption and record again.
7. **Clean up.** Once the check passes, delete each silent `video/<name>.webm`, rename `video/<name>-narrated.webm` to `video/<name>.webm`, and delete the `narration/` folder. Only spoken videos are committed; the clips, `evidence.log` and `narration.md` are not.

## 6. Commit and report

- Commit the code, tests and the runtime walkthrough first (the walkthrough is code, so it goes in the implementation commit), with the message `Deliver #<number>: <issue title>`, then the evidence (`.verification/issue-<number>/`) on its own, with the message `Evidence for #<number>`.
- Check with `git ls-tree -r --name-only HEAD .verification/issue-<number>/` that `report.md`, `ledger.md`, `verify.log`, screenshots and video are committed, and say what's missing.
- Don't push or open a pull request unless the user asks you to.
- Reply with a short summary, the acceptance-criteria table, and the path to the report.
- Draft a Reflection titled `Reflection: <pack-name> v<version> on <github-user>/island-hopper#<number>` (criteria results, what went well and wrong, times the user stepped in and why, run time, one or two pack changes), show it, and create it with `gh issue create --repo calum-tomeny-epam/apm-marketplace` only on a clear yes.

## Stop at a blocking question

A question you can't go on without is a `[NEEDS CLARIFICATION]` item in the issue, or anything vague or missing (functional behaviour, layout, mockup, text, colours). Never pick an answer yourself.

When you have one or more:

1. Make sure you're on `issue-<number>` and `plan.md` marks every open question.
2. Add a ledger row with the result `waiting for an answer to <the questions>`.
3. Print all the questions as one numbered list, in a single block the user can paste into one comment on the issue. Post nothing on GitHub yourself.
4. End the run.

## Go on without an answer

Only when the user tells you to go on without an answer:

1. State what you assume, record it in `plan.md`, and add a ledger row `assumed: <the assumption>`.
2. In the report, every `Met` that depends on the assumption says `assumption-bound: <the assumption>` in its **Evidence**, next to the evidence itself.
