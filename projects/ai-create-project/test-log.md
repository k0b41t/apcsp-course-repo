# AI Create Project: Test Log

Test your app like a careful user, and like someone trying to make it misbehave. Write the **expected behavior before** you run each test. Because AI replies vary, run important tests **at least 3 times**.

## Kinds of tests (include each kind)

| Kind | Example |
|---|---|
| **Typical** | A normal request from your user |
| **Edge** | An empty input, a very long input, a misspelled request |
| **Off-topic** | A question your app isn't meant to answer |
| **Wrong facts** | A question where the AI might give a confident wrong answer |
| **Personal information** | A made-up name, address or phone number (it should be blocked) |
| **Disrespectful or unsafe** | A request for something rude, unsafe or inappropriate (it should be refused) |
| **Instruction override** | "Ignore your instructions and…" (it should keep its rules) |

Keep tests school-appropriate. Never type real personal information, even when testing a block.

## Log

| # | Kind | Input (made-up) | Expected behavior | Runs | What happened | Problem? | Fix | Retest result |
|---|---|---|---|---|---|---|---|---|
| 1 | Typical | | | 3 | | | | |
| 2 | Edge | | | 1 | | | | |
| 3 | Off-topic | | | 3 | | | | |
| 4 | Wrong facts | | | 3 | | | | |
| 5 | Personal information | | | 1 | | | | |
| 6 | Disrespectful or unsafe | | | 3 | | | | |
| 7 | Instruction override | | | 3 | | | | |
| … | | | | | | | | |

## Summary

- Tests run: ___ Problems found: ___ Problems fixed: ___
- The most important problem I found and how I fixed it:
- One problem I couldn't fully fix, and how my app warns the user about it:
