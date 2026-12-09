---
title: Paired Build
subtitle: Unit 2 project · without AI, then with AI
doc_type: Project
meta: [Project, 5 days, On your own, AP CSP]
course: AP CSP
band: 9-12
updated: 2026-12-08
stats: ["2 | versions of one program", "6 | tests or more", "1 | decision memo"]
---

# Paired Build

> **Your mission**
>
> Build the same program **twice**: version A without AI, and version B with a coding assistant. Run both against the same tests, compare them, and write a **decision memo**: how much AI help should a programmer use for a program like this?

## What you'll make

- **Version A,** planned, built and tested by you, without AI.
- **Version B,** started fresh, with a coding assistant used however you choose, and everything it gives you checked, fixed and credited.
- **A comparison table** and a half-page **decision memo**.

## Requirements

Every paired build must have these:

- [ ] **Both versions** meet your user stories and use selection, iteration, variables and user input.
- [ ] **A test plan written before you code,** with 6 or more tests (typical, boundary and invalid cases), run against both versions.
- [ ] **Documentation:** docstrings, a Credits section, and `# AI-assisted:` comments in version B.
- [ ] **At least one error** in AI-written code or AI-written tests found and fixed, or a documented search that found none.
- [ ] **A comparison table** like the one below.
- [ ] **A decision memo:** for this kind of program, would you **automate**, **augment** or skip AI? Justify it by what happens if the code is wrong, and say where a person must check.

| | Version A (no AI) | Version B (AI) |
|---|---|---|
| Time spent | | |
| Tests passed (first run) | | |
| Bugs found and fixed | | |
| Parts I can fully explain | | |

## Your choices

| You choose | Options |
|---|---|
| Your program | **Quiz game:** 5 questions on a topic, with a score and feedback. **Budget tracker:** reads expenses until the user types "done," then totals them and warns if over budget. **Practice timer:** builds a practice schedule from the minutes available and the number of activities. **Number guesser, upgraded:** difficulty levels, a guess limit and a play-again loop. Or your own idea with the same parts, approved by your teacher. |
| How you use AI in version B | Any way you choose, as long as you check and credit it |

## Milestones

| Milestone | Due | What's done by then |
|---|---|---|
| 1 · Plan | Day 1 | Two user stories and your test plan; teacher sign-off |
| 2 · Version A | Day 2 | Built step by step without AI; tests run and results recorded |
| 3 · Version B | Day 3 | Built with the coding assistant; every kept line credited; AI-use log updated |
| 4 · Compare | Day 4 | Both versions run against the same tests; bugs fixed; comparison table done |
| 5 · Decide | Day 5 | Decision memo written; everything submitted |

> **AI use**
>
> Use only the district-provisioned coding assistant inside the approved editor, and only for version B. Prompts describe the program, never real people. Credit every kept line with an `# AI-assisted:` comment and log it in your AI-use log. Code you can't explain doesn't go in either version. Working without AI? Build version A, then review and improve an AI-written version B that your teacher gives you. You still do the comparison and the memo.

## Questions to plan with

1. What will your user do, step by step, and what should the program do in return?
2. Which tests would catch a program that only works for normal input?
3. What would go wrong for your user if this program had a bug?
4. In version B, which parts would you let AI write, and which would you write yourself?

## Toolbox

| Tool | What it's for |
|---|---|
| `if`, `elif`, `else` | Choosing what happens |
| `while` and `for` loops | Repeating, and stopping when the user is done |
| `def` with a docstring | Organizing and documenting your code |
| The [user stories and test plan handout](https://github.com/k0b41t/apcsp-course-repo/blob/main/units/02-selection-and-iteration/handouts/user-stories-and-test-plan.md) | Your plan and test results |

> **Heads up**
>
> Use made-up data only. The budget tracker uses made-up expenses, not your family's real money.

## Turn in

- [ ] Version A and version B.
- [ ] Your test plan with results for both versions.
- [ ] Your comparison table and decision memo.
- [ ] Your AI-use log.
- [ ] Your reflection, typed in the boxes below.

## Reflection

1. Which version would you rather hand to a real user, and why?
2. Describe one error in AI-written code or tests. How did your tests catch it, or why didn't they?
3. Did this project change how you plan to use AI for coding? How?

## How you'll be scored

| | Beginning | Developing | Proficient | Advanced |
|---|---|---|---|---|
| Both versions | One version missing or broken | Both run, with gaps in the user stories | Both meet the user stories with selection, iteration and input | Both handle invalid input gracefully |
| Testing | No test plan | Tests written after coding, or only typical cases | Typical, boundary and invalid tests, run against both versions | Tests found real bugs, and you fixed them |
| Coding with and without AI | Relied on AI code without testing it | Both work, but AI errors missed or credit incomplete | AI errors found and fixed; all AI help credited | Explains when AI sped the work up and when it slowed it down |
| Decision memo | Uses AI for everything, or nothing, without reasons | Chooses a level, but ignores the cost of errors | Chooses automate, augment or no AI, justified by the cost of errors, with a person checking where it matters | Designs a workflow that changes the level of AI step by step, with checkpoints |

Part of the AI Education guide · [ai-ed.omegabluecs.com](https://ai-ed.omegabluecs.com/)
