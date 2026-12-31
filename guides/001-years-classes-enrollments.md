# 001 · Academic years, classes and enrollments

[Case study overview](../README.md) · [Teacher guides](README.md)

**Case study · Student Tracker · IndexedDB schema v3**

A teacher opens Grade 7A in April. The class has the same name as last year's Grade 7A, but most of the students are different. Last year's students have moved up, changed sections or left school. The teacher needs a fresh attendance register and still needs to explain last year's marks at a parent meeting.

The design turns that problem into three questions. **Which school year is this? Which group am I teaching? Who belongs to that group?** Each question has its own page. A fourth page, Students, keeps a reusable profile for each person.

This case study follows an illustrative school year. It describes the current implementation, the trade-offs behind it and proposed improvements. The [database reference](../database/database.md) covers the complete schema and indexes.

## 1. From an empty database to the first register

Meera teaches maths to Grade 7A and 7B. She creates just those two classes in her own register. She can start without a school-wide student list or timetable. Asha is a returning student. Meera already has Asha's profile from Grade 6, but she needs to assign Asha roll number 12 in 7A.

| Page under Manage | What Meera enters | What she can leave out or reuse |
| --- | --- | --- |
| **Academic Years → New Year** | Name `2026–27`, start date 1 April 2026 and end date 31 March 2027 | The status defaults to Unlocked. One year serves both sections. |
| **Classes → New Class** | Select `2026–27` and enter `Grade 7` as the class name. Create separate records for sections A and B. | Section is optional for an undivided class. |
| **Students → New student** | Enter the full name for each new student. Search for Asha first and reuse her profile. | SR number, date of birth, gender and notes are optional. Notes can help distinguish students with the same name. |
| **Enrollments → Grade 7A → Bulk Enrollment** | Select one or more students and enter a roll number for each. Choose **Enroll**. | The selected class supplies the class ID. The app creates active enrollments and generates IDs and timestamps. |

Meera can create student profiles before the year exists. A class needs an unlocked year, and an enrollment needs both a class and a student. Those dependencies explain why a saved profile alone never puts Asha on a register.

**Check the result.** Open **Enrolled Students**, search for Asha or roll number 12, then open Attendance for the same class. Asha should appear in 7A. She should appear in 7B only if Meera also enrolls her there.

## 2. The decision that preserves history

Consider two consecutive years. The IDs below are abbreviated for readability.

| School year | Class record | Student profile | Enrollment | Roll number |
| --- | --- | --- | --- | --- |
| 2026–27 | C1 · Grade 7A | S1 · Asha | E1 | 12 |
| 2027–28 | C2 · Grade 8B | S1 · Asha | E2 | 7 |

An absence recorded against E1 belongs to Grade 7A. A test result recorded against E2 belongs to Grade 8B. A report can follow S1 through both years, or select E1 to answer a question about Grade 7A alone.

```mermaid
erDiagram
    academicYears ||--o{ classes : contains
    classes ||--o{ enrollments : has
    students ||--o{ enrollments : joins
    enrollments ||--o{ attendance : records
    enrollments ||--o{ testResults : receives
    enrollments ||--o{ studentWorkStatus : tracks
    enrollments ||--o{ studentComments : receives
```

This diagram follows the enrollment path. The [full diagram](../database/database-connections.png) also shows class-level records such as lessons, tests and work items.

Putting a single `classId` and `rollNo` on Asha's profile would make today's roster easy to read. Promotion would overwrite the previous assignment. Copying her profile every April would preserve each roster but split her history and require repeated corrections to personal details. A separate enrollment costs an extra lookup and gives every membership a stable ID.

There is a limit to what this preserves. A report that reads Asha's profile today sees her current name. Editing an enrollment's roll number also changes what a later lookup shows for that membership. The model preserves links across years, without taking a snapshot of every field.

## 3. Why the pages work this way

### Academic Years — set the dates for your teaching year

A school year can span two calendar years. The name is a label teachers recognize, while explicit start and end dates describe the school's calendar. Classes reference the year by ID, so correcting its label updates what teachers see wherever the app loads that year.

The class picker uses the lock flag. It can offer multiple unlocked years, which lets Meera prepare next year's classes while finishing this year's reports. Dates alone do not close a year.

**Current limitation.** Locking removes the year from the class form and its classes from unlocked-year lists. The year editor still exposes the status, and the write helpers do not enforce a universal freeze. Treat Lock as a way to control everyday selection. A guaranteed read-only archive would require checks on every affected write.

