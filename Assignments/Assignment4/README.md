# 1. The project name

JarGone

# 2. The list of the violations for both prototypes (with duplicates merged)

When we merge duplicate violations, we represent the severity as the range min-max severity assigned.

## Desktop version

---

## H1 - Visibility of system status

### 1. H1 Visibility of system status

- **Where:** Task 1, on the "Answer a question" page, I pick a question, write my answer and press "Submit your answer". The problem shows up both in the list of questions and right after submitting.
- **What:** the list of questions does not show whether a question already has answers, how many, or whether it has already been solved. When I submit an answer, the app goes back to the list without any message: I don't know if my answer was saved, where I can read it again, whether the question now counts as solved, or whether others can still answer it.
- **Why:** people who want to answer cannot see which questions already have an answer and which don't, so they may answer questions that are already solved while others stay unanswered. After answering, they don't even know if their help got through. The app should always show the status of each question and confirm when an answer has been sent.
- **Severity:** 3
- **Merged** with other 1

### 2. H1 Visibility of system status

- **Where:** all tasks, whenever I look at the URL at the top of the page, after pressing the Home icon and when I enter one of the sections of the jar.
- **What:** pressing the Home icon takes me to the jar page, but the URL reads "Home > The Jar", as if Home and The Jar were two different pages. Even when I enter "Solved Questions", "My Questions" or "Answer a question", the URL always stays "Home > The Jar".
- **Why:** the URL should tell me which page I am on. Here it names a Home page that does not exist and does not change when I move from one section to another, so it does not help me understand where I am.
- **Severity:** 2

### 3. H1 Visibility of system status

- **Where:** all three tasks, right after sending a question to the jar with "Insert in the Jar", a request to a buddy with "Send request" or a question to an expert with "Ask for knowledge". The same problem then appears in the "My Buddy" section and in the chat with the buddy ("Chat with Marco") when new messages arrive.
- **What:** after "Insert in the Jar" a confirmation appears, but it does not say where or when the answer will arrive, and the app does not notify me when someone replies. After "Ask for knowledge" no message appears at all, and after "Send request" the buddy list does not show that the request is pending. There is no page listing the requests I have sent, and new messages from the buddy have no notification, neither on "My Buddy" nor in the chat.
- **Why:** after asking for help, users don't know if the request went through, whether it was accepted or where the answer will arrive. In Task 3 the question to the expert is the last step, so they cannot even tell whether they have finished.
- **Severity:** 2-4
- **Merged** with other 7

### 4. H1 Visibility of system status, H10 Help and documentation

- **Where:** Insert a question
- **What:** The page says the user's name will be anonymous by default but can be changed. After I changed the setting to show my name, the message stayed unchanged.
- **Why:** The hint text acts as inline help, and it becomes wrong once the setting changes and no longer matches the actual state of the system. The user can believe the question is anonymous when their name is visible to colleagues, which has privacy consequences. The wrong text also makes the setting look unchanged, so users may doubt whether the change was applied.
- **Severity:** 3

### 5. H5 Error prevention, H1 Visibility of system status

- **Where:** Match a buddy
- **What:** It is possible to send invites to multiple colleagues to be buddies, but the prototype doesn't show how invited colleagues are notified or what happens to the other invites once one is accepted. If I invite both Alice and then Bob, and Bob accepts first, it is not clear whether I will be matched with Bob (because he accepted first) or with Alice (because she was my "first" choice).
- **Why:** It is possible to match with only one colleague to be buddies. The UI allows an action the system rule doesn't support and it is not clear to the user what will happen.
- **Severity:** 3

### 6. H1 Visibility of system status, H6 Recognition rather than recall

- **Where:** Match a buddy, receiving side of an invite
- **What:** The app lets users send buddy invites, but there is no place to see invites that were sent to me. There is no notification, list, or pop-up showing that a colleague has invited me or that a response is expected.
- **Why:** The system gives no feedback about a request addressed to the user, so they can't tell that someone is waiting for their answer. A match needs one person to send and the other to respond, so the moderate task can't be completed from the receiving side.
- **Severity:** 4

### 7. H1 Visibility of system status

- **Where:** Complex task - My Buddy > matching results.
- **What:** Topic chips appear near a small filter-style icon, without a clear distinction between selected criteria and suggested topics.
- **Why:** The interface does not clearly communicate which matching criteria are currently active, making it difficult to interpret the candidate results.
- **Severity:** 2

### 8. H1 Visibility of system status

- **Where:** Navigation controls, across different screens and popups.
- **What:** The backward and forward arrows do not clearly indicate when they are enabled or disabled. Moreover, when a popup is open, it is unclear whether the back arrow can be used to return to the Home page or whether it affects the popup itself.
- **Why:** The interface does not provide sufficient visual feedback about the availability and behavior of navigation controls, making it difficult for users to understand which actions are currently possible.
- **Severity:** 2

---

## H2 - Match between system and the real world

### 9. H2 Match between system and the real world

- **Where:** Task 1, The Jar
- **What:** The home page is dominated by a large jar image and the plant, and it is not clear what the jar represents or what it does. The paper slips inside the jar are not interactive and do not communicate anything.
- **Why:** The "jar" has no clear part in how employees normally ask questions at work and is never explained, so the user cannot connect the image to a function.
- **Severity:** 3

### 10. H2 Match between system and the real world

- **Where:** Task 3, Who-Knows-What Map
- **What:** The page is called a "Map" and uses a map icon, but it is a list of experts. When my buddy could not help, it was not obvious that this was the page to go to.
- **Why:** The name does not match the content, so the user cannot know what the page is for before opening it.
- **Severity:** 1-3
- **Merged** with other 3

### 11. H2 Match between system and the real world

- **Where:** Tasks 2 and 3. In Task 2 I open the "Match with a support buddy" page, which lists the buddies, and in Task 3 I open the "Who-Knows-What Map", which lists the experts. The problem lies in comparing the buttons on the two pages.
- **What:** in the buddy list each card has "View details" and "Send request", while the Who-Knows-What Map only has "Ask for knowledge". Both buttons are for asking a colleague for help, but the app does not explain the difference between choosing a buddy and asking a single question to an expert.
- **Why:** labels should say in plain words what will happen. To users, "Send request" and "Ask for knowledge" both mean "ask for help", so it is not clear that the first one picks a buddy (Task 2) and the second sends a question to an expert (Task 3). On top of that, "Map" suggests a map, but it is a list just like the buddy list. In Task 3, when the buddy cannot answer, it is not clear that users should go to the map to ask about the same problem again.
- **Severity:** 2

### 12. H2 Match between system and the real world

- **Where:** Home page, plant progress indicator.
- **What:** The plant progress indicator is positioned next to the option for creating a new question, although it grows when users answer other people's questions.
- **Why:** Despite the explanatory text, its placement may suggest that the plant is associated with asking questions rather than answering them.
- **Severity:** 1

---

## H3 - User control and freedom

### 13. H3 User control and freedom

- **Where:** Task 1, My Questions - Solved Questions tab
- **What:** A question becomes "solved" as soon as it receives one answer. If the answer does not resolve my doubt, I cannot reject it, ask a follow-up or reopen the question. The only option is to insert a new one.
- **Why:** The user has no way to undo or correct the system's decision that the doubt is resolved, which is the goal of the task itself.
- **Severity:** 3

### 14. H3 User control and freedom

- **Where:** Task 2, on the "Match with a support buddy" page, when I press "Send request" on a buddy's card. The "Add a note" pop-up opens, I write a note and send the request.
- **What:** every card in the list has "Send request", so it looks as if you can have several buddies. In fact you can only have one and, once matched, you cannot change it, remove it or add another one. Before sending, the app does not warn that the choice is final, and after sending, the request and its note are not shown anywhere: they cannot be read again, edited or cancelled.
- **Why:** if I choose the wrong buddy, I cannot go back. For a final choice the app should at least warn beforehand, or better let users change it, especially since the buddy is the person users should feel free to ask for help.
- **Severity:** 3
- **Merged** with other 3

### 15. H3 User control and freedom

- **Where:** Insert a question.
- **What:** Tags can only be added but not removed.
- **Why:** The user is limited in the management of tags because they cannot undo or correct a tag.
- **Severity:** 2
- **Merged** with other 1

---

## H4 - Consistency and standards

### 16. H4 Consistency and standards

- **Where:** Insert a question and Answer a question.
- **What:** The cancel button redirects the user back to the homepage.
- **Why:** Cancel normally returns to the previous screen so having it bring the user back to the homepage is unexpected. It is also redundant, since the X button does the same thing.
- **Severity:** 1

### 17. H4 Consistency and standards and H8 Aesthetic and minimalist design

- **Where:** Homepage menu.
- **What:** The first button of the homepage menu ("jar" button) is the homepage itself.
- **Why:** There is no need for this button since there are already other ways to get back to the homepage (e.g., clicking on the name of the application). It is confusing because it seems to be a clickable button to do something else.
- **Severity:** 1

### 18. H4 Consistency and standards

- **Where:** Homepage.
- **What:** The navigation bar at the top of the page seems to be part of the browser and not a way to interact with the application.
- **Why:** It is hard to understand that it is a breadcrumb.
- **Severity:** 2

### 19. H4 Consistency and standards

- **Where:** MyBuddy.
- **What:** The hamburger menu is used to apply filters.
- **Why:** The use of this type of symbol makes it hard to understand that the items that follow are filters.
- **Severity:** 2

### 20. H4 Consistency and standards

- **Where:** Homepage.
- **What:** There is no history of "Ask for knowledge" requests sent by the user.
- **Why:** The user cannot keep track of the requests they have already made and to which colleagues. The application provides a history of previously asked questions, but the same possibility is not available for knowledge requests, which is inconsistent.
- **Severity:** 1

### 21. H4 Consistency and standards

- **Where:** Task 1, The Jar, buttons "Solved Questions / My Questions / Answer a Question"
- **What:** The buttons that lead to the three main sections of the Jar are placed at the bottom of the panel below the jar. I did not notice them first, and the facilitator had to point them out.
- **Why:** On the web, section tabs are conventionally placed at the top of the content. Placing them at the bottom breaks this convention and makes them less visible to the eye.
- **Severity:** 3

### 22. H4 Consistency and standards

- **Where:** Task 1, in two places in the app. On the jar page there is the "Solved Questions" item, while the "My Questions" section has another list also called "Solved Questions" and, next to each of my questions, the pencil to edit it.
- **What:** "Solved Questions" is the name both of the list with all the solved questions in the jar and, inside "My Questions", of the list with only mine. The pencil to edit one of my questions opens the same pop-up used to create a new one ("Insert a Question in the Jar"), with the "Insert in the Jar" button.
- **Why:** the same name should not refer to two different lists, and the same button should not be used both to create and to edit. When I edit, "Insert" makes me think a second question will be created; a button such as "Edit" or "Save changes" would say what actually happens.
- **Severity:** 1-3
- **Merged** with other 4

### 23. H4 Consistency and standards

- **Where:** all tasks, whenever a pop-up opens: the buddy details (from "View details"), "Add a note" when I request a buddy, "Insert a Question in the Jar" when I write a question and "Ask for knowledge" when I ask an expert for help.
- **What:** the pop-ups close in different ways. The buddy details and the question pop-up have both the X and "Cancel", while "Add a note" and "Ask for knowledge" only have the X. "Add a note" comes right after the buddy details, in the same flow, yet it has no "Cancel".
- **Why:** windows of the same kind should have the same buttons in the same place. Otherwise I have to look for the way out every time, and I don't know whether the X and "Cancel" do the same thing.
- **Severity:** 2

### 24. H4 Consistency and standards

- **Where:** all tasks, in three places: the profile icon, the "+" to add a tag when I write a question and, on the jar page, the three items written under the drawing ("Solved Questions", "My Questions", "Answer a Question").
- **What:** the profile icon and the tag "+" look like buttons, but nothing happens when I press them. The profile also shows a different name depending on the screen ("Jhon Doe" on one, no name on another). Meanwhile, "Solved Questions", "My Questions" and "Answer a Question" under the jar are the main functions of Task 1, but they look like plain text and I did not immediately realise they could be pressed.
- **Why:** the way an element looks should make clear whether it can be pressed, as is usual on the web. Here the opposite happens: I try to press things that do nothing and I can't find the ones I need. The name in the profile should also be the same on every screen.
- **Severity:** 2

### 25. H4 Consistency and standards

