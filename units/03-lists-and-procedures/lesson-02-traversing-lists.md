# Lesson 3.2 · Traversing Lists and Searching

| | |
|---|---|
| **Unit** | 3 · Developing with Abstraction Using Lists and Procedures |
| **Duration** | 3 periods |
| **CB topic** | 3.1 Lists — LO 3.1.C |
| **Practices** | 2.B, 3.B |
| **AI targets** | None |
| **AI type** | None |
| **No-AI alternative** | Not needed |

## Objectives

Students will be able to:

- traverse a list with `for item in a_list` and with an index loop, and determine the result (3.1.C)
- use accumulators while traversing: sum, count, max/min, building a new list (connecting to the patterns in Lesson 2.5)
- write a linear (sequential) search, stopping early with a partial traversal

## Materials

- Python editor
- Shuffled deck of numbered cards (for the unplugged search)

## Sequence

**Day 1 · Visit every item**

| Time | Activity |
|---|---|
| 5 min | **Warm-up:** "How would you find the average of everyone's shoe size in this room?" |
| 15 min | **Mini-lesson:** `for item in a_list:` visits each element once. Compare with `for i in range(len(a_list)):` and the exam pseudocode `for item in aList { … }`. |
| 25 min | **Practice:** sum, average, count over a threshold, and max of a list of made-up step counts. |
| 5 min | **Exit check:** AP Classroom topic question for 3.1. |

**Day 2 · Build and filter**

| Time | Activity |
|---|---|
| 40 min | **Practice:** build new lists while traversing. Keep only the passing scores, convert temperatures from °F to °C, and make all names uppercase. Trace each one with a table. |
| 10 min | **Exit check:** "Trace this filter loop for the list [3, 8, 1, 9]." |

**Day 3 · Linear search**

| Time | Activity |
|---|---|
| 10 min | **Unplugged:** a student searches a face-down row of cards for a target number, one card at a time. Count the flips. What's the best case? The worst? |
| 20 min | **Code it:** a linear search that returns where the target is, or a "not found" message, and stops as soon as it finds the target. |
| 15 min | **Test it:** the target first, the target last, the target missing, and an empty list. (Boundary tests from Lesson 2.6.) |
| 5 min | **Exit check:** "How many items does a linear search check, at most, in a list of 200?" |

## College Board resource

AP Classroom topic questions for 3.1.

## Assessment

The trace tables and the linear search tests, both formative.

## Accessibility and print

- The card search is fully unplugged. Trace tables have large-print versions.

## Teacher notes

- The preview framework mentions linear search but not binary search. Mention binary search only as an enrichment idea, and recheck this in the final CED.
- Students often reset the accumulator inside the loop. Trace one example that does this.
