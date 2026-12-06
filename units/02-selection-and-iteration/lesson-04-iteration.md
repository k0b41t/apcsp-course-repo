# Lesson 2.4 · Iteration

| | |
|---|---|
| **Unit** | 2 · Building Solutions Using Selection and Iteration |
| **Duration** | 4 periods |
| **CB topic** | 2.4 Iteration — LO 2.4.A, 2.4.B |
| **Practices** | 1.D, 2.A, 3.A |
| **AI targets** | None |
| **AI type** | None |
| **No-AI alternative** | Not needed |

## Objectives

Students will be able to:

- represent an algorithm with iteration using written steps or a flowchart (2.4.A)
- write `while` and `for` loops and determine what they do, including loops that run zero times (2.4.B)
- avoid infinite loops by updating the loop variable or adding a stopping condition

## Materials

- Python editor
- Loop tracing table sheet

## Sequence

**Day 1 · Repeat until**

| Time | Activity |
|---|---|
| 5 min | **Warm-up:** "Write the steps to fill a water bottle from a dispenser that pours a little each press." |
| 15 min | **Mini-lesson:** iteration repeats steps. A `while` loop runs while a condition is true and might run zero times. Show it as a flowchart with a loop-back arrow. |
| 25 min | **Practice:** a countdown, a "keep asking until the password matches" program (made-up password only), and a savings goal counter. |
| 5 min | **Exit check:** AP Classroom topic question for 2.4. |

**Day 2 · Counting loops**

| Time | Activity |
|---|---|
| 15 min | **Mini-lesson:** `for i in range(n)` runs a known number of times. Trace `range(5)`, `range(1, 6)` and `range(0, 10, 2)`. Compare with the exam pseudocode `for j in range(n) { … }` and `while (condition) { … }`: same ideas, with braces instead of indentation. |
| 25 min | **Practice:** times tables, a running total, and printing a pattern of stars. |
| 10 min | **Exit check:** "How many times does `for i in range(3, 8)` run? What's the last value of `i`?" |

**Day 3 · Infinite loops and tracing**

| Time | Activity |
|---|---|
| 10 min | **Demo:** a `while` loop that never updates its variable. How do you stop it? How do you fix it? |
| 30 min | **Trace tables:** trace 6 loops (including one that runs zero times and one infinite loop) with a table of variable values per step. |
| 10 min | **Exit check:** "Fix this loop so it ends." |

**Day 4 · Loops plus selection**

| Time | Activity |
|---|---|
| 40 min | **Build:** a guessing game that uses `random.randint`, a `while` loop, `if` / `elif` / `else` hints and a guess counter. Students write a flowchart first, then build it in increments (from Lesson 2.1). |
| 10 min | **Exit check:** "What's the fewest guesses your game allows? The most?" |

## College Board resource

AP Classroom topic questions for 2.4.

## Assessment

Trace tables and the guessing game, both formative.

## Accessibility and print

- Trace tables are printable, and a large-grid version is available.
- The guessing game can be played unplugged first, with the teacher as the program.

## Teacher notes

- Off-by-one errors with `range` are the main misconception. Have students list the values out loud.
- Show students how to stop a running program in your editor before Day 3.
