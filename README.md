# Student Tracker

**An offline-first record book for individual teachers** · Product design and data architecture case study

[Teacher walkthrough](case-study/010-how-the-app-helps-teachers.md) · [Offline design](case-study/009-why-offline-first.md) · [Database](database/database.md) · [Teacher guides and exports](guides/README.md)

## What does 14 out of 20 tell a teacher?

Meera has ten minutes before a parent meeting. Asha scored 14/20 on a fractions quiz. Should Meera suggest more practice, walk through a missed step with Asha, or revisit the topic with all of Grade 7A?

The clues sit in different places. The register shows when Asha was absent. The lesson diary says what Meera taught that period. A notebook check shows how far Asha got on her own. Student Tracker brings those records together so Meera can trace one student's week and compare it with the class.

![How a teacher uses attendance, lessons, homework and tests to plan individual support and review the class](assets/teacher-flow.svg)

## From a quiz score to a teaching decision

**For the parent meeting**, Meera finds that Asha missed the explanation in period 2, attended practice in period 5 and left Exercise 4 incomplete. She opens the quiz and asks Asha how she chose a common denominator on question 3. The records suggest a question. Asha's explanation can help identify the difficulty.

**For Monday's lesson**, Meera sees that 24 of 30 students completed the exercise and the class averaged 72% on the quiz. She checks the papers for a shared mistake before choosing between a class demonstration and a smaller practice group.

[Follow Meera's full walkthrough](case-study/010-how-the-app-helps-teachers.md). The classroom figures are fictional and illustrate the workflow. This repository documents the design and its trade-offs. It contains no application source code or measured learning outcomes.

## Three decisions behind the design

| Design question | Decision | What the teacher needs to know |
| --- | --- | --- |
| How can a student change classes without losing history? | [Keep a permanent student profile and create an enrollment for each class](guides/001-years-classes-enrollments.md). | A new roll number belongs to the new enrollment. Previous marks stay with the original class. |
| How can a teacher tell which lesson a student missed? | [Match the class diary to attendance by date and period](guides/005-connected-classroom-records.md). | When a class meets twice in a day, recording the period distinguishes the explanation from the practice session. |
| What happens when classroom Wi-Fi drops? | [Save locally in IndexedDB through Dexie](case-study/009-why-offline-first.md). | Work can continue offline. Switching devices requires a deliberate backup and restore through Google Drive. |

### Moving between phone and laptop

Meera takes attendance on her phone and enters results on her laptop. A restore replaces local records. To avoid losing edits, she backs up the device she just used and restores that copy on the next device before making changes.

![Google Drive backup and restore sequence from phone to laptop and back](assets/google-drive-handoff.svg)

## Explore the records

| Stage | Guides |
| --- | --- |
| Set up the year | [Classes and enrollments](guides/001-years-classes-enrollments.md) |
| Record a lesson | [Attendance](guides/002-attendance-tracking.md) · [Lesson diary](guides/003-lesson-diary.md) · [Homework and tests](guides/004-homework-and-tests.md) |
| Prepare a meeting | [Connected records](guides/005-connected-classroom-records.md) · [Parent–teacher meeting notes](guides/006-ptm-notes.md) |
| Plan the next lesson | [Student analytics](guides/007-student-analytics.md) · [Class analytics](guides/008-class-analytics.md) |

For report formats and privacy checks before sharing, see the [PDF and CSV export guide](guides/README.md).

## Database design

The 12-table schema separates what the teacher taught from what each student did. A lesson belongs to the class. Attendance, submissions, marks and meeting notes connect to individual enrollments.

[Read the schema rationale](database/database.md) · [Open the full diagram](database/database-connections.png) · [View the DBML source](database/database.dbml)

![Student Tracker database relationships across 12 tables](database/database-connections.png)
