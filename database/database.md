# Student Tracker database

[Case study overview](../README.md)

Student Tracker stores an individual teacher’s records locally in IndexedDB through Dexie. Each class represents a group that teacher works with. The teacher can start with a single group and build a personal teaching history across years. The central design decision is to give each student a permanent identity and each class membership its own **enrollment**. This keeps a student's history attached to the class and academic year in which it happened.

![Student Tracker tables and their relationships](database-connections.png)

[DBML diagram file](database.dbml) · [Academic years, classes and enrollments](../guides/001-years-classes-enrollments.md)

## Why use an enrollment ID?

Suppose Asha has roll number 12 in Class 8A. Next year she moves to 9B and gets roll number 7. Her name and date of birth stay on one `students` record. Each class gets its own `enrollments` record with the appropriate roll number.

Asha's Class 8A attendance, comments, marks and homework still point to her 8A enrollment. To view her history across years, start with her student ID and fetch all her enrollments. To build a class roster, start with the class ID and select active enrollments.

## How the tables connect

Each table has a string primary key named `id`. The fields below reference that key. IndexedDB does not enforce foreign keys or cascade changes, so the application is responsible for keeping references consistent.

| Table | References | Why the relationship exists |
| --- | --- | --- |
| `classes` | `yearId` → `academicYears` | A class name can repeat each year while its roster and records remain separate. |
| `enrollments` | `studentId` → `students`, `classId` → `classes` | Students can belong to multiple classes. Each membership has its own roll number and active status. |
| `attendance` | `enrollmentId` → `enrollments`, `classId` → `classes` | Teachers can retrieve one student's attendance or a whole class register for a period. |
| `classLessons` | `classId` → `classes` | A topic is recorded once for the class, regardless of how many students attended. |
| `studentComments` | `enrollmentId` → `enrollments`, `templateIds[]` → `commentTemplates` | A comment belongs to one enrollment and can reuse several labels. Each label can appear on many comments. |
| `tests` | `classId` → `classes` | The test date and maximum marks are shared by the class. |
| `testResults` | `testId` → `tests`, `enrollmentId` → `enrollments` | Each result stores the marks earned by one enrolled student. |
| `workItems` | `classId` → `classes` | The teacher defines homework or classwork once for the class. |
| `studentWorkStatus` | `workItemId` → `workItems`, `enrollmentId` → `enrollments` | Completion, points and remarks can vary by student. |

## Why `isDeleted` uses `0 | 1`

**IndexedDB can store booleans, but it cannot use them as index keys.** Numbers are valid keys. Using `0` for false and `1` for true lets Dexie query a flag directly through an index.

For example, the student list looks up `isDeleted = 0` directly in the index. With a boolean flag, the app would have to read each student and check the flag individually unless another index narrowed the search. Mixing the two formats would also cause trouble. A student saved with `false` would be missing from the lookup for numeric `0`.

| Flag | Tables | 0 | 1 | Indexed |
| --- | --- | --- | --- | --- |
| `isDeleted` | `students`, `classes` | Visible | Soft-deleted | Yes |
| `isActive` | `enrollments` | Inactive | Active | Yes |
| `isLocked` | `academicYears` | Unlocked | Locked | Yes |
| `isArchived` | `commentTemplates` | Available | Archived | Yes |
| `isPrivate` | `studentComments` | Non-private | Private | No |

`isPrivate` follows the same numeric convention. Analytics filters comments by privacy after loading them.

### Why keep deleted records?

Setting `isDeleted` to `1` hides a student or class from lists that check the flag while preserving the record for historical lookups. Deactivating an enrollment separately lets a teacher remove a student from one roster without deleting the student from every class.

These flags operate independently. A query that counts active enrollments does not automatically exclude deleted students or classes. A report that needs both conditions must check both.

## Why attendance stores both IDs

Although an enrollment already identifies its class, storing `classId` on attendance lets the teacher load a register with one indexed query.

The trade-off is that each write must keep `attendance.classId` equal to the enrollment's `classId`. The same consistency rule applies when pairing an enrollment with a test or work item from a class.

### Which combinations must be unique?

Dexie uses brackets for compound indexes and an `&` prefix for uniqueness. The distinction matters when writing records.

| Index | What it allows |
| --- | --- |
| `&[enrollmentId+date+period]` | Only one attendance record per enrollment, date and period. Another period on the same day is allowed. |
| `[classId+date+period]` | Many students can appear in the same register. |
| `[studentId+classId]` | Supports membership lookups. Multiple enrollments for the same pair are possible. |
| `[enrollmentId+testId]` and `[enrollmentId+workItemId]` | Support result and work lookups. The database permits duplicate pairs. |

Version 1 limited attendance to one entry per enrollment per day. Version 2 added periods and assigned older records the value `"-1"` when the period was missing. Version 3 keeps the version 2 indexes and normalizes numeric `-1` to the string `"-1"`. IndexedDB treats numbers and strings as different keys, so period lookups should use strings consistently.