- **Where:** all tasks, wherever a person's name appears: on my buddy's page, in the open chat with them and in the pop-up that opens when I press "Ask for knowledge" on an expert.
- **What:** the word "Online" sits in the same box as the name and has the same size, so it looks like a surname ("Lucia Online", "Marco Online").
- **Why:** the usual way to show that someone is online is a symbol separate from the name, for example a green dot. Written like this it looks like part of the name, and it is not immediately clear that it shows the person's status.
- **Severity:** 1

### 26. H4 Consistency and standards

- **Where:** Task 3, in the "Who-Knows-What Map", when I look at the experts' cards to choose whom to ask and compare them with the buddy cards I saw in Task 2, on the "Match with a support buddy" page.
- **What:** in the buddy list every card has "View details", which shows how many years the person has worked at the company and what they are expert in. The expert cards in the map are almost identical but this button is missing: to choose whom to ask, I only see the name, the status and two tags.
- **Why:** identical cards should have the same buttons. In Task 2 I get used to "View details"; in Task 3 I look for it and it isn't there, so I have to pick an expert almost at random, exactly when I need a specific skill.
- **Severity:** 2

### 27. H4 Consistency and standards

- **Where:** Home Page, Right Side, Plant Pot
- **What:** The app has a playful feature to water and grow a plant as more questions are answered but it is not clear this is shared across all colleagues.
- **Why:** Other features on the home page are tailored for the logged in user, so this could be confusing.
- **Severity:** 2

### 28. H4 Consistency and standards

- **Where:** Insert a question
- **What:** The app uses "colleague" for any people in the same workplace, except here it says "teammate".
- **Why:** Inconsistent wording for the same people in the application, which can create confusion.
- **Severity:** 1

---

## H5 - Error prevention

### 29. H5 Error prevention

- **Where:** Insert a question.
- **What:** The default (hidden identity) is not visible enough.
- **Why:** The only checkbox is "ask anonymously". There is no description of how the question may be asked in a non-anonymous way, whether it is enough to uncheck the box while logged in or more actions are necessary to insert the user's name. Moreover, the information that anonymity is the default option is barely visible and put at the end of the line of the checkbox. This may cause the user not to notice it and use the default option even when they did not mean to.
- **Severity:** 3

### 30. H5 Error prevention

- **Where:** Who knows what.
- **What:** Too similar to MyBuddy page.
- **Why:** The pages have a very similar appearance despite serving different purposes. This may be confusing for the user and they may accidentally perform an action on the wrong page.
- **Severity:** 2

### 31. H5 Error prevention

- **Where:** Task 1, on the jar page, when I open the "Insert a Question in the Jar" pop-up to write a question and press "Insert in the Jar" to send it.
- **What:** the pop-up does not check anything: I can press "Insert in the Jar" with an empty question and no tags, and the question is added to the jar anyway.
- **Why:** the app should prevent users from sending an empty question. As it is, empty questions can end up in the jar, which defeats the purpose of the app.
- **Severity:** 2

### 32. H5 Error prevention

- **Where:** Task 1, while I am writing a question in the "Insert a Question in the Jar" pop-up, or an answer in "Answer a question", and before sending it I press "Cancel" or the X, or move to another section.
- **What:** if I have already written a question or an answer and I press "Cancel" or the X, or change section, the text is deleted without any warning.
- **Why:** before deleting text that has not been sent yet, the app should ask for confirmation. Losing a question by mistake is especially discouraging for users who already struggle to ask.
- **Severity:** 2-3
- **Merged** with other 2

### 33. H5 Error prevention

- **Where:** Simple task - Edit question > Ask Anonymously.
- **What:** The edit form offers the anonymity setting without explaining the effect of changing it on an already published question.
- **Why:** Before changing a privacy-related setting, users need to understand whether the question's visible attribution will change. Otherwise they may unintentionally reveal their identity or misunderstand the effect of the edit.
- **Severity:** 2

---

## H6 - Recognition rather than recall

### 34. H6 Recognition rather than recall

- **Where:** My questions -> Solved questions
- **What:** There is no indication for newly answered questions.
- **Why:** The user needs to manually check their questions and it is easy to miss new replies as they look the same as the previous questions.
- **Severity:** 2

### 35. H6 Recognition rather than recall

- **Where:** Simple task - Question cards in The Jar and My Questions.
- **What:** The label "View More" opens the full question text, but does not identify what will be displayed, particularly alongside "View Answer".
- **Why:** The user must infer the purpose of the generic action rather than recognize it directly from the label.
- **Severity:** 2

### 36. H6 Recognition rather than recall

- **Where:** Simple task - My Questions > Open Questions.
- **What:** The owner-facing cards do not indicate whether each question was posted anonymously.
- **Why:** Users must remember their earlier privacy choice or reopen the edit form to verify it. Showing the current setting would make this information recognizable at a glance.
- **Severity:** 2

---

## H7 - Flexibility and efficiency of use

### 37. H7 Flexibility and efficiency of use

- **Where:** All tasks - popups
- **What:** Almost every action opens a modal popup. The optional note for a buddy request opens a second popup after the details popup. The chat with the buddy is also a popup covering the page. Success messages like "Question inserted" and "Request sent" must be closed manually with X.
- **Why:** Stacked popups add extra steps and block the rest of the interface.
- **Severity:** 2

### 38. H7 Flexibility and efficiency of use

- **Where:** Task 2, Task 3, search bar
- **What:** Every page shows the same search bar. On the buddy and expert pages, it is not clear whether it searches only the people listed or the whole platform.
- **Why:** An unclear search bar will slow the user down when navigating the website.
- **Severity:** 2
- **Merged** with other 1

### 39. H7 Flexibility and efficiency of use

- **Where:** Moderate task - Buddy chat > Who-Knows-What Map > expert request.
- **What:** The expert-contact form presents a separate note field without a visible way to reuse the context of the unresolved buddy conversation.
- **Why:** When escalating the same problem, the user may have to explain it again. Optional context reuse could reduce this effort while preserving control over private conversation content.
- **Severity:** 2
- **Merged** with other 1

### 40. H7 Flexibility and efficiency of use

- **Where:** Transition from the support buddy chat to the Who-Knows-What Map, Task 3.
- **What:** When the assigned support buddy cannot resolve a problem, there is no direct link from the conversation to the Who-Knows-What Map. Users must navigate to the expert directory separately.
- **Why:** The lack of a direct transition introduces unnecessary navigation steps and interrupts the workflow of finding additional assistance.
- **Severity:** 2

---

## H8 - Aesthetic and minimalist design

### 41. H8 Aesthetic and minimalist design

- **Where:** Homepage.
- **What:** The image of the growing plant is large but provides little information.
- **Why:** The dynamic image of the plant takes up a lot of space on the page but is neither clickable nor very informative.
- **Severity:** 2
- **Merged** with other 1

### 42. H8 Aesthetic and minimalist design

- **Where:** Insert a question.
- **What:** The page is confusing because overloaded with information.
- **Why:** The display of so much information is overwhelming because there is a lot of text of the same size without a clear distinction between essential information, warnings and user selection.
- **Severity:** 2

### 43. H8 Aesthetic and minimalist design

- **Where:** MyBuddy.
- **What:** The tags are displayed at the same size as the user's name.
- **Why:** The tags should be smaller than the main details, e.g. the colleague's name or status.
- **Severity:** 2

### 44. H8 Aesthetic and minimalist design

- **Where:** all tasks, on the main page "The Jar", where the Task 1 actions start.
- **What:** the drawing of the jar and the plant take up most of the screen but cannot be used, while the main actions ("Solved Questions", "My Questions", "Answer a Question") are small and at the bottom of the page.
- **Why:** the more things there are on the screen, the less the important ones stand out. The jar and the plant are only decoration, but they take space away from the three Task 1 actions, which are therefore hard to find.
- **Severity:** 2

### 45. H8 Aesthetic and minimalist design

- **Where:** Match a buddy -> Buddy details pop-up
- **What:** The pop-up has both a "X" and "Cancel" button, and they both close the buddy details.
- **Why:** It is redundant to have two buttons with the same functionality. "Cancel" wording is confusing as it might mean "cancelling the sent buddy request" but it only closes the details page.
- **Severity:** 1-2
- **Merged** with other 1

---

## H10 - Help and documentation

### 46. H10 Help and documentation

- **Where:** MyBuddy and Who knows what.
- **What:** "Send request" does not guide the user in any way. The same applies to "Ask for knowledge".
- **Why:** There are no examples, suggestions or instructions to help the user understand what information they should include. The page only contains an empty text box saying "I…", but does not provide the user with any guidance on how to formulate a request (e.g., how to start the message, an example, a prompt). The lack of documentation may make the user uncertain as to how to proceed.
- **Severity:** 3

### 47. H10 Help and documentation

- **Where:** all tasks, when I press the "?" button found on every screen.
- **What:** pressing "?" opens nothing. The things that exist only in this app, that is the jar, the buddy, the Who-Knows-What Map and the plant with the line "Answer more questions to keep me thriving!", are never explained.
- **Why:** first-time users would need a short explanation of these concepts.
- **Severity:** 1-2
- **Merged** with other 2

### 48. H10 Help and documentation

- **Where:** Complex task - My Buddy > candidate profile and request.
- **What:** Candidate information and a request action are available, but the request screen gives little guidance about the expectations of a buddy relationship.
- **Why:** For a newcomer unfamiliar with this arrangement, concise contextual guidance would help them decide whether to request a match and understand what is expected of them.
- **Severity:** 2
- **Merged** with other 1

---

## HN - Non-heuristic issue

### 49. HN Non-heuristic issue (privacy and anonymity)

- **Where:** Tasks 2 and 3, when I write the note to request a buddy ("Add a note" pop-up) and when I ask an expert a question ("Ask for knowledge" pop-up). The same happens in Task 1 when I answer a question in the jar.
- **What:** when I write a question in the jar, anonymity is on by default and the app reassures me that "your manager will never see who dropped this note". But when I write to the buddy, ask an expert or answer a question, there is no anonymity option and the app does not say who will see my name.
- **Why:** the app is made for people who are afraid of exposing themselves by asking questions, so it must be clear who sees what. The anonymity promised in Task 1 disappears exactly when users expose themselves the most.
- **Severity:** 3

---

## Mobile version

---

## H1 - Visibility of system status

### 1. H1 Visibility of system status

- **Where:** Global header - top navigation bar across Home, Pinboard, Buddies, Chat and Profile screens (all tasks).
- **What:** The notification bell does not display an unread badge or counter on the main screens, even when unread notifications are present in the Notification Center. The filled bell indicator only appears once the user has already opened the Notification Center.
- **Why:** Users are not immediately informed about important updates, such as new answers, accepted buddy requests or colleague chat invitations. They must manually open the Notification Center to discover whether something has happened, which makes it easy to miss relevant updates.
- **Severity:** 2

### 2. H1 Visibility of system status

- **Where:** Buddies - "You already have a pending request" pop-up, button "View request".
- **What:** When the user already has a pending buddy request, pressing "View request" takes them back to the same page containing the list of possible buddies, instead of displaying the request they have already sent.
- **Why:** Users expect to be able to inspect the status and details of their pending request. Returning to the buddy list does not provide the expected information and leaves users uncertain about whether their request has been registered and what its current status is. This may also be a limitation of the paper prototype that should be verified.
- **Severity:** 2

### 3. H1 Visibility of system status

- **Where:** Growing together page - number of answers.
- **What:** The page displays the total number of answers given by the team, but does not specify the time period to which the number refers (e.g. today, this week, this month or overall).
- **Why:** Without a clearly indicated time frame, users cannot correctly interpret the displayed number or understand what progress it represents. The system should explicitly communicate the period associated with the statistic.
- **Severity:** 3

---

## H2 - Match between system and the real world

### 4. H2 Match between system and the real world

- **Where:** Simple Task - Home screen ("Got a question?") and "Explore questions" jar button.
- **What:** Tapping the jar labelled "Explore questions" opens a pop-up asking "What would you like to do?", with two options: "Answer others" and "Check my questions". However, already resolved questions are stored separately in the Pinboard tab.
- **Why:** The label "Explore questions" suggests that users can browse existing questions and solutions. A user looking for an answer to a problem may therefore expect to find resolved questions by tapping the jar, without realizing that these are exclusively available in the Pinboard. The label does not clearly communicate the actual actions available in this section.
- **Severity:** 3

### 5. H2 Match between system and the real world

