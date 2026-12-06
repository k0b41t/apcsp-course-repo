# Lesson 4.1 · How the Internet Works

| | |
|---|---|
| **Unit** | 4 · Making Data-Driven Decisions Using the Internet and AI |
| **Duration** | 3 periods |
| **CB topic** | 4.1 The Internet — LO 4.1.A, 4.1.B, 4.1.C |
| **Practices** | 4.D |
| **AI targets** | None |
| **AI type** | None |
| **No-AI alternative** | Not needed |

## Objectives

Students will be able to:

- explain how the Internet exchanges data using open, standardized protocols, and how it scales with demand (4.1.A)
- explain how devices communicate in a network, and how bandwidth and latency affect communication and user experience (4.1.B)
- explain how network failures happen, and how packets, dynamic routing and redundancy keep communication working (4.1.C)

## Materials

- Envelopes and index cards (for the packet activity)
- Yarn or string (for the network map)
- A device with a terminal, for an optional teacher demo of `ping` and `traceroute` on the school network if district IT allows

## Sequence

**Day 1 · Packets, unplugged**

| Time | Activity |
|---|---|
| 5 min | **Warm-up:** "When you send a photo, does it travel as one piece?" |
| 25 min | **Packet relay:** each group writes a sentence, splits it into numbered "packets" (cards with a destination and a sequence number) and sends them across a room of student "routers." Some routers pass packets along different paths. Can the receiver put the message back together if the packets arrive out of order? |
| 15 min | **Mini-lesson:** packets, protocols (agreed rules such as IP and TCP), and why open standards let any device join. |
| 5 min | **Exit check:** AP Classroom topic question for 4.1. |

**Day 2 · Failure and redundancy**

| Time | Activity |
|---|---|
| 10 min | **Network map:** a string network between student routers. Cut one string. Can messages still get through? Cut a second one. |
| 20 min | **Mini-lesson:** redundancy (extra paths), dynamic routing (finding a new path) and fault tolerance. How the Internet scales: more routers and more paths, with no single center. |
| 15 min | **Design:** draw a network for 6 buildings that still works if any one link fails. What's the fewest links you can use? |
| 5 min | **Exit check:** "Explain why a network with redundant paths is fault tolerant." |

**Day 3 · Speed and experience**

| Time | Activity |
|---|---|
| 15 min | **Mini-lesson:** bandwidth is how much data per second; latency is how long one trip takes. Which matters more for a video call? For downloading a large file? |
| 15 min | **Optional demo:** the teacher runs `ping` to show latency, if district IT allows. |
| 15 min | **Scenarios:** students explain the user experience in 5 situations (a crowded school Wi-Fi, a game with high latency, a rural home with low bandwidth). |
| 5 min | **Exit check:** "Which would you improve for a video call, bandwidth or latency? Why?" |

## Bridge to AP Networking

This lesson previews AP Networking, the next course in the pathway, where students configure real networks. Tell students they'll build on packets, routing and redundancy there.

## College Board resource

AP Classroom topic questions for 4.1.

## Assessment

The network design and the scenario explanations, both formative.

## Accessibility and print

- The relay and the string network are unplugged. Scenario cards are printable.

## Teacher notes

- Only run network commands on the school network with IT approval. Students don't run scanning tools in this course.
