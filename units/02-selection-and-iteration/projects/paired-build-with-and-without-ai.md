# Project · Paired Build: Without AI, Then With AI

| | |
|---|---|
| **Unit** | 2 · Building Solutions Using Selection and Iteration |
| **Duration** | 5 days |
| **CB topics / practices** | 2.1–2.6; practices 1.A, 1.C, 2.A, 3.D, 3.F, 4.A, 4.C |
| **AI targets** | [CSP-3](https://ai-ed.omegabluecs.com/cte-ap-csp/#csp-3--code-with-and-without-ai-cb) and [CSP-4](https://ai-ed.omegabluecs.com/cte-ap-csp/#csp-4--choosing-the-level-of-automation-cb), both **assessed** ([CSP-3 rubric](https://ai-ed.omegabluecs.com/rubrics-ap-csp/#csp-3--code-with-and-without-ai), [CSP-4 rubric](https://ai-ed.omegabluecs.com/rubrics-ap-csp/#csp-4--choosing-the-level-of-automation)) |
| **AI type** | Coding assistant (district-provisioned, inside the approved editor) |
| **No-AI alternative** | Build version A, then review and improve a teacher-provided AI-written version B. You still complete the comparison and the decision memo. |

**Student version:** [Paired Build student project (PDF)](https://github.com/k0b41t/apcsp-course-repo/blob/main/units/02-selection-and-iteration/projects/paired-build-with-and-without-ai-student.pdf), with fillable reflection boxes; the same project as a [web page](paired-build-with-and-without-ai-student.md). Give it to each student. It states the mission, the requirements, the choices, the milestones, AI use and the scoring, and leaves the plan to the student. The rest of this page is the teacher version, with the supports and extensions. To change the student version, edit the `-student.md` file and regenerate the PDF with the AI Education guide's `resources/brand/documents/tools/md2pdf.py`.

## The task (student-facing)

Choose one program from the menu, or propose your own with the same parts. Build it **twice**:

- **Version A, without AI:** plan, build and test it yourself.
- **Version B, with a coding assistant:** start fresh and use the AI however you choose, then check, fix and credit everything it gives you.

Then compare the two versions and write a short **decision memo**: how much AI help should a programmer use for a program like this?

**Menu** (each one needs selection, iteration and user input):

1. **Quiz game:** asks 5 questions on a topic, keeps score and gives feedback.
2. **Budget tracker:** reads expenses until the user types "done", then totals them and warns if over budget.
3. **Practice timer:** builds a practice schedule from minutes available and number of activities.
4. **Number guesser, upgraded:** difficulty levels, a guess limit and a play-again loop.

## Milestones

| Day | Milestone | Check |
|---|---|---|
| 1 | Two user stories and a test plan (6 or more tests, written before coding) | Teacher sign-off |
| 2 | Version A built incrementally **without AI**; tests run | Test results recorded |
| 3 | Version B built **with the coding assistant**; every kept line credited; AI-use log updated | Log check |
| 4 | Both versions run against the same test plan; bugs fixed; at least one error in AI code or AI tests found and fixed, or a documented search that found none | Comparison table |
| 5 | Decision memo and final submission | Submit |

## Requirements

- **Both versions** meet the user stories and use selection, iteration, variables and input.
- **Test plan** with typical, boundary and invalid cases, run against both versions.
- **Documentation:** docstrings, a Credits section and `# AI-assisted:` comments in version B (practice 4.C).
- **Comparison table:**

| | Version A (no AI) | Version B (AI) |
|---|---|---|
| Time spent | | |
| Tests passed (first run) | | |
| Bugs found and fixed | | |
| Parts I can fully explain | | |

- **Decision memo** (half a page): for this kind of program, would you automate, augment or skip AI? Justify it by what happens if the code is wrong, and say where a person must check (practice 1.C).

## Safeguards

- Programs use made-up data only. The budget tracker uses made-up expenses, not real family finances.
- Prompts describe the program, not real people.
- Code you can't explain doesn't go in either version.

## Scoring

- **CSP-3 rubric:** Proficient means working code with and without AI, errors in AI-generated code or tests found and fixed, and all AI help documented and credited.
- **CSP-4 rubric (decision memo):** Proficient means choosing a level, justifying it by the consequences of errors, and naming where a human stays in the loop.
- **Project checklist** (for the grade book): user stories, test plan, version A, version B, comparison table, documentation, memo.

## Supports and extensions

- **Supports:** a starter file for each menu option; a test plan template (handout); memo sentence frames.
- **Extensions:** a version C that uses AI only for tests and documentation; compare all three.

## Teacher notes

- Students may find version B was faster but harder to explain. That's a valid finding. Score the reasoning.
- Keep version A visible on Day 3 so students don't simply paste it into the AI.
