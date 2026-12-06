# Lesson 3.3 · Procedures and Parameters

| | |
|---|---|
| **Unit** | 3 · Developing with Abstraction Using Lists and Procedures |
| **Duration** | 3 periods |
| **CB topic** | 3.2 Procedures — LO 3.2.A, 3.2.B |
| **Practices** | 2.C, 3.C |
| **AI targets** | None |
| **AI type** | None |
| **No-AI alternative** | Not needed |

## Objectives

Students will be able to:

- define procedures with and without parameters (3.2.A)
- call procedures with arguments that match parameters by position, and determine the result of the calls (3.2.B)
- explain that a procedure runs only when it is called

## Materials

- Python editor
- "Recipe cards" for an unplugged procedure activity

## Sequence

**Day 1 · Name a set of steps**

| Time | Activity |
|---|---|
| 5 min | **Warm-up:** "You give the same directions to the library to five different people. How could you save effort?" |
| 15 min | **Unplugged:** a "recipe card" procedure (for example, `make_paper_airplane(fold_count)`) that students carry out with different arguments. |
| 25 min | **Code it:** `def greet():`, then `def greet(name):`, then `def print_box(width, height):`. Show that defining a procedure doesn't run it; calling it does. |
| 5 min | **Exit check:** AP Classroom topic question for 3.2. |

**Day 2 · Arguments and parameters**

| Time | Activity |
|---|---|
| 15 min | **Mini-lesson:** arguments are matched to parameters by position. Trace `describe("cat", 3)` vs. `describe(3, "cat")`. Compare with the exam pseudocode `procedure pName(p1, p2) { … }`: the keyword is `procedure` instead of `def`, with braces instead of indentation. |
| 25 min | **Practice:** refactor the guessing game from Lesson 2.4 into procedures: `show_rules()`, `get_guess()`, `give_hint(guess, target)`. |
| 10 min | **Exit check:** "Predict the output of these three calls." |

**Day 3 · Procedures with lists**

| Time | Activity |
|---|---|
| 40 min | **Build:** procedures that take a list as a parameter: `print_report(scores)`, `count_above(scores, cutoff)` (print the result for now; return values come next lesson). |
| 10 min | **Exit check:** "What would you rename `doit(x, y)` to, for a procedure that prints how many of x are greater than y?" |

## College Board resource

AP Classroom topic questions for 3.2.

## Assessment

Trace predictions and the refactored game, both formative.

## Accessibility and print

- Recipe cards are printable. Trace sheets show call arrows in text form ("call → line 4").

## Teacher notes

- Common error: defining a procedure inside a loop, or forgetting to call it. Show an "empty output" bug and trace why.
