# 002 · Attendance tracking

[Case study overview](../README.md) · [Teacher guides](README.md)

Meera teaches Grade 7A twice on 12 August. Asha misses period 2 and arrives for period 5. A single mark for the day would lose half the story. Student Tracker records each student's status separately for each date and period.

Each mark describes one of Meera’s teaching periods. Asha’s absence from maths in period 2 says nothing about her attendance in other subjects that day.

## What a teacher can do

| Task | Where to go | Result |
| --- | --- | --- |
| Take the register | Attendance → class → Attendance | Save one period or several with identical marks. |
| Reuse a register | Saved row → Copy Attendance | Start with the same students and marks on the same date. |
| Check or correct a period | Row menu → View Attendance or Edit Attendance | Review individual marks or correct the saved register. |
| Find a past register | Timeline → Attendance → Filters | Narrow by date range, class or period. |
| Print one register | Row menu → Download Attendance | PDF with roll number, student and status. |
| Open a month in a spreadsheet | Choose the month → Download Monthly Attendance | CSV with one student per row and one column per recorded day and period. |

## Take the first register

1. Confirm the class, section and date. If someone is missing, check their [active enrollment](001-years-classes-enrollments.md).
2. Open **Select Periods**. Choose period 2. Select several periods together only when every student's mark applies to all of them.
3. **Everyone starts as Absent.** Tap the status beside each name to cycle through Present, Leave, Other and Absent. Check the totals against the headcount.
4. Choose **Save**. Find the date and period in the selected month and open **View Attendance** to verify the register.

## Copy a register without repeating a mistake

For period 5, Meera opens period 2's menu, selects **Copy Attendance**, chooses period 5 and changes Asha to Present before saving. Period 2 still shows Absent. The copy keeps the date fixed, so start a new register for tomorrow.

If a target period already exists, check the saved rows before retrying. Use **Edit Attendance → Save Attendance** for corrections. The database allows one mark per enrollment, date and period. Editing a register keeps its date fixed.

## Read the monthly CSV

| Student Name | Roll Number | 12 (2) | 12 (5) | 13 (1) |
| --- | --- | --- | --- | --- |
| Asha | 12 | A | P | |

The headings show day and period. P means Present, A means Absent, L means Leave and O means Other. A blank cell means the export found no mark for that student in that slot. Older attendance without a period appears under **All**. Count recorded periods separately from calendar days.

## Why store the class and the enrollment?

The class groups a register into one lookup. The enrollment connects each mark to the correct student and school year. Together they support a class register and an individual lesson history. The cost is keeping the class consistent with the enrollment on every save.

**Future improvement.** A copy preview could highlight roster changes and occupied periods before saving. A daily summary would also need a clear rule for mixed days like Asha's.

Next · [Lesson diary](003-lesson-diary.md)
