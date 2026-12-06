# Lesson 4.4 · Data Analysis

| | |
|---|---|
| **Unit** | 4 · Making Data-Driven Decisions Using the Internet and AI |
| **Duration** | 3 periods |
| **CB topic** | 4.4 Data Analysis — LO 4.4.A, 4.4.B, 4.4.C |
| **Practices** | 1.B, 2.B, 3.F |
| **AI targets** | None |
| **AI type** | None |
| **No-AI alternative** | Not needed |

## Objectives

Students will be able to:

- determine what people can learn from analyzing data: cleaning, filtering, aggregating and visualizing to find patterns (4.4.A)
- determine what people can learn from metadata (4.4.B)
- write algorithms and code that analyze data: traverse, apply conditions, update accumulators and check results (4.4.C)

## Materials

- Python editor
- [Cafeteria data set](handouts/cafeteria-data.md) (made-up)
- Graph paper or a district-approved spreadsheet tool

## Sequence

**Day 1 · Clean, filter, aggregate**

| Time | Activity |
|---|---|
| 5 min | **Warm-up:** "What question could the cafeteria answer with a record of every lunch sold?" |
| 15 min | **Clean by hand:** find the problems in the data set: a missing value, an inconsistent spelling ("Pizza" vs. "pizza "), an impossible value. Decide how to fix each one. |
| 25 min | **Code it:** load the data as a list of rows, clean the item names (`.strip().lower()`), skip bad rows, and count sales per item. |
| 5 min | **Exit check:** AP Classroom topic question for 4.4. |

**Day 2 · Questions and charts**

| Time | Activity |
|---|---|
| 35 min | **Analyze:** answer three questions with code (most popular item each day, average sales on rainy vs. sunny days, the item with the most leftovers). Check each answer by hand on a small subset. |
| 10 min | **Visualize:** draw one bar chart, on paper or in the spreadsheet tool. |
| 5 min | **Exit check:** "Name one conclusion the data supports and one it doesn't." |

**Day 3 · Metadata**

| Time | Activity |
|---|---|
| 15 min | **Mini-lesson:** metadata is data about data, such as a photo's time, device and location, or a message's sender and timestamp. It helps sort and group data, and it can reveal more than the content does. |
| 20 min | **Metadata detective:** using only the made-up metadata for 10 of Sam's photos (time, coordinates rounded to a neighborhood, device), what can you learn? Link back to aggregation in Lesson 4.3. |
| 10 min | **Protect:** how do you remove location metadata before sharing a photo? Look up the setting on a school device. |
| 5 min | **Exit check:** "Give one useful and one risky thing metadata can reveal." |

## College Board resource

AP Classroom topic questions for 4.4.

## Assessment

The cleaning decisions, analysis code (checked on a subset) and metadata inferences, all formative.

## Accessibility and print

- The data set is printable as a table. Students can answer the analysis questions by hand.

## Teacher notes

- Students tend to treat "the code ran" as "the answer is right." Require a hand check on a small subset for each answer.
- This lesson's data skills feed straight into the machine learning lessons: models learn from data that has been collected and cleaned the same way.
