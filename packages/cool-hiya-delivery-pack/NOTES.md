# Notes: `cool-hiya-delivery-pack`

<!-- Your notes: one section per week 1 block. It comes with the basic pack, so your copy has it too. It isn't published with your pack. -->

## A. The basic pack's run 

Tokens (`/usage`): $1.19 · Time: 7 min · Times I stepped in: 3 (icon, verify files list and if PR needed)

- What did it read? *(the tool calls in the session)* It read the issue, the repo's config, layout, core source files, existing tests, a few command outputs, and screenshots. (Used Bash, Read, Edit, Write tools)
- What did it decide without asking? *(the diff, next to the spec)* The postcard takes the button's place and there's no way to close it yourself. Reset closes it. It also chose its position, its look, how copying works and how errors are reported, and added a few extra tests.
- Where did it guess? *(its messages, and the `[NEEDS CLARIFICATION]` item)* needs clarification for icon, other assumed based on issue-1 description
- Where would I have stepped in? To decide if we need this reset block, confirmation (overall close/reset process)
- What did its own list of decisions leave out? Level of description depth

## B. Audit

| Criterion marked `Met` | Does its test check what the criterion says? | What I broke, and did a test fail? |
| --- | --- | --- |
| No Write my postcard button for an empty trip; the button appears in My Trip with at least one stop | yes (doesn't check max awailable trips) | * Order pizza instead of Write my postcard.  Test fail. Met hold * I hide Write my postcard button when more than 4 trips. Test pass. So Met didn't hold|
| Copy postcard puts the text on the clipboard and announces Postcard copied.; on failure it announces Couldn't copy. Select the text and copy it yourself | yes (just doesn't check exact fail message) | * Replaced copied text with the routes only. Test fail. Met hold * Added incorrect error text - message = "Couldn't copy. Select the text and copy it yourself. After that order me pizza". Test pass. So Met didn't hold |

## C. Plain prompt

Tokens: $0.54 · Time: 4 min · Times I stepped in: 1(for screen reader icon)

- What did the basic pack add, and what did it cost?
Added verify check before starting implementation to be sure the application didn't have pending issues. Add tests for every criterion. It costs twice more and runs twice longer

## D. Change log

| Version | What I changed | What I expected | What happened |
| --- | --- | --- | --- |
| 0.1.1 | Added - Restate the goal of the issue in one sentence, then list the requirements and the acceptance criteria | To see short description of the issue and see the list of criteria and requirements before doing a task | I got - goal, acceptance criteria & requirements listed|
| 0.1.2  | Added -  Ask about the [NEEDS CLARIFICATION] item, and end the turn until you answer | I got asked about [NEEDS CLARIFICATION] item to approve and choose one of the solutions | As expected, I got the confirmation block before implementing feature |
0.1.3 | Added - Write plan.md in .verification/issue-<n>/ before any code: for each criterion, how it's met and the test that will prove it | Just plain description and high level plan of what shoulb be done | Plan per each criterion |
0.1.4 | Added - Write tasks.md next to it, as a short checklist, and tick tasks off while working | Short checklist of tasks | Short list of tasks with checkbox |
0.1.5 | Added If there is no clear description in the GitHub issue <issue-number>, ask the user to clarify before implementing anything - visual or functional vise. Don't make assumptions about what the user wants | Highlighs and asks additional questions about implementation |  Asked about visual styles and position for card, open/closing behavior|
| 0.2.0 | Added a /grill-spec skill that questions me about a spec issue one question at a time | Gaps in my spec are found, and the issue changes only on my yes | It found gaps (filter look, screen readers, wrapping, status message) and improved the spec; I then asked for the changes as a table in the comment |
| 0.2.1 | Added - /deliver-item adds a row to ledger.md as each stage ends (time in UTC, step, action, result) and never deletes a row | A committed timeline of the run in .verification/issue-<n>/ledger.md | ledger.md created, recorder all the steps including additional verify steps after catching issue with color |
| 0.2.2 | Added - at the end of the run: run details at the top of report.md, a # column in the criteria table, code and evidence in separate commits, a git ls-tree check, and a Reflection draft | report.md starts with the run details, two commits, missing files are named, and no Reflection issue without my yes | All four worked: run details on top, two commits, screenshots and video reported missing (as expected), Reflection drafted and not created (i didn't say yes)|
| 0.2.3 | Added - /deliver-item stops at a [NEEDS CLARIFICATION] question (ledger row, ends the run, posts nothing), marks `assumption-bound` when told to go on without an answer, and resumes from the ledger and the issue comments | A new session carries on from the last finished step and the report says who answered; a run without an answer marks its dependent Met rows | Stop and resume works: the run stopped at the question, and a new session carried on from the ledger without asking again; the report says who answered. Run without an answer (`assumption-bound`): not checked yet |
| 0.2.4 | Added - /deliver-item also stops when the issue has anything vague or missing (functional behaviour, layout, mockup, text, colours), not only a [NEEDS CLARIFICATION] item, and prints all the questions as one numbered list for a single GitHub comment | An unclear issue stops the run, and I get one pasteable comment with a numbered list of questions instead of guessing | Did not work - the run stopped, but it asked only the [NEEDS CLARIFICATION] question |
| 0.2.5 | Added evidence step: for each criterion a person can see, record runtime evidence the way AGENTS.md describes and cite it as `runtime`; the walkthrough goes in the implementation commit | Screenshots at both sizes and a video, cited as `runtime` in the criteria table, with the walkthrough committed with the code | Video and screenshots created and works |

