# Lesson 3.1 · Lists

| | |
|---|---|
| **Unit** | 3 · Developing with Abstraction Using Lists and Procedures |
| **Duration** | 3 periods |
| **CB topic** | 3.1 Lists — LO 3.1.A, 3.1.B, 3.1.D |
| **Practices** | 2.B, 3.B, 3.E |
| **AI targets** | None |
| **AI type** | None |
| **No-AI alternative** | Not needed |

## Objectives

Students will be able to:

- store multiple related values in one variable using a list (3.1.A)
- access, change, add and remove list elements using zero-based indexes, and determine the result (3.1.B)
- explain how a list (data abstraction) manages complexity compared with many separate variables (3.1.D)

## Materials

- Python editor
- [Python and exam pseudocode: lists](handouts/python-and-pseudocode-lists.md) handout
- Numbered cups or index cards (for a physical list)

## Sequence

**Day 1 · Why lists**

| Time | Activity |
|---|---|
| 5 min | **Warm-up:** "Store 30 quiz scores. How many variables would you need?" |
| 15 min | **Physical list:** a row of numbered cups starting at 0, with a card in each. Students act out reading an index, overwriting a value, appending, inserting and removing. What happens to the indexes after an insert? |
| 20 min | **Code it:** `scores = [88, 92, 75]`, `scores[0]`, `len(scores)`, `scores.append(81)`, `scores.insert(1, 99)`, `scores.pop(2)`. Predict the list after each step, then check. |
| 10 min | **Exit check:** AP Classroom topic question for 3.1. |

**Day 2 · Python vs. exam pseudocode**

| Time | Activity |
|---|---|
| 15 min | **Side by side (handout):** both start at index 0. `len(aList)` in Python is `length(aList)` in the pseudocode. **Watch out:** the pseudocode's `aList.remove(j)` removes by **index**, which is Python's `aList.pop(j)`. Python's own `remove(x)` removes by **value**. |
| 25 min | **Trace set:** 8 list programs, half in Python and half in pseudocode. Predict the final list, then check the Python ones. |
| 10 min | **Exit check:** "After `a = [5, 7, 9]`, what is `a` after Python `a.remove(7)`? After pseudocode `a.remove(1)`?" |

**Day 3 · Data abstraction**

| Time | Activity |
|---|---|
| 15 min | **Mini-lesson:** data abstraction means one name for a collection, so code doesn't depend on how many items there are. Show the same program with 5 separate variables and with one list, then change it to 50 items. |
| 25 min | **Practice:** a playlist manager that adds, removes and shows songs, using made-up song titles. |
| 10 min | **Exit check:** "Explain in two sentences how a list makes your playlist program easier to change." |

## Responsible use

A list of names, grades or locations is personal data. All lists in this unit use made-up values. Ask: "If this list held real students' grades, who should be allowed to see it?"

## College Board resource

AP Classroom topic questions for 3.1.

## Assessment

The trace set and the playlist program, both formative.

## Accessibility and print

- The physical-list activity works without devices. The handout includes an index diagram with text labels.

## Teacher notes

- `remove` vs. `pop` is the trap to watch. Point back to the handout every time.
- `IndexError` is a runtime error (Lesson 2.6). Have students cause one on purpose and read the message.