- **Where:** Simple Task - "Answer published!" confirmation pop-up, after submitting an answer through "Colleagues' questions" → "Answer question".
- **What:** Immediately after publishing an answer to an open question, the confirmation pop-up offers the option "Go to pinboard", alongside "Back to colleagues' questions".
- **Why:** The Pinboard only contains resolved questions, meaning that the author of the question must first accept the submitted answer as a solution. Offering "Go to pinboard" immediately after publishing an answer creates the misleading expectation that the question will already be available there, even though it has not yet been marked as solved.
- **Severity:** 2

### 6. H2 Match between system and the real world

- **Where:** Home - "Swipe to see our growth" text.
- **What:** The text does not specify whose growth is being displayed. The word "our" can refer either to the individual user or to the whole team.
- **Why:** New users may not immediately understand that the progress indicator refers to the collective growth of the team. The interface should use explicit and familiar wording to communicate what the feature represents. A label such as "Swipe to see our team's growth" would make the meaning clearer.
- **Severity:** 1

---

## H3 - User control and freedom

### 7. H3 User control and freedom

- **Where:** Simple Task - "Draft saved!" pop-up after "Ask a question", and Moderate Task - "Request sent!" pop-up after submitting a buddy match request.
- **What:** Both confirmation pop-ups lack a close (X) icon or an explicit action button, such as "OK" or "Continue". This differs from other pop-ups in the application, which provide navigation options such as "Back to home", "Back to Buddies" or "Back to Chats".
- **Why:** Without a clearly visible dismissal control, users may not understand how to close the pop-up or whether it will disappear automatically. This reduces their sense of control and makes navigation less predictable.
- **Severity:** 2

### 8. H3 User control and freedom

- **Where:** Simple Task - My questions → Answers detail; Moderate and Complex Tasks - Your Chats → Giuseppe Verdi chat.
- **What:** Once a question or answer has been published, users have no option to edit or delete it. Similarly, inside the chat with the assigned Support Buddy, the three-dot menu in the top-right corner only offers "View Profile". There is no option to unmatch, change the assigned Support Buddy or close the conversation.
- **Why:** Users have limited control over their previous actions and cannot correct mistakes in published content. Moreover, if the assigned buddy is unsuitable or the relationship is no longer useful, users have no way to change or remove the match. The application should provide options to undo, edit or reconsider important decisions.
- **Severity:** 3

### 9. H3 User control and freedom

- **Where:** Global - Notification Center, accessed through the top-right bell icon.
- **What:** The Notification Center does not provide a back arrow (←) in the header to return to the previously visited screen. Furthermore, none of the bottom navigation tabs is highlighted to indicate the current section.
- **Why:** Users who open notifications while performing a task cannot easily return to where they left off. They must navigate again through the bottom navigation bar, which interrupts their workflow and reduces their sense of orientation.
- **Severity:** 2

### 10. H3 User control and freedom

- **Where:** Pinboard - Category and Filter drop-down menus; Ask a question - Category drop-down menu.
- **What:** The drop-down menus only allow users to select one option at a time. In the Pinboard, users cannot select multiple categories or filters simultaneously, while when creating a question they can assign it to only one category.
- **Why:** Questions may concern multiple topics, and users may want to search for solutions across different categories simultaneously. Restricting users to a single selection reduces flexibility and may force them to repeat searches or choose a category that only partially describes their question. Multi-select options would make both activities more efficient.
- **Severity:** 2

---

## H4 - Consistency and standards

### 11. H4 Consistency and standards

- **Where:** Global - My Profile screen, compared with Support Buddy detail in the Moderate Task.
- **What:** Although the application interface is entirely in English, the department field in My Profile is labelled in Italian ("Dipartimento: IT"), whereas the same field in the Support Buddy detail is labelled in English ("Department: IT").
- **Why:** Mixing languages and using inconsistent labels for the same information breaks the application's internal consistency. This may confuse users, particularly those who do not speak Italian, and makes the interface appear less polished.
- **Severity:** 1

### 12. H4 Consistency and standards

- **Where:** "What would you like to do?" pop-up, displayed after selecting "Explore questions".
- **What:** The button "Answer others" leads to a page titled "Colleagues' questions", while "Check my questions" leads to a page titled "My questions". The first button label does not match the title of its destination page, whereas the second one does.
- **Why:** Navigation labels should be consistent with the names of the pages they lead to, allowing users to predict where an action will take them and confirm that they have reached the correct destination. A label such as "Answer colleagues' questions" would be more consistent and explicit.
- **Severity:** 1

### 13. H4 Consistency and standards

- **Where:** Message request page - buttons "Decline" and "Accept request".
- **What:** The two buttons used to perform opposite actions follow different wording patterns: one is labelled "Decline", while the other is labelled "Accept request".
- **Why:** Buttons representing opposite choices should follow the same naming convention. Using either "Decline request" and "Accept request", or simply "Decline" and "Accept", would make the interface more consistent and improve the clarity of the available actions.
- **Severity:** 1

---

## H5 - Error prevention

### 14. H5 Error prevention

- **Where:** Simple Task - Answer question screen ("Discard" button); Moderate Task - Support Buddy detail ("Cancel request" button).
- **What:** Destructive actions are not handled consistently. When users select "Discard" while writing an answer, the application immediately deletes the content without asking for confirmation. Similarly, selecting "Cancel request" on a pending buddy request immediately cancels it. This contrasts with the "Ask a question" screen, where selecting "Discard" opens a confirmation dialog ("Discard this question? Your changes will be lost"). The same lack of confirmation for discarding an answer and cancelling a buddy request was also independently identified in the second evaluation.
- **Why:** Destructive actions should require confirmation to prevent accidental data loss or unwanted changes. Without a confirmation step, users may lose an answer they have spent time writing or unintentionally cancel a pending buddy request because of a mis-tap. The application should handle equivalent destructive actions consistently.
- **Severity:** 2
- **Merged** with other 2

### 15. H5 Error prevention

- **Where:** Ask a question - "Discard this question?" confirmation pop-up.
- **What:** The confirmation pop-up offers two options, "Cancel" and "Discard", but their meaning may be ambiguous. Both labels can evoke the idea of removing or cancelling something, making it unclear which option closes the dialog while keeping the question and which one permanently deletes it.
- **Why:** The outcome of each action should be immediately understandable. With the current labels, users may hesitate or accidentally discard a question they intended to keep. More explicit labels, such as "Keep editing" and "Discard question", would reduce ambiguity and help prevent mistakes.
- **Severity:** 2

---

## H6 - Recognition rather than recall

### 16. H6 Recognition rather than recall

