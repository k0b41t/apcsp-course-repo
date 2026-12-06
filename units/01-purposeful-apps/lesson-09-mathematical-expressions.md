# Lesson 1.9 · Mathematical Expressions

| | |
|---|---|
| **Unit** | 1 · Creating Purposeful Apps and Programs |
| **Duration** | 3 periods |
| **CB topic** | 1.7 Mathematical Expressions — LO 1.7.A, 1.7.B |
| **Practices** | 1.A, 2.A, 3.A, 4.C |
| **AI targets** | [CSP-3](https://ai-ed.omegabluecs.com/cte-ap-csp/#csp-3--code-with-and-without-ai-cb) ([rubric](https://ai-ed.omegabluecs.com/rubrics-ap-csp/#csp-3--code-with-and-without-ai)) |
| **AI type** | Coding assistant, Day 3 only |
| **No-AI alternative** | Printed AI-generated test cases to check |

## Objectives

Students will be able to:

- write code with arithmetic expressions, the order of operations, integer division and modulo, and determine the result (1.7.A)
- generate random integers and determine the possible values (1.7.B)
- design simple test cases, and check test cases written by AI

## Materials

- Python editor; coding assistant (Day 3)
- Expression tracing sheet

## Safeguards

- Students credit and log any AI-suggested code or test cases they keep.
- AI-generated test cases are checked by hand before anyone trusts them.

## Sequence

**Day 1 · Operators**

| Time | Activity |
|---|---|
| 5 min | **Warm-up:** "Is it 7 or 9? `1 + 2 * 3`" |
| 15 min | **Mini-lesson:** `+ - * /`, order of operations, `//` (integer division) and `%` (modulo, the remainder). Uses for modulo: even or odd, and wrapping around (minutes past the hour). |
| 25 min | **Practice:** trace 10 expressions on paper, then check them in Python. Then write a minutes → hours-and-minutes converter. |
| 5 min | **Exit check:** AP Classroom topic question for 1.7. |

**Day 2 · Randomness**

| Time | Activity |
|---|---|
| 10 min | **Mini-lesson:** `import random` and `random.randint(a, b)`, which returns an integer from a through b *inclusive*, like `random(a, b)` in the redesigned exam pseudocode. |
| 25 min | **Practice:** a dice roller, a "pick a random study break activity" program, and a predict question: what values can `random.randint(1, 6) + random.randint(1, 6)` produce? |
| 10 min | **Connect to AI:** randomness is part of why AI gives different outputs (Lesson 1.4). Ask: "When is random behavior useful? When is it a problem?" |
| 5 min | **Exit check:** "List every possible value of `random.randint(3, 7) * 2`." |

**Day 3 · Testing, with and without AI**

| Time | Activity |
|---|---|
| 15 min | **Without AI:** write a tip calculator (bill and tip percent → tip and total). Write 3 test cases by hand, with the expected output worked out first. |
| 20 min | **With AI:** ask the coding assistant for 5 test cases. Check each one by hand. Are any expected outputs wrong? Did it miss any edge cases (0% tip, a very large bill, a bill with cents)? |
| 10 min | **Credit and log.** |
| 5 min | **Exit check:** "Did the AI's tests find anything yours missed? Did any of them have a wrong expected answer?" |

## College Board resource

AP Classroom topic questions for 1.7.

## Assessment

The converter, the dice-range predictions and the test-case check, all formative. They feed the CSP-3 evidence for the mini app project.

## Accessibility and print

- A printed operator reference is available, and calculators are allowed for checking.
- The tip calculator can be done on paper with a calculator.

## Teacher notes

- Make sure the AI-checking step happens. AI test cases sometimes have wrong expected answers, especially with rounding. If the live AI's cases are all correct, hand out a printed set that includes one wrong case.
- Students who also take math can link modulo to clock arithmetic.
