---
name: deliver-item
description: Deliver a GitHub issue in this repository from start to finish. Reads the issue, implements it with tests, runs the project's verify command, and saves evidence for each acceptance criterion. Use when the user runs /deliver-item <issue-number>.
argument-hint: <issue-number>
---

# /deliver-item

Issue to deliver: `$ARGUMENTS`

You are delivering one GitHub issue in the current repository. Work through the steps in order. Be honest: never say something passed unless you saw it pass in this session.

Restate the goal of the issue in one sentence, then list the requirements and the acceptance criteria

## Keep a ledger

`.verification/issue-<number>/ledger.md` is the timeline of this delivery. Create it when the first stage ends:

| Time (UTC) | Step | Action | Result |
| --- | --- | --- | --- |

- Add a row as each stage ends, fails or stops to ask the user. A stage is each numbered step; in step 3, plan, tests and code count separately.
- Append only: never edit, delete or reorder rows. Correct a mistake with a new row.
- Get the time from `date -u +%H:%M`. Record only results you saw in this session.

## 1. Read the issue

- If no issue number was given, ask for one and stop.
- Read it with `gh issue view <number> --json number,title,body,url`. If `gh` is missing or not signed in, ask the user to paste the issue text.
- List the acceptance criteria, numbered as in the issue.
- If there are no acceptance criteria, or some can't be checked, say so and ask the user how to proceed before changing anything.

## 2. Check the starting point

- Run `git status`. If there are uncommitted changes, stop and ask the user what to do with them.
- Read the project's stack adapter: the `evidence-adapter` block in `AGENTS.md`. Note its `setup` and `verify` commands. If there's no adapter, ask the user which command verifies the project.
- Run `setup` if the project isn't set up yet (for example, `node_modules` is missing), then `verify`. If it fails before you have changed anything, stop and report it. Don't fix unrelated problems.
- Create a branch: `git switch -c issue-<number>`.
- Ask about the [NEEDS CLARIFICATION] item, and end the turn until you answer

## 3. Implement

- Make the smallest change that meets the acceptance criteria. Follow the existing code style.
- Add tests for every criterion that can be tested automatically, where and how `AGENTS.md` says tests live.
- Don't delete, skip or weaken existing tests.
- Write plan.md in .verification/issue-<n>/ before any code: for each criterion, describe its requirements, how it's met and the test that will prove it.
- Write tasks.md next to it, as a short checklist, and tick tasks off while working
- If there is no clear description in the GitHub issue <issue-number>, ask the user to clarify before implementing anything - visual or functional vise. Don't make assumptions about what the user wants.

## 4. Verify

- Create `.verification/issue-<number>/`.
- Run the adapter's `verify` command with its output saved: `<verify> > .verification/issue-<number>/verify.log 2>&1`. Read the result.
- If it fails, fix the problem and run it again. If it still fails after three attempts, stop and report what is failing.

## 5. Write the evidence

Write `.verification/issue-<number>/report.md` with:

- at the top: issue title and link, pack name and version (from the pack's `apm.yml`) and date (`date -u +%F`), all looked up, never from memory
- a table with one row per acceptance criterion and the columns **#**, **Criterion**, **Result**, **Evidence type** and **Evidence**:

  | # | Criterion | Result | Evidence type | Evidence |
  | --- | --- | --- | --- | --- |

  - **#** is the criterion's number in the issue
  - **Result** is `Met`, `Not met` or `Not verified`
  - **Evidence type** is `test`, `runtime` or `static`, as described in `AGENTS.md`
  - `Met` needs evidence from this session, such as a test name and file, or a line from `verify.log`; otherwise use `Not verified`
- the files you changed
- the commands you ran
- anything you couldn't verify, and why

## 6. Commit and report

- Commit the code and tests first, with the message `Deliver #<number>: <issue title>`, then the evidence (`.verification/issue-<number>/`) on its own, with the message `Evidence for #<number>`.
- Check with `git ls-tree -r --name-only HEAD .verification/issue-<number>/` that `report.md`, `ledger.md`, `verify.log`, screenshots and video are committed, and say what's missing.
- Don't push or open a pull request unless the user asks you to.
- Reply with a short summary, the acceptance-criteria table, and the path to the report.
- Draft a Reflection titled `Reflection: <pack-name> v<version> on <github-user>/island-hopper#<number>` (criteria results, what went well and wrong, times the user stepped in and why, run time, one or two pack changes), show it, and create it with `gh issue create --repo calum-tomeny-epam/apm-marketplace` only on a clear yes.