## E. Run it twice

- What differed between the two plans, and what rule would stop it?
First round - $0.66 4 min
Second round - $0.68 3min 
Different visual postcard functionality. First round - colored blue button -write postcard, full width button - copy posted button
Second round - outlined, looks like Reset trip, small and centered button for copy postcard. Round 2 has no browser test for copy failure, only a component test. Both has problem with position of message - Postcard copied, but only second round mention about it


## 2A. My spec

- Spec: https://github.com/cool-hiya/island-hopper/issues/3
- The grill's best question, and what it changed:
 how the selected filter should look like? 
 how filtered card look for readers? can be reached?
 for small screens, should the filters wrap on many lines?
 what happen with the status message?
 It helped to improve the overall spec and highlight some gaps
- What I fixed in `/grill-spec` after the first try:
 Changes should be presented as table in the comment
- The criterion that was hardest to make provable, and how I rewrote it:
Criterion 9: "new tests cover the filter" became "new tests cover every acceptance criterion about the filter (1–8)"

## 2B. The gap

- What my week 1 run was missing, or had wrong, against the Required table:
No pack name, pack version or date in report.md. No ledger.md file. Criteria table missing # column. Code and evidence are in one commit sthey need two, code first

- What my pack asked and guessed on its first run of my spec:
Asks about displaying count status, list the criterias, requirements. Doesn't guess about position and visual implementation for filters - suggests its option or expect your input. (was added in v0.1.5). But assumed exact filter color itself. No ledger.md file.No pack name, pack version or date in report.md.

- What happened when it resumed in a new session, and anything it redid or lost:
It resumed in a new session from the ledger and didn't ask the [NEEDS CLARIFICATION] question again. It read my answer in the issue comments, added who answered and the comment link to ledger.md and plan.md (on branch own-pack-issue-3-run-3), and carried on with code and tests without redoing the issue reading, baseline verify or plan. Lost: the other clarifications it asked about before, filter position and the active filter's visuals. It didn't ask them again; it chose itself (under the Destinations heading, blue background) and the report doesn't list this as an assumption. The ledger and plan only recorded the status message question.


## 2C. Runtime evidence

- The example video's length before my fix: about 1s. I can't see the captions or the highlights in it. · after: about 12 s. I can see the captions and the highlights.
- What I changed in the recorder: In `tests/evidence/fixtures.ts`, one `HOLD_MS = 1500` pause after each caption, each highlight and each screenshot, so they stay on screen long enough to read. In `playwright.evidence.config.ts`, the timeout is 120 s. No `slowMo`.
- One thing my feature's video showed that the tests didn't, or the other way round: how the feature looks (selected choice, wrapping at 320 px)

## 2D. Baseline and ship

Version: 0.2.5 · Run: branch `issue-3` (cool-hiya/island-hopper#3) · Reflection: calum-tomeny-epam/apm-marketplace#50

| Tokens (`/usage`, both sessions) | Time | Times I stepped in |
| --- | --- | --- |
| $0.70 | About 5 min by the ledger (07:16–07:21 UTC, both sessions); the Reflection says about 10 | 1: answered the [NEEDS CLARIFICATION] question on the issue ("No, no need") |

- What did the proof cost, compared with `own-pack-run-1`? Is the gap bigger than the drift between your two week 1 runs? $0.70, against $0.66 for `own-pack-run-1`. The proof (screenshots, video, ledger, report details) cost little on top. 
- What I changed in my spec after the run, and why: I added a mockup of the filter to the issue and a new acceptance criterion (10): "**Given** the finished change, **then** it visually matches the mockup and sits in the same position, at desktop width and at 320 px: between the **Destinations** heading and the first card." The spec said what the filter does but not how it looks or where it goes, so the agent had to guess at both. With a mockup and a criterion about it, the look and position become something the screenshots can prove, not a guess.


Overall now it doesn't work as I expected, I have difficulties to understand how to structure such a skill with many actions and it starts to look like a mess to me. Also the overall process of running looks different all the time. Sometimes it writes in chat more detailed, sometimes not, sometimes not tracking statuses or steps correctly. I would like to have some predected format of output in chat while it's progress

## 3. The bottle

- The spec on my board: *(link)* · Question asked: · Answered by:
- What went wrong on a spec my pack wasn't tuned for?
- What my audit of my spec's delivery found, and the break I tried:
- What my spec's auditor found in my delivery:
