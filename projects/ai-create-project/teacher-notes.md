# AI Create Project: Teacher Notes

## Before March

- [ ] **Official rules:** download the College Board's AI Create Project directions (spring 2027) and link them in the [project README](README.md). Check the milestones, timing and written-response practice against them.
- [ ] **Class time:** schedule at least the class time the College Board requires (to be confirmed in the final CED), plus buffer days.
- [ ] **AI connection:** confirm which live option for `ask_ai()` the district has approved (an approved AI service, or an open-weight/local model on school hardware), and test it from a student account. Keep any access key on a teacher-managed server or in the local-model setup. Never in student files.
- [ ] **Mock fallback:** make sure the mock `ask_ai()` is in the starter folder for outages and for students using the no-AI path. Confirm with the College Board rules whether a mock or local model meets the AI requirement for submission.
- [ ] **Age terms:** recheck the provider's terms for students 13–17 if a live AI service is used.
- [ ] **AP Digital Portfolio:** confirm student access and the April 30 deadline.

## Safeguards to check at each conference

- The app doesn't ask for or store personal information, and its input check blocks common PII.
- The app's instructions include what it should refuse, and the output check has a safe fallback.
- The test log includes unsafe-request and instruction-override tests, all kept school-appropriate.
- Testing stays in class, with classmates as users.
- The AI-use log is up to date, and AI-written code is marked.

## What to look for (CSP-6)

Score with the [CSP-6 rubric](https://ai-ed.omegabluecs.com/rubrics-ap-csp/#csp-6--build-an-ai-application). The AI target rubric is **separate from** College Board scoring. It assesses the pathway target, not the AP score.

- **Proficient:** the app meets a real user need; the test log shows unsafe or unhelpful responses that were found and fixed; responses are useful, safe and respectful.
- Score the student's design, checks, testing and explanations, not the AI's replies.

## If something goes wrong

- **Harmful output during testing:** the student stops and saves the prompt. Review it with the student, strengthen the checks, and report a provider issue through district channels if needed.
- **AI service down:** switch to the mock `ask_ai()`. Student code doesn't change.
- **Academic integrity:** compare the code with the AI-use log and the student's explanations in conference. "Code you can't explain doesn't stay in the program" applies all year.
