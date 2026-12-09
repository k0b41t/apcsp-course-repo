---
title: Bot Builder
subtitle: Student Guide · team project
doc_type: Student Guide
meta: [Team project, 3 class periods, Teams of 3 to 5, AP CSP / ECS]
course: AP CSP / ECS
band: 9-12
updated: 2026-12-08
stats: ["24 | parts to build from", "512 | possible bots", "3 | class periods", "1 | card per person at a time"]
---

# Bot Builder

> **Your mission**
>
> Build a Python app that makes a **random robot** from 24 parts. Every bot has one **head**, one **body** and one **base**, stacked into one picture, and a list of its parts (its **traits**).
>
> The bigger mission: build it **as a team**. Nobody builds the whole app. Your team decides how to break it into pieces, everyone owns a piece, and a Kanban board shows where every piece stands.

## The parts

All 24 parts are see-through pictures at the same scale. Your app loads them from their web addresses, so every team uses the same files. Open the [parts folder](https://github.com/k0b41t/apcsp-course-repo/tree/main/projects/bot-builder/parts) to see each one full size.

```text Address pattern
https://raw.githubusercontent.com/k0b41t/apcsp-course-repo/main/projects/bot-builder/parts/
    FOLDER/NAME.png

FOLDER: heads | bodies | bases     NAME: head-1 … head-8, body-1 … body-8, base-1 … base-8
```

![Figure 1. The 24 parts. Stack them bottom to top: base, then body, then head.](https://raw.githubusercontent.com/k0b41t/apcsp-course-repo/main/projects/bot-builder/images/parts-overview.png)

## Team rules

- **Plan before code.** Before anyone writes code, your team writes its task list and a **contract**: the name of each function, what goes in and what comes out.
- **One card, one owner.** Every task is a card with one person's name on it.
- **One card in Doing per person.** Finish or move a card before starting another.
- **Done means a teammate tested it.** You move your own card to Review, not to Done.
- **Bugs become cards.** When something breaks, it goes on the board with an owner.

![Figure 2. A board in the middle of period 2. Your board has the same five columns; use your class's Kanban board app.](https://raw.githubusercontent.com/k0b41t/apcsp-course-repo/main/projects/bot-builder/images/kanban-board.png)

> **Tip**
>
> Test your part before your teammates are done: call your function with made-up input that matches the contract, like `build_bot({"head": "head-2", ...})`.

> **Heads up**
>
> Don't download and rename the parts. If your app uses its own copies, it won't match the other teams' bots, and your teacher can't check your traits.

## Checkpoints

| Period | By the end of the period | Show your teacher |
|---|---|---|
| 1 · Plan | Your app is broken into tasks, every task is a card with one owner, and your contract is written at the top of your main file. | Board and contract |
| 2 · Build | Every member's part runs **on its own**, tested with made-up input that matches the contract. Cards are in Review or Done. | Board; each part running |
| 3 · Put it together | The whole app makes **10 different bots** with no repeats. | 3 favorite bots and their traits |

## Questions to plan with

1. What are the app's inputs and outputs?
2. What separate jobs does the app have to do? Could each job be one function?
3. Which jobs can be built at the same time, and which need another job's result?
4. How will one function hand its result to the next? That's your contract.
5. How can you test your part before your teammates' parts are done?

## Toolbox

Look these up when you need them. You won't need all of them, and you may find others.

| Tool | What it's for |
|---|---|
| `random.choice(a_list)` | Pick one item at random |
| f-strings and loops | Build many web addresses from one pattern |
| `urllib.request.urlopen`, `io.BytesIO` | Open a picture from a web address |
| `Image.new("RGBA", size)` | Make a see-through canvas (Pillow) |
| `canvas.alpha_composite(part, (x, y))` | Paste a part and keep see-through areas see-through |
| `picture.save("bot-1.png")` | Save a finished bot |
| Sets and tuples | Remember which combinations you already made |

## Turn in

- [ ] Your team's code, with each function's owner in a comment above it. Credit any AI help in a comment.
- [ ] A screenshot of your board at the end of each period (3 in all).
- [ ] Three bots your app made, with their traits.
- [ ] Your reflection, typed in the boxes below.

## Reflection

1. Which card did you own, and how did the contract help you build it without waiting?
2. Where did your team get stuck, and how did the board show it?
3. Is this app AI? Explain why or why not.

## How you'll be scored

| | Beginning | Developing | Proficient | Advanced |
|---|---|---|---|---|
| Plan and contract | No plan | Tasks unclear or without owners | Clear tasks; contract mostly matches | Clear tasks, one owner each; contract matches the code |
| Kanban board | No board | Set up but rarely updated | Cards move most periods | Cards move every period; bugs added; one card in Doing |
| My part | Not finished | Works with help | Works and commented | Works, tested by a teammate, commented |
| Putting it together | Parts don't connect | One bot | Bots, repeats possible | 10 unique bots |
| Reflection | Missing | General statements | Some examples | Specific examples from the board and the build |

The parts were made by your teacher for this course and are shared under the MIT License. Part of the AI Education guide · [ai-ed.omegabluecs.com](https://ai-ed.omegabluecs.com/)
