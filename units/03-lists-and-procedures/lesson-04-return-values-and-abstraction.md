# Lesson 3.4 · Return Values and Procedural Abstraction

| | |
|---|---|
| **Unit** | 3 · Developing with Abstraction Using Lists and Procedures |
| **Duration** | 3 periods |
| **CB topic** | 3.2 Procedures — LO 3.2.B, 3.2.C |
| **Practices** | 2.C, 3.C, 3.E |
| **AI targets** | None |
| **AI type** | None |
| **No-AI alternative** | Not needed |

## Objectives

Students will be able to:

- write procedures that return values, and use the returned value in an expression or assignment (3.2.B)
- explain the difference between printing a value and returning it
- explain how procedural abstraction manages complexity through modularity, reuse and descriptive names (3.2.C)

## Materials

- Python editor
- A messy 60-line program with no procedures (for the refactor on Day 3)

## Sequence

**Day 1 · Return**

| Time | Activity |
|---|---|
| 5 min | **Warm-up:** "A vending machine gives you something back. What does it 'return'?" |
| 15 min | **Mini-lesson:** `return` sends a value back to the caller and ends the procedure. Compare `print` and `return` with `x = average(scores)`. The exam pseudocode uses the same lowercase `return expression`. |
| 25 min | **Practice:** turn last lesson's `count_above` and a new `average(scores)` into procedures that return values. Use them together: `if average(scores) > 80: …` |
| 5 min | **Exit check:** AP Classroom topic question for 3.2. |

**Day 2 · Procedures that use procedures**

| Time | Activity |
|---|---|
| 40 min | **Build:** a grade-report tool from small procedures: `average`, `highest`, `letter_grade(avg)`, `report(scores)`. Each one is tested on its own before it's combined with the others (incremental development from Lesson 2.1). |
| 10 min | **Exit check:** "Which procedure would you change if the grading scale changed? Why is it only one?" |

**Day 3 · Abstraction manages complexity**

| Time | Activity |
|---|---|
| 30 min | **Refactor:** groups take the messy 60-line program and break it into named procedures, then compare how many lines would need to change for a new requirement before and after. |
| 15 min | **Write:** explain how your procedures manage complexity, using the words modularity, reuse and names. This is practice for the AI Create Project written responses. |
| 5 min | **Exit check:** completion of the written explanation. |

## College Board resource

AP Classroom topic questions for 3.2.

## Assessment

The grade-report tool and the written explanation, both formative. The written explanation is practice for the project's written responses.

## Accessibility and print

- The refactor can be done on paper by circling and naming chunks of code.

## Teacher notes

- Students often print inside a procedure and then try to use the result. Trace the `None` that comes back.
