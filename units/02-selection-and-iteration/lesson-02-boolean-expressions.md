# Lesson 2.2 · Boolean Expressions

| | |
|---|---|
| **Unit** | 2 · Building Solutions Using Selection and Iteration |
| **Duration** | 3 periods |
| **CB topic** | 2.2 Boolean Expressions — LO 2.2.A, 2.2.B, 2.2.C |
| **Practices** | 2.A, 3.A |
| **AI targets** | None |
| **AI type** | None |
| **No-AI alternative** | Not needed |

## Objectives

Students will be able to:

- identify Boolean expressions in code and explain how they control a program's behavior (2.2.A)
- write and evaluate relational expressions with `==`, `!=`, `>`, `<`, `>=`, `<=` (2.2.B)
- write and evaluate logical expressions with `and`, `or`, `not`, using parentheses to group (2.2.C)

## Materials

- Python editor
- True/false paddles or cards
- Truth table sheet

## Sequence

**Day 1 · True or false**

| Time | Activity |
|---|---|
| 5 min | **Warm-up:** "Is it true that 7 > 3? That 'cat' == 'Cat'?" |
| 15 min | **Mini-lesson:** a Boolean value is `True` or `False`. Relational operators compare two values. Watch out: `=` assigns a value, while `==` compares two values. |
| 25 min | **Paddle drill:** the teacher shows an expression and the class holds up True or False, then checks in Python. Include strings (`"a" < "b"`) and mixed cases. |
| 5 min | **Exit check:** AP Classroom topic question for 2.2. |

**Day 2 · and, or, not**

| Time | Activity |
|---|---|
| 15 min | **Truth tables:** fill in tables for `and`, `or` and `not`, then for compound expressions. |
| 25 min | **Real rules as Booleans:** translate rules into Python expressions. "A student can join the robotics trip if they returned the form and (their grade is at least 70 or they have a teacher waiver)." Test each one with several values. |
| 10 min | **Exit check:** "Write an expression that's True only when `x` is between 1 and 10, inclusive." |

**Day 3 · Practice and pseudocode**

| Time | Activity |
|---|---|
| 15 min | **Compare to the exam pseudocode:** the redesigned exam pseudocode uses the same lowercase `and`, `or`, `not` and the relational operators `==`, `>`, `<`, `>=`, `<=`. The framework preview doesn't list a not-equal operator, so practice writing `not (a == b)` as well as Python's `!=`, and check the final reference sheet in spring 2027. |
| 25 min | **Trace set:** 12 mixed expressions, traced on paper and then checked. |
| 10 min | **Exit check:** "Explain why `not (a and b)` can be True even when `a` is True." |

## Responsible use

When students write real rules as Boolean expressions on Day 2, ask: *Who wrote this rule? Who does it leave out?* Example: a waiver exists for students who can't meet the grade requirement. What if a program didn't include it? This sets up the fairness discussion in Lesson 2.3.

## College Board resource

AP Classroom topic questions for 2.2.

## Assessment

The paddle drill, truth tables and trace set are all formative.

## Accessibility and print

- Paddles can be replaced with a thumbs up or down, or with written answers.
- Truth table sheets have high-contrast, large-print versions.

## Teacher notes

- The most common error is `x > 1 and < 10`. Students must repeat the variable on both sides of `and`.
- Python's chained comparisons (`1 <= x <= 10`) are fine, but students should also be able to write the long form for the exam.
