---
title: "JarGone — Usability Test Protocol"
---

**Group:** Us-Ability
**Members:** Lisa Arduini, Giuseppe Antonio Calvello, Luisa Crivo, Francesca De Pascale
**Prototype under test:** JarGone mobile hi-fi prototype
---

## 1. Goal of the test

We want to find out whether a young remote worker can complete tasks on JarGone without help, where they hesitate or fail, and how usable they judge the app overall. In particular we want to check whether the fixes made after the heuristic evaluation (section 6.d of the report) removed the problems found, identify problems in the design, uncovering opportunities to improve, and learning about the target user’s behavior and preferences.

The test evaluates the app, not the participant.

## 2. Participants

* **Number:** 4.
* **Target:** under 35 full remote workers.
* **Recruitment:** DA COMPLETARE

## 3. Roles

For every session the team assigns the following roles.

| Role | Responsibility |
| --- | --- |
| **Facilitator** | Follows this script word by word, gives the tasks, encourages thinking aloud, answers questions without giving hints, asks the debriefing questions. |
| **Note-taker** | Fills in the observation sheet (Appendix C): path, errors, time, comments, outcome of each task. |
| **Observer / photographer** | Observes without interacting; takes photos (never of faces if the participant prefers) and writes extra notes. |
| **Wizard** | Triggers the simulated events of the prototype (a buddy accepting, a colleague answering, an escalation to an expert) with the demo controls, at the moments listed in section 6. Stays out of the participant's sight. |

TABELLA DA COMPLETARE CON I NOSTRI NOMI

| Session | Participant | Facilitator | Note-taker | Observer | Wizard |
| :-: | --- | --- | --- | --- | --- |
| 1 | P1 | | | | |
| 2 | P2 | | | | |
| 3 | P3 | | | | |
| 4 | P4 | | | | |

## 4. Place, equipment and materials

* **Place:** DA COMPLETARE
* **Device:** Smartphone running the prototype, or an emulator mirrored on screen. The backend runs on a laptop and is reset (`POST /api/demo/reset`) before every session so that all participants start from the same data. A stopwatch is used to measure the time needed for task completion.
* **Recording:** Paper notes, photos, audio and screen recording with consent of the participant.
* **Printed material:** Consent form, task cards, SEQ cards, SUS questionnaire, observation sheet.

## 5. Session script (facilitator)

The facilitator follows this script word by word in every session, so that all participants receive the same instructions.

"Hello, and thank you for coming. We are students at Politecnico di Torino and we are testing a mobile app called JarGone, which helps people who work remotely to ask for help and to interact with their colleagues. The session lasts about 30 minutes. We are testing the app, not you: if something is difficult or confusing, it is the app's fault, not yours, and there are no right or wrong answers. You can stop at any moment, without giving a reason. Some parts of the app, such as the replies of colleagues, are simulated for the test."

*The facilitator hands out the information sheet and the consent form (Appendix A), leaves time to read them, answers any question and collects the signed form.*

"Imagine that you have just installed this app. I will give you seven tasks, one at a time, each on a card. I can read the card aloud, but I cannot explain how the app works, so please do what you would do if I were not here."

"For some tasks I will ask you to think aloud, which means saying out loud what you are looking at, what you are trying to do and what you expect to happen, even if it seems obvious. For other tasks I will ask you to work in silence and to tell me when you think you are done. I will remind you which way applies before each task." 

*When the participant is done wit a task, the facilitator asks the SEQ question ("Overall, how difficult was the task to complete?", from 1, very easy, to 7, very difficult) and the note-taker writes down the answer. Then the next task begins.*

*After the last task:* "Thank you, the tasks are finished. Now I will ask you to fill in a short questionnaire about the app as a whole" *and hand over the SUS (Appendix B).*

*At the end:* "Now I would like to ask you a few questions about what you did and what you thought." *The facilitator asks the questions of Appendix D, one at a time, and adds specific questions based on what the observers noticed ("I saw you go back at this point. What were you thinking?").*

## 6. Tasks, success criteria, methodology and metrics

### Task refinement and decomposition

We refined the three tasks defined in Assignment 2 into seven tasks for the usability evaluation, to translate broad user goals into realistic and actionable tasks that could be evaluated precisely. The refinement preserves the original user goals while allowing us to better identify potential usability issues at specific stages of the user navigation, and collect more meaningful measurements.

The original **Simple task (Resolve a doubt on a topic)** was decomposed into three activities. Task 1 focuses on publishing a question, Task 2 on accepting a colleague's reply as a solution, and Task 3 on answering a colleague's question. While the first two tasks represent the main question-resolution workflow, the third was added to evaluate the complementary process of contributing to colleagues' problem-solving activities.

The original **Moderate task (Match with a suitable support buddy)** was divided into two activities. Task 4 evaluates the process of finding and requesting a suitable Support Buddy, while Task 5 focuses on communicating with the buddy after the matching request has been accepted. This separation allows us to evaluate both the matching mechanism and the subsequent communication experience.

The original **Complex task (Get help from a colleague with a specific expertise when the assigned support buddy cannot resolve a problem)** was operationalized into Task 6. This task evaluates the escalation process, from accepting the specialist's involvement to starting a conversation and obtaining more specific assistance.

Finally, **Task 7 was introduced as an additional task**, not directly derived from the three original scenarios. It evaluates the Plant interface, allowing us to investigate whether users can understand and access information about their team's collective progress and previously resolved questions.


