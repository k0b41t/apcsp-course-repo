# Lesson 4.6 · Machine Learning: Training and Testing

| | |
|---|---|
| **Unit** | 4 · Making Data-Driven Decisions Using the Internet and AI |
| **Duration** | 3 periods |
| **CB topic** | 4.7 Machine Learning — LO 4.7.A |
| **Practices** | 3.F, 5.E |
| **AI targets** | [CSP-1](https://ai-ed.omegabluecs.com/cte-ap-csp/#csp-1--how-ai-models-are-built-cb) ([rubric](https://ai-ed.omegabluecs.com/rubrics-ap-csp/#csp-1--how-ai-models-are-built)); assessed in Lab 4 |
| **AI type** | None (Lab 4 follows this lesson) |
| **No-AI alternative** | Not needed |

## Objectives

Students will be able to:

- explain how data and probabilistic algorithms shape what machine learning produces (4.7.A)
- explain why data is split into training, validation and test sets, so models are checked on data they haven't seen
- explain overfitting (a model that doesn't generalize)
- explain how a threshold trades false positives against false negatives

## Materials

- "Human classifier" image cards: 40 printed pictures of fruit at different ripeness levels
- Python editor (Day 3)

## Sequence

**Day 1 · Learn from examples**

| Time | Activity |
|---|---|
| 5 min | **Warm-up:** "How did you learn to tell if a banana is ripe? Did anyone give you a rule?" |
| 25 min | **Human classifier:** groups get 20 labeled cards (training set) and write down the patterns they notice. Then they label 10 unlabeled cards (test set). The teacher reveals the answers. What's the accuracy? |
| 15 min | **Mini-lesson:** training data, labels and a test set. Why you must test on data the model never saw. A validation set is used while tuning, so the test set stays truly unseen. |
| 5 min | **Exit check:** AP Classroom topic question for 4.7. |

**Day 2 · Overfitting**

| Time | Activity |
|---|---|
| 15 min | **Memorizer vs. learner:** one student memorizes the exact 20 training cards ("card 7 is ripe"); another learns general patterns. Who does better on new cards? |
| 15 min | **Mini-lesson:** overfitting is when a model learns the training data too exactly, including its quirks, and fails on new data. More data and more varied data help. |
| 15 min | **Practice:** given made-up accuracy results (high on training, low on test), diagnose the problem and suggest a fix. |
| 5 min | **Exit check:** "Why is 100% accuracy on training data not good news by itself?" |

**Day 3 · Thresholds and errors**

| Time | Activity |
|---|---|
| 15 min | **Mini-lesson:** a model gives a likelihood (e.g., 0.72 spam). A threshold turns it into a decision. A false positive is a real message marked spam; a false negative is spam that gets through. |
| 25 min | **Code it:** given a list of (score, true label) pairs for 20 made-up messages, write a procedure that counts false positives and false negatives at a given threshold. Try thresholds 0.3, 0.5 and 0.8. |
| 10 min | **Decide:** for a spam filter, which error is worse? For a medical screening tool? Connect to choosing the level of automation (Lesson 1.5). |

## College Board resource

AP Classroom topic questions for 4.7.

## Assessment

The diagnosis practice and the threshold code, both formative. CSP-1 is assessed in Lab 4.

## Accessibility and print

- The image cards have text descriptions on the back for students with visual impairments.

## Teacher notes

- Fruit ripeness avoids any images of people. Keep all classifier examples about objects.
