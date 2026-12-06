# Lesson 2.3 · Selection

| | |
|---|---|
| **Unit** | 2 · Building Solutions Using Selection and Iteration |
| **Duration** | 4 periods |
| **CB topic** | 2.3 Selection — LO 2.3.A, 2.3.B, 2.3.C |
| **Practices** | 1.D, 2.A, 3.A |
| **AI targets** | None |
| **AI type** | None |
| **No-AI alternative** | Not needed |

## Objectives

Students will be able to:

- represent an algorithm with selection using written steps or a flowchart (2.3.A)
- write `if` and `if`/`else` statements and determine what they do (2.3.B)
- write nested conditionals and determine what they do (2.3.C)
- explain why a series of separate `if` statements can run more than one block

## Materials

- Python editor
- Flowchart symbols sheet (from Lesson 1.7)
- "Rules for a program" cards for the fairness discussion (Day 4)

## Sequence

**Day 1 · Decisions as flowcharts**

| Time | Activity |
|---|---|
| 5 min | **Warm-up:** "Draw what you decide each morning about a jacket." |
| 15 min | **Mini-lesson:** selection chooses a path based on a condition, shown as a diamond in a flowchart. |
| 25 min | **Practice:** flowcharts for three decisions, including one with three outcomes. |
| 5 min | **Exit check:** AP Classroom topic question for 2.3. |

**Day 2 · if and if-else**

| Time | Activity |
|---|---|
| 15 min | **Code it:** turn yesterday's flowcharts into Python `if` / `else`. Show the exam pseudocode's `if (condition) { … } else { … }` next to the Python version: same logic, with braces instead of indentation. |
| 25 min | **Build:** a "pass or retake" program, then a temperature advice program. Test each branch. |
| 10 min | **Exit check:** "Which input would make each branch run?" |

**Day 3 · Nested and sequential**

| Time | Activity |
|---|---|
| 15 min | **Mini-lesson:** nested conditionals (an `if` inside an `if`), and `elif` in Python. Separate `if` statements are each checked on their own, so more than one can run. |
| 25 min | **Trace and fix:** a grade-letter program written with separate `if`s prints two letters for one score. Find out why and fix it with `elif` or nesting. |
| 10 min | **Exit check:** trace a nested conditional for three inputs. |

**Day 4 · Who writes the rules?**

| Time | Activity |
|---|---|
| 15 min | **Fairness discussion:** groups read a "Rules for a program" card, for example a library app that waives late fees only for students who sign in with a school email. Who benefits? Who's left out? How would you rewrite the condition? |
| 25 min | **Build:** code the original rule and the fairer version, then test both with the same five made-up users. |
| 10 min | **Exit check:** "Write one sentence about a rule you'd change, and why." |

Example used on Day 3:

```python
score = int(input("Score: "))
# Buggy version: separate ifs, so 95 prints both "A" and "B"
if score >= 90:
    print("A")
if score >= 80:
    print("B")

# Fixed with elif
if score >= 90:
    print("A")
elif score >= 80:
    print("B")
else:
    print("C or below")
```

## College Board resource

AP Classroom topic questions for 2.3.

## Assessment

Flowcharts, branch tests and the trace-and-fix task are all formative.

## Accessibility and print

- Flowcharts can be written as numbered steps.
- The rule cards are short and printable.

## Teacher notes

- Students often believe an `else` follows *every* `if` above it. Trace carefully.
- The Day 4 rules cards involve made-up systems. Keep the focus on the design choice, not on any student's situation.
