# Lesson 2.5 · Algorithm Development

| | |
|---|---|
| **Unit** | 2 · Building Solutions Using Selection and Iteration |
| **Duration** | 4 periods |
| **CB topic** | 2.5 Algorithm Development — LO 2.5.A, 2.5.B |
| **Practices** | 1.A, 2.A, 3.F |
| **AI targets** | [CSP-3](https://ai-ed.omegabluecs.com/cte-ap-csp/#csp-3--code-with-and-without-ai-cb) ([rubric](https://ai-ed.omegabluecs.com/rubrics-ap-csp/#csp-3--code-with-and-without-ai)) |
| **AI type** | Coding assistant, Day 4 only |
| **No-AI alternative** | A printed AI-proposed algorithm to compare against your own |

## Objectives

Students will be able to:

- build algorithms from sequencing, selection and iteration by writing new solutions or by reusing and combining common patterns: max/min, sum/average, divisibility (2.5.A)
- compare algorithms to decide whether they produce the same output and side effects (2.5.B)
- rewrite a `for` loop as an equivalent `while` loop, and the reverse
- check an AI-proposed algorithm against their own

## Materials

- Python editor; coding assistant (Day 4)
- Pattern cards: max, min, sum, average, "is divisible by"

## Safeguards

- Day 4 prompts describe the problem only.
- Students design their own algorithm **before** asking the AI, then log and credit anything they keep.

## Sequence

**Day 1 · Common patterns**

| Time | Activity |
|---|---|
| 5 min | **Warm-up:** "How would you find the tallest person in a line, one person at a time?" |
| 20 min | **Mini-lesson and demo:** the max pattern (keep the best so far), sum and average, and divisibility with `%`. |
| 20 min | **Practice:** using a loop that reads 5 numbers, find the max, the min, the sum and the average. |
| 5 min | **Exit check:** AP Classroom topic question for 2.5. |

**Day 2 · Combine patterns**

| Time | Activity |
|---|---|
| 40 min | **Build:** FizzBuzz-style problems (divisibility plus selection plus iteration), then "count how many test scores are above the average." |
| 10 min | **Exit check:** "Which patterns did you combine?" |

**Day 3 · Same output?**

| Time | Activity |
|---|---|
| 15 min | **Mini-lesson:** two algorithms are equivalent if they give the same output and side effects for every valid input. Rewrite `for i in range(5)` as a `while` loop. |
| 25 min | **Compare sets:** pairs of code segments. Do they always do the same thing? Find an input that shows a difference, or argue that there isn't one. |
| 10 min | **Exit check:** "Rewrite this `while` loop as a `for` loop." |

**Day 4 · Your algorithm vs. the AI's**

| Time | Activity |
|---|---|
| 15 min | **Without AI:** write an algorithm (steps or flowchart, then code) for "find the longest streak of days with at least 30 minutes of reading" from a list of 7 numbers typed in. |
| 15 min | **With AI:** ask the coding assistant for an algorithm. Run both on the same 4 test inputs, including all zeros and all days above 30. Are they equivalent? |
| 10 min | **Decide:** which version will you keep, and why? Credit and log. |
| 10 min | **Exit check:** "Did the AI's algorithm handle every test? If not, which one failed?" |

## College Board resource

AP Classroom topic questions for 2.5.

## Assessment

The pattern practice and the equivalence comparison are formative. The Day 4 comparison is CSP-3 evidence.

## Accessibility and print

- Pattern cards include a worked example in pseudocode and in Python.
- Algorithms can be written as numbered steps instead of a flowchart.

## Teacher notes

- The streak problem is chosen because a typical first attempt, from students or AI, forgets to check the streak after the loop ends. Have a printed AI version with that bug ready in case the live AI gets it right.