### Classes — give each teaching group its own record

Grade 7A and 7B can have the same syllabus and different lesson progress, homework and tests. Two class records let Meera record a lesson once for the whole group and assign different work to the other section. Keeping section optional also accommodates a group such as “Math 10”.

The class management page loads classes in unlocked years, including archived classes. The active-class query also filters out archived classes. This distinction supports restoration without making archived groups everyday choices.

**Year-end rule.** Create a fresh class for the next year. The class editor can change the year reference. Reassigning an existing class would carry its roster and linked activities into the new year because they still reference the same class ID.

### Students — enter identity details once

An SR number follows the student. A roll number identifies their place on a particular register. The database generates its own student ID, so the teacher can start without an SR number. Two students can share a name, which makes checking existing profiles especially important before creating another one.

### Enrollments — build and correct a register

Bulk Enrollment supports one student or an entire group. The teacher can search by name or notes, move students into the selected list, remove a mistaken selection and review the count before saving. The form excludes students already selected or present on the loaded roster.

The Enroll button requires a roll number for every selected student. The database type allows a missing roll number, so other write paths cannot assume that every record has one. The roster sorts populated roll numbers numerically where possible, so 2 precedes 10, and puts missing values last.

The pencil action changes roll number or active status. The student name is read-only. Correcting a roll number keeps the enrollment ID and its history intact. Moving a student to another class calls for a separate membership.

## 4. What happens when a teacher opens a roster?

1. The teacher selects a class. The app uses its ID to load the class and academic year.
2. The class ID index identifies all enrollments for that class.
3. The app retrieves student profiles in one batch and matches them to enrollments by student ID. This avoids a separate lookup for every student.
4. Both the roster and the bulk enrollment form use the same list of active memberships, sorted by roll number.
5. When the teacher confirms the selection, the app assigns each new membership its own ID, saves the group together and refreshes the roster.

Sharing the active roster suits attendance and daily classroom work. It makes it harder for Meera to bring a returning student back onto her list. Once Meera marks Asha inactive, the refreshed list hides her. The bulk picker can offer her again because it only knows about active memberships. Selecting her again can create a second enrollment for the same class. The compound index on `[studentId+classId]` supports lookups and permits duplicates.

**Recommended next change.** Give enrollment management an **All / Active / Inactive** filter and let the picker check every membership. When a returning student already has an inactive record, offer to reactivate it. Keep the daily register active-only. Decide whether repeat stays in one class need distinct records before adding a uniqueness constraint.

## 5. Decisions teachers face during the year

| Situation | Action today | Consequence |
| --- | --- | --- |
| Asha's roll number was entered incorrectly | Edit her existing enrollment. | Existing marks and attendance stay linked. |
| Asha transfers from 7A to 7B | Deactivate the 7A membership. Add Asha to 7B only if you teach her there. | The old records remain linked to 7A. The two changes are separate saves. |
| Asha attends an additional subject group | Enroll the same profile in that class too. | Each group has an independent register. |
| Asha returns to 7A after leaving | The current roster hides her inactive membership. Adding her again can split her history across two records. | Reliable reactivation needs the management change described above. |
| Grade 7A finishes for the year | Finish corrections, create next year's classes, enroll returning profiles and lock the old year when ready. | Historical links survive. Select returning students you will teach again. |

## 6. Where the design can grow

These proposals build on the existing IDs. They are future work.

| Priority | Teacher need | Proposed design and acceptance check |
| --- | --- | --- |
| 1 | Recover an inactive student safely | Show inactive memberships and check for conflicts within the write transaction. Reactivating Asha should preserve E1 and leave exactly one active roster entry. |
| 2 | Protect completed years | Check the owning year inside write operations and provide a deliberate reopening flow. A direct link to an old form should respect the lock too. |
| 3 | Reuse a roster next year | Choose a previous group, select students you teach again and review their new roll numbers. Create fresh enrollments in a transaction. Repeating the same import should add no duplicates. |
| 4 | Explain midyear attendance accurately | Track membership start and end dates, with separate intervals for repeat stays. A report should exclude days before a student joined your group and after they left from the attendance denominator. |
| 5 | Produce a multi-year student report | Follow student ID through enrollments, classes and years. Include inactive memberships and group results by year so a transfer never removes earlier work from the report. |

The most useful test for any extension is to return to Meera's April register. Can she prepare Grade 8B, find Asha once, and still explain a Grade 7A absence without changing last year's records?

Next · [Attendance tracking](002-attendance-tracking.md)
