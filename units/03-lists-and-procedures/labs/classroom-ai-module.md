# The Classroom AI Module (`classroom_ai.py`)

Lab 3, the practice project and the AI Create Project all use one classroom procedure, `ask_ai()`. Students treat it like any library (Lesson 3.5): they read its API, call it, and test what comes back.

## Two versions

| Version | When to use it | What it needs |
|---|---|---|
| **Mock** (below) | Always available. Use it for the no-AI path, for testing, and when the AI service is down. | Nothing. It returns saved replies, and nothing leaves the computer. |
| **Live** | Once the district has approved a way for student programs to reach an AI: a district-approved AI service that programs can call, or an open-weight model running on school hardware | The teacher replaces the **body** of `ask_ai()` only. The name, inputs and return value stay the same, so student code doesn't change. That's procedural abstraction (Lesson 3.4) in action. |

**Teacher setup:** confirm with the district which live option is approved, if any, before Lab 3. Never put an access key in student files. If a key is needed, it stays on a teacher-managed server or in the local-model setup. If no live option is approved, the whole unit and the AI Create Project practice work with the mock.

## Mock version

Save this as `classroom_ai.py` in the same folder as the student's program.

```python
"""classroom_ai: the class's AI procedure (mock version).

ask_ai(prompt, instructions="") -> str
    Sends a prompt to the classroom AI and returns its reply as a string.
    Inputs:  prompt       - what the user asked (str)
             instructions - rules the AI should follow, written by the app's builder (str)
    Returns: the AI's reply (str). Replies can differ for the same prompt.
    Side effects: in live mode, the prompt goes to the district-approved AI
    service, which may store it. In mock mode, nothing leaves this computer.

This mock version returns saved replies and needs no AI account or internet.
To go live, the teacher replaces only the body of ask_ai() with a call to the
district-approved AI service or a local model. Student code doesn't change,
because it depends only on the procedure's name, inputs and output.
"""
import random

MODE = "mock"

_SAVED = {
    "study": [
        "Try studying in 25-minute blocks with 5-minute breaks.",
        "Start with the hardest subject while you have the most energy.",
        "Quiz yourself instead of rereading your notes.",
    ],
    "recycle": [
        "Rinse containers before recycling them.",
        "Check your city's rules: not every plastic is accepted.",
    ],
    "math": [
        "17 x 23 = 391.",
        "17 x 23 = 381.",  # a deliberately wrong reply, for practicing output checks
    ],
}
_FALLBACK = [
    "I'm not sure. Can you ask in a different way?",
    "That's outside what I can help with in this class app.",
]


def ask_ai(prompt, instructions=""):
    """Return a reply to prompt. See the module docstring for the full API."""
    if not isinstance(prompt, str) or prompt.strip() == "":
        return "Please type a question."
    text = prompt.lower()
    for keyword, replies in _SAVED.items():
        if keyword in text:
            return random.choice(replies)
    return random.choice(_FALLBACK)
```

## Using it

```python
from classroom_ai import ask_ai

reply = ask_ai("Give me one tip to study for a quiz.",
               instructions="Answer in one sentence. Only give study tips.")
print(reply)
```

The mock ignores `instructions`. A live version passes them to the AI as the app's rules. Either way, students still check the output in their own code, because an AI doesn't always follow its instructions.