| # | Task | Success criteria | Methodology | Metrics |
| --- | --- | --- | --- | --- |
| 1 | Ask your colleagues about a Microsoft Teams crash | Publishes a question with title, category and description, and it is visible as open among the participant's questions| Silent observation | Success rate (0-100);<br>Critical errors;<br>Non-critical errors;<br>Time on task |
| 2 | A colleague has replied; confirm that your problem has been solved | The question is resolved with the colleague's reply accepted as the solution | Silent observation | Success rate (0-100);<br>Critical errors;<br>Non-critical errors;<br>Time on task |
| 3 | Reply to a colleague's question about technical support | An answer is submitted to a question associated to the category "Technical support" | Silent observation | Success rate (0-100);<br>Critical errors;<br>Non-critical errors;<br>Time on task |
| 4 | Ask an available colleague who knows about onboarding to be your Support Buddy | A match request is submitted to an available support buddy associated to the category Onboarding | Silent observation | Success rate (0-100);<br>Critical errors;<br>Non-critical errors;<br>Time on task |
| 5 | The support buddy has accepted your request; send a message to your support buddy | A message is sent from the chat with the current support buddy | Silent observation | Success rate (0-100);<br>Critical errors;<br>Non-critical errors;<br>Time on task |
| 6 | Your support buddy has suggested a specialist. Discuss with the specialist about your doubt | Accepts the specialist's request and exchanges at least one message | Think-aloud | Success rate (0-100);<br>Critical errors;<br>Non-critical errors; |
| 7 | Find out how many questions your team has solved this month and open one of them | Goes to the plant screen and clicks on a leaf, opening the corresponding question | Silent observation | Success rate (0-100);<br>Critical errors;<br>Non-critical errors;<br>Time on task |

**Wizard**
Task 2: `simulate/colleague-answer`
Task 5: `simulate/accept-buddy`
Task 6: `simulate/escalate-expert`

---

## Appendix A — Informed consent form

We are conducting a usability test of our hi-fi prototype of the JarGone application, as part of a university project of the course HCI Fundamentals, Politecnico di Torino.

You will use a prototype of a mobile app to carry out 7 short tasks, then you will answer a few questions. The session lasts about 30 minutes. The app is a prototype: some parts are simulated.

**Voluntary participation**

* Your participation is completely voluntary.
* You may refuse to answer any question.
* You may withdraw from the interview at any time without any consequences.

**Confidentiality**

* All information you provide will be used only for academic purposes.
* Your name and personal details will remain confidential and will not appear in any reports or presentations.
* Recordings and notes will be stored securely and deleted after the project is completed.

**Declaration.**

* I have freely volunteered to participate in this study.
* I have been informed in advance of the tasks and the procedures that will be followed.
* I have been given the opportunity to ask questions and my questions have been answered to my satisfaction.
* I am aware that I have the right to withdraw my consent and to stop participating at any time, without any consequence.
* My signature below may be taken as affirmation of all the above statements; it was given before my participation in this study.

- [ ] I consent to photographs without showing my face.
- [ ] I consent to photographs showing my face.
- [ ] I consent to audio recording.
- [ ] I consent to screen recording.
- [ ] I do not consent to photographs or recordings.


Name: ____________________ Date: ____________ Signature: ____________________

## Appendix B — Questionnaires

**SEQ (after each task).** "Overall, how difficult was the task to complete?" ☐1 Very easy · ☐2 · ☐3 · ☐4 · ☐5 · ☐6 · ☐7 Very difficult

**SUS (at the end).** Each item: 1 = strongly disagree … 5 = strongly agree.

1. I think that I would like to use this system frequently.
2. I found the system unnecessarily complex.
3. I thought the system was easy to use.
4. I think that I would need the support of a technical person to be able to use this system.
5. I found the various functions in this system were well integrated.
6. I thought there was too much inconsistency in this system.
7. I would imagine that most people would learn to use this system very quickly.
8. I found the system very cumbersome to use.
9. I felt very confident using the system.
10. I needed to learn a lot of things before I could get going with this system.

To calculatethe SUS score of your system:
* Each answer is 1-5 (X)
* For every odd-numbered question, subtract 1 from the score (X-1); e.g., the answer for question 1 is 4, so its score is 4-1 = 3
* For every even-numbered question, subtract the score from 5 (5-X); e.g., the answer for question 2 is 4, so its score is 5-4 = 1
* Sum the scores from even and odd-numbered questions
* Multiply the total by 2.5

## Appendix C — Observation sheet (one per participant)

Participant: ______ 
Date: ______ 
Facilitator: ______ 
Observer: ______
Note-taker: ______
Wizard: ______

| | Task 1 | Task 2 | Task 3 | Task 4 | Task 5 | Task 6 | Task 7 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Start / end time, duration | | | | | | | | |
| Path taken (screens) | | | | | | | | |
| Critical errors | | | | | | | | |
| Non-critical errors | | | | | | | | |
| Hesitations, quotes | | | | | | | | |
| Prompts given | | | | | | | | |
| Success rate (0-100) | | | | | | | | |
| SEQ (1–7) | | | | |

SUS score: _________

## Appendix D — Debriefing questions

1. What was the easiest and the most difficult moment? Why?
2. In your own words, what is the Jar for? And the Pinboard?
3. When you wrote your question, what did you think about being able to publish anonymously? Was it clear?
4. How did you choose the buddy? Did you miss any information?
5. When the expert appeared, was it clear who they were and why they were contacting you?
6. Would you use JarGone in your work? In which situations? What would stop you?
7. (For the facilitator, if observed:) "I saw you [hesitate / go back] at … Can you tell me what you were thinking?"
8. What do you think makes the plant grow?

---
