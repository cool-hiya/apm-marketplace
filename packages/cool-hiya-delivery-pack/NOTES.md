# Notes: `<github-user>-delivery-pack`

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

## E. Run it twice

- What differed between the two plans, and what rule would stop it?
First round - $0.66 4 min
Second round - $0.68 3min 
Different visual postcard functionality. First round - colored blue button -write postcard, full width button - copy posted button
Second round - outlined, looks like Reset trip, small and centered button for copy postcard. Round 2 has no browser test for copy failure, only a component test. Both has problem with position of message - Postcard copied, but only second round mention about it