- **Where:** Simple Task - Pinboard and Colleagues' questions; Moderate Task - Buddies → Choose your Support Buddy.
- **What:** The browsing screens do not provide a keyword search bar, and neither Colleagues' questions nor Buddies offers category or skill filters. Only the Pinboard provides Category and Filter drop-down menus.
- **Why:** When looking for an answer to a specific problem or a buddy with particular skills, users cannot directly search or filter the available options. Instead, they must open multiple sticky notes or buddy profiles individually and rely on memory to compare their content. Search and filtering functions would make information easier to find and reduce the effort required to complete these tasks.
- **Severity:** 3

### 17. H6 Recognition rather than recall

- **Where:** Complex Task - Your Chats → Message Request (Laura Neri) and the resulting Laura Neri chat screen.
- **What:** On the Message Request screen, the application explains that Giuseppe Verdi wants to connect the user with Laura Neri "to help you with your Question", but does not display which question or problem is being escalated. It also provides limited information about Laura's expertise, showing only her Category and Team. Inside the resulting chat, Laura says "I've seen your question", but the original question is neither pinned nor visible. As a result, the user has to start by explaining the problem again.
- **Why:** When a Support Buddy escalates a problem to another colleague, the original question and its context should remain accessible. Without this information, users must remember and re-explain their issue instead of recognizing the context immediately. Showing the original question and the expert's relevant skills would make the transition between colleagues more efficient and understandable.
- **Severity:** 3

---

## H7 - Flexibility and efficiency of use

### 18. H7 Flexibility and efficiency of use

- **Where:** Simple Task - Ask a question screen and "Drag the draft into the jar to post your question" screen.
- **What:** Users cannot publish a question directly from the Ask a question form. They must select "Save as draft", go through the "Draft saved!" confirmation pop-up, manually drag the draft sticky note into the jar on the following screen and confirm the action again through a "Publish your question?" dialog. The second evaluation also identified that the final confirmation step is redundant, since the user has already deliberately saved and dragged the draft into the jar.
- **Why:** Although dragging a question into the jar is a playful interaction that reinforces the application's concept, making it mandatory introduces unnecessary steps and slows down the process. The additional confirmation after dragging is also redundant. A direct "Publish" option on the question form, with the drag interaction retained as an optional alternative or visual feedback, would make the process more efficient, particularly for frequent users.
- **Severity:** 1-3
- **Merged** with other 1

---

## H8 - Aesthetic and minimalist design

### 19. H8 Aesthetic and minimalist design

- **Where:** Simple Task - Pinboard, Colleagues' questions and My questions screens.
- **What:** Questions are displayed in a two-column grid of small sticky-note cards, each containing several pieces of information, including the title, category, date and status or number of answers (e.g. "Microsoft Teams Crash / Technical Support / Resolved").
- **Why:** Displaying too much metadata inside small square cards creates visual clutter and reduces readability on mobile screens. Users may struggle to identify question titles quickly and scan the available content. A cleaner layout with more space for the most relevant information would improve readability and facilitate browsing.
- **Severity:** 2

### 20. H8 Aesthetic and minimalist design

- **Where:** Buddies - "Technical support" label.
- **What:** The "Technical support" label is enclosed in a frame that makes it look like a clickable button, even though it is not interactive.
- **Why:** Users generally expect framed or button-like elements to be tappable. This visual treatment may therefore encourage users to interact with the label and become confused when nothing happens. Decorative elements should be visually distinguishable from interactive controls.
- **Severity:** 1

---

## H9 - Help users recognize, diagnose and recover from errors

### 21. H9 Help users recognize, diagnose and recover from errors

- **Where:** Simple Task - Ask a question screen, validation message displayed when attempting to save an incomplete draft.
- **What:** When required fields are missing, the application displays only a generic banner asking users to complete all fields marked with an asterisk (\*). However, it does not highlight which specific field (Title, Category or Description) has been left empty.
- **Why:** A generic error message does not help users immediately identify the source of the problem. Users must manually inspect the entire form to understand what is missing before they can correct it. Highlighting the specific fields that require attention would make error recovery faster and more straightforward.
- **Severity:** 2

---

## H10 - Help and documentation

### 22. H10 Help and documentation

- **Where:** Global - Home ("Got a question?" and "Growing together"), Pinboard and Buddies screens (all tasks).
- **What:** The application introduces several custom concepts, including the Jar, the Growing together team plant milestone, the Pinboard and the distinction between community Q&A and Support Buddy chats, without providing a help icon (?), onboarding tooltip or brief contextual explanation.
- **Why:** First-time users, particularly newcomers who are the main target audience of the application, may not understand the purpose of these features or when to use each one. The application should provide concise explanations to clarify when users should post a question in the Jar, browse the Pinboard or contact a Support Buddy.
- **Severity:** 2

# 3. Which paper prototype you selected and why. If you decided to move features from one to another, specify which ones and how you plan to do them.

Although both versions present usability issues, we decided to select the **mobile version of JarGone** because, overall, it handles some important aspects of the user experience and task completion more effectively.

One of the main reasons behind our decision is the management of buddy requests and their status. The mobile version provides a clearer distinction between sent requests and assigned buddies, making it easier for users to understand whether a request is still pending. This is particularly important because the buddy-matching process requires an explicit response from the receiving colleague. The desktop evaluation highlighted significant problems in this area, including the absence of a dedicated place to view incoming invitations and insufficient feedback about the status of outgoing requests.

The application's main workflows are related to asking questions, answering colleagues' questions, and requesting help from a buddy or an expert. The mobile prototype organizes these interactions into a more direct and intuitive task-oriented experience.

Moreover, the mobile prototype prioritizes the most relevant content and actions within a more compact interface.

Finally, we considered the issues revealed by the heuristic evaluations of the mobile version addressable through targeted improvements, without having to redesign the overall structure of the application.

We therefore believe that starting from the mobile prototype will allow us to preserve its stronger interaction patterns while using the heuristic evaluation results to improve its weaknesses.

No features were transferred from the desktop prototype to the mobile prototype. The planned improvements are based on the heuristic evaluation of the selected mobile version.

# 4. Medium-fidelity Prototype

The medium-fidelity prototype was developed using Figma and includes two interactive screens:

- Home - Got a question?
- Ask a question

These screens were selected because they represent the main entry point of the application and one of its core functionalities: asking a question.

