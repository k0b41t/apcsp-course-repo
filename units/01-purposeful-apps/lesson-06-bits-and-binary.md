# Lesson 1.6 · Bits and Binary

| | |
|---|---|
| **Unit** | 1 · Creating Purposeful Apps and Programs |
| **Duration** | 3 periods |
| **CB topic** | 1.4 Binary Representation — LO 1.4.A, 1.4.B |
| **Practices** | 4.D |
| **AI targets** | None |
| **AI type** | None |
| **No-AI alternative** | Not needed |

## Objectives

Students will be able to:

- explain how computers store and process data as bits, and how abstraction and encodings turn bits into numbers, text, images and sound (1.4.A)
- convert between binary and decimal for small whole numbers
- explain why numbers stored in a limited number of bits can give inaccurate results: overflow and round-off errors (1.4.B)

## Materials

- Binary place-value cards (1, 2, 4, 8, 16, 32, 64, 128), one set per pair
- Python editor
- Pixel grid sheets (8×8)

## Sequence

**Day 1 · Counting in binary**

| Time | Activity |
|---|---|
| 5 min | **Warm-up:** "A light switch has two states. How many different patterns can 3 switches make?" |
| 15 min | **Binary cards:** pairs flip cards face-up or face-down to make the numbers 5, 13, 42 and 200. Name the idea: each card is a bit, and 8 bits make a byte. |
| 20 min | **Practice:** decimal ↔ binary conversions, with a check in Python: `print(bin(42))` and `print(int("101010", 2))`. |
| 10 min | **Exit check:** "What's the largest number 8 bits can store? What about 9 bits?" |

**Day 2 · Bits mean whatever we decide**

| Time | Activity |
|---|---|
| 10 min | **Same bits, different meaning:** the bits `01000001` can be the number 65 or the letter "A". Try `print(chr(65))` and `print(ord("A"))`. |
| 20 min | **Pixel grids:** students encode a black-and-white 8×8 image as 8 rows of bits and trade with a partner to decode it. Discuss how color and sound use more bits per pixel or sample. |
| 15 min | **Mini-lesson:** abstraction. Users see text, pictures and songs, never bits. Encodings are agreements about what the bits mean. |
| 5 min | **Exit check:** AP Classroom topic question for 1.4. |

**Day 3 · When bits run out**

| Time | Activity |
|---|---|
| 10 min | **Overflow, unplugged:** a 4-card counter (bits for 1, 2, 4, 8) counts up past 15. What happens? Connect it to a car odometer rolling over. |
| 15 min | **Round-off in Python:** `print(0.1 + 0.2)` gives `0.30000000000000004`. Why? Some fractions can't be stored exactly in binary. Then `print(0.1 + 0.2 == 0.3)`. |
| 15 min | **Discuss:** Python integers can grow to any size (`print(2**100)`), but many languages and devices use a fixed size. Where could round-off or overflow matter? (Money, sensors, game scores.) |
| 10 min | **Exit check:** "Explain one way limited bits can make a result wrong." |

## College Board resource

AP Classroom topic questions for 1.4.

## Assessment

Exit checks and the pixel grid trade, both formative. The Unit 1 Progress Check covers this topic.

## Accessibility and print

- Binary cards and pixel grids are tactile and print-ready. A large-grid version is available.
- Every Python check also works on paper.

## Teacher notes

- Students confuse "8 bits can store 256 values" with "the largest value is 256." Use the cards to show that the values run from 0 to 255.
- Keep floating point light: the AP goal is knowing that round-off happens and why, not knowing the IEEE format.
