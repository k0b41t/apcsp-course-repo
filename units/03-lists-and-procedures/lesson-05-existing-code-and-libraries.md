# Lesson 3.5 · Using Existing Code and Libraries

| | |
|---|---|
| **Unit** | 3 · Developing with Abstraction Using Lists and Procedures |
| **Duration** | 3 periods |
| **CB topic** | 3.3 Using Existing Code and Libraries — LO 3.3.A |
| **Practices** | 2.C, 3.F, 4.B, 4.C, 5.B |
| **AI targets** | [CSP-3](https://ai-ed.omegabluecs.com/cte-ap-csp/#csp-3--code-with-and-without-ai-cb) ([rubric](https://ai-ed.omegabluecs.com/rubrics-ap-csp/#csp-3--code-with-and-without-ai)) |
| **AI type** | Coding assistant, Day 3 only |
| **No-AI alternative** | A printed set of AI library suggestions to check |

## Objectives

Students will be able to:

- build programs with libraries and existing code segments (3.3.A)
- read an API's documentation to find a procedure's inputs, outputs and side effects
- check reused code for trustworthiness, licensing and compatibility, and test it with typical and boundary inputs
- check a coding assistant's library suggestions before using them

## Materials

- Python editor with the standard library (`random`, `math`, `statistics`, `datetime`)
- [Checking a library before you use it](handouts/library-checklist.md)
- [Reuse and attribution guide](../02-selection-and-iteration/handouts/reuse-and-attribution-guide.md) from Unit 2

## Safeguards

- **No installing packages without teacher approval.** Use the Python standard library and teacher-approved packages only. Coding assistants sometimes suggest packages that don't exist, or that look like a real package but aren't. Installing them can be a security risk.
- Students credit and log any AI suggestion they keep.

## Sequence

**Day 1 · Libraries and APIs**

| Time | Activity |
|---|---|
| 5 min | **Warm-up:** "You've already used `random.randint`. Who wrote it? How did you know how to use it?" |
| 15 min | **Mini-lesson:** a library is a set of prewritten procedures. Its API tells you what each procedure takes as input, what it returns and any side effects. Read the documentation for `statistics.mean` and `statistics.median`. |
| 25 min | **Practice:** rewrite the grade report from Lesson 3.4 using `statistics`, then test it with an empty list. What happens? Read the documentation to find out why. |
| 5 min | **Exit check:** AP Classroom topic question for 3.3. |

**Day 2 · Trust and test reused code**

| Time | Activity |
|---|---|
| 15 min | **Checklist:** walk through the library checklist: documentation, trustworthiness, license, compatibility and testing. |
| 25 min | **Evaluate:** groups get three code snippets "found online" (prepared by the teacher), each with a problem: no license, a subtle bug at a boundary, or written for an old Python version. Score each one with the checklist, then test it. |
| 10 min | **Exit check:** "Which snippet would you use, and what would you change first?" |

**Day 3 · AI suggestions, checked**

| Time | Activity |
|---|---|
| 15 min | **Ask:** "What Python library could I use to [task]?" for two tasks the teacher gives. Record what the coding assistant suggests. |
| 20 min | **Check:** is each suggestion in the standard library or the approved list? Does the documentation say what the AI said it does? Test it before trusting it. Mark any suggestion that's wrong, out of date or doesn't exist. |
| 10 min | **Credit and log.** |
| 5 min | **Exit check:** "Name one risk of installing a package an AI suggested without checking it." |

## College Board resource

AP Classroom topic questions for 3.3.

## Assessment

The checklist scoring and the AI-suggestion check, both formative. The Day 3 check is CSP-3 evidence (verifying AI output).

## Accessibility and print

- Snippets and the checklist are printable. Documentation excerpts are provided as plain-text printouts.

## Teacher notes

- Prepare the Day 3 printed set to include one non-existent package name, so the "check it exists" step always has something to catch.
- This lesson leads into Lab 3, where students use the classroom AI procedure as a library with its own API.
