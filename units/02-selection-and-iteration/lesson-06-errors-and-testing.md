# Lesson 2.6 · Errors and Testing

| | |
|---|---|
| **Unit** | 2 · Building Solutions Using Selection and Iteration |
| **Duration** | 3 periods |
| **CB topic** | 2.6 Errors — LO 2.6.A, 2.6.B |
| **Practices** | 3.D, 3.F, 4.B |
| **AI targets** | [CSP-3](https://ai-ed.omegabluecs.com/cte-ap-csp/#csp-3--code-with-and-without-ai-cb) ([rubric](https://ai-ed.omegabluecs.com/rubrics-ap-csp/#csp-3--code-with-and-without-ai)) |
| **AI type** | Coding assistant, Day 3 only |
| **No-AI alternative** | Printed AI error explanations and test suggestions to check |

## Objectives

Students will be able to:

- tell apart syntax, runtime and logic errors and fix them, using tracing, print statements and error messages (2.6.A)
- write test cases with typical, boundary and invalid inputs, drawn from user stories and user testing (2.6.B)
- use a coding assistant to explain an error or suggest tests, and verify its answer before using it

## Materials

- Python editor; coding assistant (Day 3)
- "Bug zoo": six short programs, two with each error type
- [User stories and test plan](handouts/user-stories-and-test-plan.md) handout

## Safeguards

- Day 3: paste only the class bug zoo code or your own code. Don't paste code that contains personal information.
- AI explanations and AI test cases are checked before they're trusted (Ground Rule 2), and logged.

## Sequence

**Day 1 · Three kinds of errors**

| Time | Activity |
|---|---|
| 5 min | **Warm-up:** "Your calculator app runs but says 2 + 2 = 5. Is that an error?" |
| 15 min | **Mini-lesson:** a **syntax** error breaks the language rules, so the program doesn't run. A **runtime** error crashes the program while it runs (e.g., dividing by zero). A **logic** error runs without crashing but does the wrong thing. Show how to read a Python error message. |
| 25 min | **Bug zoo:** classify and fix all six bugs. Record how each one was found: the error message, tracing or a print statement. |
| 5 min | **Exit check:** AP Classroom topic question for 2.6. |

**Day 2 · Test cases**

| Time | Activity |
|---|---|
| 15 min | **Mini-lesson:** a test case is an input plus the expected output, worked out *before* running. Typical inputs, boundary inputs (the edges, like 0, 100, or an empty string) and invalid inputs (letters where a number is expected). Tests come from user stories. |
| 25 min | **Test plan:** using the handout, write 6 tests for the guessing game from Lesson 2.4, then run them and record the results. Include a name or text input with an apostrophe or accented letters, if the program takes text. |
| 10 min | **Exit check:** "Write one boundary test for a program that accepts ages 13 to 18." |

**Day 3 · AI as a debugging partner**

| Time | Activity |
|---|---|
| 15 min | **Explain the error:** for two bug zoo programs, students write their own explanation first, then ask the coding assistant. Is the AI's explanation right? Is its suggested fix right? |
| 20 min | **AI tests:** ask the coding assistant for test cases for your test-plan program. Check each expected output by hand, and mark each test as correct, wrong, or already in your plan. |
| 10 min | **Log and credit.** |
| 5 min | **Exit check:** "When was the AI's help useful today? When was it wrong?" |

## College Board resource

AP Classroom topic questions for 2.6.

## Assessment

The bug zoo and the test plan are formative. The Day 3 AI verification is CSP-3 evidence, and Lab 2 builds on it.

## Accessibility and print

- Bug zoo programs are short (under 12 lines) and printable.
- Error messages are read aloud and explained in plain language.

## Teacher notes

- Students often read only the last line of an error message. Teach them to find the line number first.
- If the AI's explanations are all correct on Day 3, that's fine. The skill is checking, not catching the AI being wrong.