They are among the most frequently used screens and allow us to address several heuristic violations identified during the evaluation, including issues related to clarity, error prevention, user control and interaction efficiency.

[Access the interactive Figma prototype](https://www.figma.com/proto/TCS1QusmE9a7pFfDHyuJfk/Untitled?node-id=0-1&t=HwwoBVh0kE18Yo9F-1)

### Violations addressed in the medium-fidelity prototype

The following table presents the heuristic violations addressed during the transition from the paper prototype to the medium-fidelity prototype, highlighting the implemented improvements.

| Violation ID | Severity | Affected screens        | Before                                                                                                        | Implemented improvements                                                                                                                                                                                                                                                                                                                     |
| :----------: | :------: | ----------------------- | ------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|    **4**     |    3     | Home - Got a question?  | The _Explore questions_ label on the Jar does not clearly distinguish open questions from resolved questions. | Replaced the label with **Open questions** and added the subtitle _Colleagues' & my questions_, clarifying the content accessible through the Jar.                                                                                                                                                                                           |
|    **6**     |    1     | Home - Got a question?  | The message _Swipe to see our growth_ does not specify whose growth is represented.                           | Replaced the message with **Swipe to see our team's growth**, explicitly referring to collective team progress.                                                                                                                                                                                                                              |
|    **7**     |    2     | Draft saved dialog      | The feedback pop-up does not provide an explicit dismissal action.                                            | Added a **Back to Home** button, allowing users to dismiss the feedback dialog and continue navigating.                                                                                                                                                                                                                                      |
|    **10**    |    2     | Ask a question          | Users can select only one category through a drop-down menu.                                                  | Replaced the drop-down menu with **checkboxes**, allowing multiple category selection. Added the instruction _Select one or more categories_.                                                                                                                                                                                                |
|    **15**    |    2     | Discard question dialog | The _Cancel_ and _Discard_ buttons do not clearly communicate their consequences.                             | Introduced explicit action labels: **Keep editing** and **Delete question**. Added a warning explaining that the operation is irreversible and that changes and saved drafts will be lost.                                                                                                                                                   |
|    **18**    |   1-3    | Home<br>Ask a question  | Publishing a question requires saving it as a draft before dragging it into the Jar.                          | Introduced a **Publish** button that initiates the publication process without requiring the question to be saved as a draft. Draft creation is now optional. Added a dedicated draft-saving dialog and a **My drafts** button with a counter on the Home screen. The drag-and-drop interaction is intentionally retained (see Section 5.2). |
|    **21**    |    2     | Ask a question          | Generic error feedback does not identify which mandatory fields are incomplete.                               | Introduced **field-specific validation**. Incomplete mandatory fields are highlighted with a thicker border and a contextual error message. Publication is prevented until all mandatory fields are completed.                                                                                                                               |

# 5. Plan for the Hi-fi Prototype

Based on the results of the heuristic evaluations, we identified several improvements to be introduced in the high-fidelity prototype of JarGone.

The following plan distinguishes between the planned improvements and the design choices that we decided to preserve.

The violation IDs refer to the numbered list of violations reported in Section 2 under **Mobile version**.

Violations fully addressed in the medium-fidelity prototype are not included in the planned improvements. Partially addressed violations are included where further improvements or design justifications are required.

## 5.1 Planned improvements

| Violation ID | Severity | Affected screens                                  | Before                                                                                                                            | Planned improvements                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| :----------: | :------: | ------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|    **3**     |    3     | Home - Team growth                                | The number of answered questions is displayed without specifying the reference time period.                                       | Introduce a more informative message: _"Your team has answered N questions this week."_                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|    **5**     |    2     | Answer submission pop-up                          | The message _Answer published!_ and the _Go to Pinboard_ button suggest that the answer is immediately available on the Pinboard. | **Title:** _Answer submitted!_<br><br>**Message:** "Your answer has been sent to the question's author. If accepted as the solution, it will appear on the Pinboard."<br><br>**Button:** Keep only _Back to colleagues' questions_.                                                                                                                                                                                                                                                                                                                                                           |
|    **7**     |    2     | Request sent pop-up                               | The confirmation pop-up does not provide an explicit dismissal action.                                                            | Add a _Back to Buddies_ button, allowing users to dismiss the confirmation and continue navigating.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
|    **8**     |    3     | Question details<br>Answer question               | Users cannot edit or delete their previously submitted answers.                                                                   | After submitting an answer, replace the _Answer question_ button with _Edit answer_ and _Delete answer_.<br><br>**Edit answer:** Reopen the Answer question screen with the previously submitted answer and the buttons _Discard changes_ and _Save changes_. The updated answer replaces the previous one and becomes visible to the question's author.<br><br>**Delete answer:** Introduce a confirmation pop-up with _Keep answer_ and _Delete answer_.<br><br>Both operations will include confirmation and success feedback and will only be available while the question is still open. |
|    **8**     |    3     | Support Buddy details                             | Users can submit a match request without being explicitly informed about the constraints of an established match.                 | Introduce a confirmation pop-up before submitting a match request, informing the Smart Worker that:<br>• Only one Support Buddy can be assigned at a time.<br>• Only the Support Buddy can terminate an established match.<br>• The Smart Worker can cancel the request while it is still pending.                                                                                                                                                                                                                                                                                            |
|    **8**     |    3     | My questions<br>Question details<br>Pinboard      | Users cannot delete their previously published questions, regardless of their status.                                             | Introduce a _Delete question_ option available only to the question's author, for both open and resolved questions.<br><br>Before deletion, display a confirmation pop-up with _Keep question_ and _Delete question_, explicitly warning the user that the question and its associated answers will be permanently deleted.<br><br>If the question has already been resolved, it will also be removed from the Pinboard.<br><br>Provide appropriate feedback after successful deletion.                                                                                                       |
|    **9**     |    2     | Notification Center                               | There is no direct way to return to the previously visited screen.                                                                | Add a back arrow to the header, allowing users to return to the previous screen without restarting their navigation flow.                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
|    **10**    |    2     | Pinboard                                          | Users cannot select multiple categories simultaneously.                                                                           | Introduce multi-selection category filters using checkboxes, consistently with the category selection mechanism implemented in the medium-fidelity prototype.                                                                                                                                                                                                                                                                                                                                                                                                                                 |
|    **11**    |    1     | My Profile                                        | The department field is labelled in Italian, inconsistently with the English interface.                                           | Replace _Dipartimento_ with _Department_, ensuring consistent terminology throughout the application.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
|    **12**    |    1     | Jar pop-up                                        | The _Answer others_ button is inconsistent with the destination screen title, _Colleagues' questions_.                            | Rename the button to _Answer colleagues' questions_.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
|    **13**    |    1     | Message Request                                   | The two opposite actions use inconsistent labels: _Decline_ and _Accept request_.                                                 | Standardize the button labels to _Decline_ and _Accept_.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
|    **14**    |    2     | Answer question                                   | Users can discard an answer without confirming the operation.                                                                     | Introduce a confirmation pop-up with _Keep editing_ and _Discard answer_, followed by appropriate feedback.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
|    **14**    |    2     | Support Buddy details                             | Users can cancel a pending match request without confirming their decision.                                                       | Introduce a confirmation pop-up with _Keep request_ and _Cancel request_, followed by feedback confirming the cancellation.                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
|    **16**    |    3     | Colleagues' questions<br>Pinboard                 | Limited search and filtering functionalities make it difficult to find relevant questions.                                        | **Search:** Introduce a search bar that considers question titles, descriptions and tags.<br><br>**Filters:** Add a _Filters_ button next to the search bar, opening a panel with categories represented by checkboxes to allow multiple category selection.                                                                                                                                                                                                                                                                                                                                  |
|    **16**    |    3     | Buddies                                           | Limited search and filtering functionalities make it difficult to identify suitable Support Buddies.                              | **Search:** Allow users to search by name, surname and skills.<br><br>**Filters:** Add a _Filters_ button that opens a panel with selectable categories.                                                                                                                                                                                                                                                                                                                                                                                                                                      |
|    **17**    |    3     | Message Request<br>Expert Chat                    | The Smart Worker cannot consult the description of the problem for which the expert has been involved.                            | Introduce a clickable element labelled _View problem details_, displaying the problem description provided by the assigned Support Buddy.<br><br>Make this information accessible both before accepting the message request and throughout the conversation with the expert.                                                                                                                                                                                                                                                                                                                  |
|    **17**    |    3     | Message Request                                   | The information about the expert is limited to their category and team.                                                           | Display the expert's skills alongside their category and team, helping the Smart Worker understand why that colleague was selected.                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
|    **19**    |    2     | Pinboard<br>Colleagues' questions<br>My questions | The category label contributes to visual clutter within the question cards.                                                       | Remove category labels from question cards while preserving the remaining metadata. Categories will remain accessible through question details and filtering functionalities, while tags will support keyword-based searches.                                                                                                                                                                                                                                                                                                                                                                 |
|    **20**    |    1     | Buddies - Buddy Cards                             | The outline surrounding the category label makes a non-interactive element resemble a button.                                     | Remove the outline and display the category as plain informational text, clearly distinguishing it from interactive elements.                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
|    **22**    |    2     | Help & Information (new screen)                   | Users lack guidance on how to use the application and understand its main features and interaction mechanisms.                    | Introduce a dedicated help screen accessible through the information icon, providing clear explanations of the application's main features, interaction mechanisms and usage rules.                                                                                                                                                                                                                                                                                                                                                                                                           |

## 5.2 Design rationale for contested violations

### Violation 1 - Notification indicators

**Decision: Disregard.**

The prototype already provides different visual states for the notification bell:

- **Outlined bell:** the user is outside the Notification Center.
- **Filled bell:** the user is currently viewing the Notification Center.
- **Indicator next to the bell:** unread notifications are present.
- **Dot next to an individual notification:** the notification has not yet been read.

The existing design already communicates both the user's current location and the notification status. Therefore, no additional modifications are considered necessary.

### Violation 2 - Pending match request management

**Decision: Disregard.**

The _View request_ button redirects the user directly to the profile of the Support Buddy to whom the match request was sent, rather than to the list of available Support Buddies.

Since the Smart Worker can only have one pending match request at a time, introducing a dedicated request management screen would be redundant. The Support Buddy's profile already provides the necessary information and the possibility of cancelling the pending request.

### Violation 8 - User control and freedom

**Decision: Partially addressed.**

Although we will introduce the possibility of deleting published questions and editing or deleting submitted answers, we decided to preserve the following design constraints.

**Published questions and accepted solutions**

Published questions cannot be modified, since changing their content could compromise the consistency between the original question and the answers provided by colleagues.

However, users will be allowed to delete their own published questions, regardless of whether they are open or resolved, preserving their control over previously shared content.

Deleting a question will also remove its associated answers. If the question has already been resolved, it will be removed from the Pinboard.

A confirmation pop-up will explicitly communicate the consequences of deletion to prevent accidental data loss.

Answers accepted as solutions cannot be modified or deleted independently, since doing so would compromise the consistency of the resolved question and its solution.

**Support Buddy relationship**

JarGone aims to promote a continuous support relationship between the Smart Worker and the assigned Support Buddy.

The Support Buddy is conceived as a stable point of reference, providing continuous assistance and encouraging the development of a professional relationship based on trust and familiarity, rather than acting as an occasional contact.

For this reason, only the Support Buddy can terminate an established match. Smart Workers cannot independently terminate the relationship or establish another match while the current one is active.

To prevent uninformed decisions, a confirmation pop-up will explicitly communicate these constraints before submitting a match request. Smart Workers will still be able to cancel their requests while they are pending.

### Violation 9 - Notification Center navigation

**Decision: Partially addressed.**

Although a back arrow will be introduced to allow users to return to the previous screen, we decided not to highlight any item in the bottom navigation bar while the Notification Center is open.

The Notification Center is a cross-sectional feature accessible from different sections of the application, rather than one of the five main navigation sections.

The filled notification bell already communicates the user's current location. Highlighting an unrelated navigation item could instead provide misleading feedback.

### Violation 18 - Question publication efficiency

**Decision: Partially addressed.**

The mandatory draft-saving step has been removed to simplify the question publication process. Users can now initiate the publication process directly from the Ask a question screen without saving their question as a draft.

However, we decided to retain the drag-and-drop interaction, as it represents a distinctive interaction mechanism of JarGone.

Dragging a question into the Jar reinforces the conceptual metaphor of collecting and sharing questions within the team, maintaining consistency with the application's identity and interaction model.

Although this interaction requires an additional step, we consider it a meaningful design choice rather than an unnecessary operation.
