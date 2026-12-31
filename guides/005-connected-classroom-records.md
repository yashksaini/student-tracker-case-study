# 005 · How lessons, attendance, homework and test results connect

[Case study overview](../README.md) · [Teacher guides](README.md)

Asha scored 14 out of 20 on a fractions quiz. Before arranging extra practice, Meera wants to know which explanation Asha heard and which exercises she attempted. The answer comes from comparing four records for Grade 7A.

## Follow one topic across a week

| Date | Teacher action | What Meera learns | Where to verify it |
| --- | --- | --- | --- |
| 12 Aug, period 2 | Record “Fractions · unlike denominators” and take attendance. | Asha was marked Absent for the explanation. | Analytics → Lesson |
| 12 Aug, period 5 | Copy the register, change Asha to Present and record guided practice. | Asha attended a later session that day. | Analytics → Attendance |
| 14 Aug | Review “Fractions · exercise 4” under Manage Submissions. | Asha's work was Incomplete. | Analytics → Work |
| 16 Aug | Enter 14 against Asha on the 20-mark fractions quiz. | The recorded score was 70%. | Analytics → Test |

These entries come from Meera’s own maths lessons and assessments. They give her a question to ask Asha. “Which step did you find difficult when the denominators changed?” They cannot establish that the absence caused the score.

## What connects automatically?

| Records | How the app matches them | Boundary |
| --- | --- | --- |
| Class and student | An enrollment links a student to one class. The class supplies the year. | Another section or year has its own enrollment. |
| Lesson and attendance | For the selected enrollment, the lesson view looks for the same date and period within the class. | A missing period or register can leave a lesson unmatched. Two entries in one slot can show the same mark. |
| Homework and completion | The assignment identifies the task. The enrollment identifies whose status to show. | A missing status can appear as Not Submitted. Check whether marking is complete. |
| Test and result | The test supplies the maximum. The enrollment identifies whose marks to use. | A blank result needs checking before drawing conclusions. |

The lesson comparison depends on matching dates and periods. Changing a lesson's period can change which attendance mark appears beside it. A quiz and an assignment each have their own identity, so changing their titles leaves their existing results connected.

## What the teacher connects

The app has no direct lesson link on homework or tests. Matching names and nearby dates are clues. Use consistent titles such as “Fractions · explanation”, “Fractions · exercise 4” and “Fractions · quiz” to make the sequence easy to find. Include the deadline and quiz day in the report range, even if they fall in the next month.

## Choose the right evidence

| Question | Fastest report | Format |
| --- | --- | --- |
| What did I teach across sections? | Timeline → Lesson → Download Report | PDF |
| Which lessons did Asha miss? | Analytics → Lesson → filter for Absent | PDF |
| Who attended each period? | Attendance → Download Monthly Attendance | CSV |
| Who finished one exercise? | Work → Manage Submissions → Download Work Data | PDF |
| What did everyone score on one paper? | Tests → Manage Results | PDF or CSV |

These are separate reports. For a family meeting, use the individual reports and keep whole-class files out of the meeting materials.

## Design trade-off

Independent records let a teacher take attendance without writing a lesson first, assign work covering several lessons and give a cumulative test. A future topic or unit link could connect several lessons to several assignments and assessments. It should remain optional so teachers can still record a substitute period or an unplanned quiz.

Related · [Database diagram](../database/database-connections.png) · [Attendance](002-attendance-tracking.md) · [Lesson diary](003-lesson-diary.md) · [Work and tests](004-homework-and-tests.md)

Next · [Student-specific PTM notes](006-ptm-notes.md)
