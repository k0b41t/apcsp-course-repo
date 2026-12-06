# Lesson 4.5 · AI Algorithm Development

| | |
|---|---|
| **Unit** | 4 · Making Data-Driven Decisions Using the Internet and AI |
| **Duration** | 3 periods |
| **CB topic** | 4.5 AI Algorithm Development — LO 4.5.A, 4.5.B |
| **Practices** | 5.E |
| **AI targets** | [CSP-1](https://ai-ed.omegabluecs.com/cte-ap-csp/#csp-1--how-ai-models-are-built-cb) ([rubric](https://ai-ed.omegabluecs.com/rubrics-ap-csp/#csp-1--how-ai-models-are-built)); assessed in Lab 4 |
| **AI type** | Chat assistant (district-provisioned), Day 2 only |
| **No-AI alternative** | Printed saved responses |

## Objectives

Students will be able to:

- describe the differences between deterministic algorithms (same input, same output, testable against fixed expected results) and probabilistic algorithms (likelihood-based guesses that need broad testing) (4.5.A)
- compare the strengths and limits of rule-based systems (predictable but brittle) and models trained on data (handle complexity, but depend on data quality and are harder to explain) (4.5.B)

## Materials

- Python editor
- Chat assistant (Day 2)
- Spam-or-not message cards (made-up)

## Safeguards

- Day 2 prompts are general and contain no personal information. Students log their AI use.

## Sequence

**Day 1 · Deterministic vs. probabilistic**

| Time | Activity |
|---|---|
| 5 min | **Warm-up:** "Your calculator and a chat assistant both answer questions. How are they different?" |
| 15 min | **Mini-lesson:** a deterministic algorithm always gives the same output for the same input, so you can test it against fixed answers. A probabilistic algorithm makes a likelihood-based guess, like a spam filter or a chat assistant, so you test it broadly and expect some errors. |
| 25 min | **Sort and code:** sort 10 programs and systems as deterministic or probabilistic. Then run the tip calculator from Unit 1 5 times (same output) and a `random.choice` "advice" program 5 times (varies). |
| 5 min | **Exit check:** AP Classroom topic question for 4.5. |

**Day 2 · Rules vs. training**

| Time | Activity |
|---|---|
| 20 min | **Rule-based spam filter:** in Python, write rules (e.g., `if "free money" in message`) and test them on 12 spam-or-not cards. Then try 6 new tricky messages. Where do the rules break? |
| 15 min | **Trained-model comparison:** ask the chat assistant to label the same 6 tricky messages, 3 times each. More accurate? Always the same? Can it explain *why*? |
| 10 min | **Compare:** fill in a strengths and limits table for rule-based vs. trained (predictability, handling new cases, explainability, needing data). |
| 5 min | **Log and exit check:** "When would you choose a rule-based system over a trained model?" |

**Day 3 · Testing each kind**

| Time | Activity |
|---|---|
| 15 min | **Mini-lesson:** testing a deterministic program uses fixed expected outputs (Lesson 2.6). Testing a probabilistic system means many inputs, repeated runs and measuring an error rate. |
| 25 min | **Plan a test:** groups design a test plan for a made-up "homework help" chatbot: how many questions, which kinds, how many repeats, and what counts as a failure. |
| 10 min | **Exit check:** "Why can't one test show that a chatbot is accurate?" |

## College Board resource

AP Classroom topic questions for 4.5. If an AP Classroom AI lab covers 4.5, use it on Day 2 or Day 3.

## Assessment

The comparison table and test plan, both formative. CSP-1 is assessed in Lab 4.

## Accessibility and print

- The spam cards and comparison table are printable. Day 2 works with printed saved responses.

## Teacher notes

- This lesson builds on Lesson 1.4 (rule-based vs. trained, done unplugged) and Lab 1 (probabilistic outputs). Point back to both.
