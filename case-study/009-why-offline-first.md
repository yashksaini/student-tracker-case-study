# 009 · Why does Student Tracker work offline?

[Case study overview](../README.md)

Meera opens Grade 7A at the start of period 2. The classroom Wi-Fi drops just as she finishes taking attendance. Should she wait for a connection, write the register again on paper or move on to the lesson?

**The design goal is for Meera to save the register and start teaching.** Student Tracker is a web application. The architectural decision concerns where a save happens and whether it needs a network connection.

## What makes this an individual teacher's problem?

Meera usually creates a register, corrects it and reads it herself. Nobody else needs to approve a mark before she can use it. Her most time-sensitive task is recording who is in front of her. Moving those records to a second device can usually wait.

## A phone in class, a laptop at home

Meera uses her phone for attendance because she can move around the classroom. At home, a laptop keyboard makes it easier to enter marks for 30 students. She wants both devices to show the same register when she starts tomorrow's lesson.

**Back up on the device you just used. Restore on the device you’re about to use.** Meera chooses when to transfer records through her own Google Drive. She needs a connection for the transfer and can work offline between transfers.

![Four steps to move attendance to a laptop and bring updated marks back to the phone](../assets/google-drive-handoff.svg)

On the phone, open **Manage → Backup & Restore → Sign in with Google** and choose your backup account. On the laptop, connect the same Google account before the first restore. Check the email address on both devices. Signing in alone does not transfer records.

| Step | Device | What Meera does |
| --- | --- | --- |
| 1 · After class | Phone | Save attendance. Select **Back up now**, confirm and wait for the full backup to finish. |
| 2 · Before entering marks | Laptop | Select **Restore from Drive** and confirm **Restore records**. Check today's attendance, then add quiz scores or correct existing entries. |
| 3 · After marking | Laptop | Select **Back up now** and confirm. Wait for success. The Drive copy now includes attendance and marks. |
| 4 · Before the next lesson | Phone | Select **Restore from Drive** and confirm **Restore records**. Check Asha’s 14/20 before taking the next register. |

Each transfer starts with one button and asks for confirmation because it replaces a copy. **Last backup from this device** shows when that particular device uploaded its records. It cannot tell Meera whether the other device has uploaded a newer copy.

## Three designs considered

| Approach | When the connection drops | When Meera changes devices | Main cost |
| --- | --- | --- | --- |
| Require a server for every save | Saving pauses until the server is reachable. | The latest saved copy can be available after sign-in. | Even a short outage interrupts the register. |
| Save locally and offer backups | A prepared device can keep recording entries. | Meera transfers a saved copy and verifies it. | She has to keep a recent backup. |
| Save locally and synchronize automatically | The device can queue edits for later. | Devices can catch up when connected. | The app must handle conflicting edits, deletions and failed transfers. |

Student Tracker uses the second approach. It keeps the daily workflow independent of a server while leaving the teacher responsible for recovery. A web app can support both offline work and automatic synchronization. That third option adds a separate design problem.

## How the decision works in practice

| Moment | What the app does | What Meera needs to know |
| --- | --- | --- |
| First visit | Downloads the application and prepares a cached copy for offline use. | Open it online first. Before relying on it in class, reopen the app offline on the same device. |
| During a lesson | Saves attendance and diary entries in the browser's local database, IndexedDB. | Use the same browser profile to find the records again. |
| After class | Reads the saved records to build individual and class reports. | Reconnecting to the internet does not automatically copy those edits to another device. |
| Before changing devices | Offers a downloadable JSON backup or an optional Google Drive backup. | Drive requires internet access and Google sign-in. Keep the backup separate from the original device. |

The cached app and the teaching records serve different purposes. The cache lets the interface open. The database holds Meera's work. Reinstalling the interface alone cannot recover a lost register.

## What if both devices have new edits?

Suppose Meera adds a PTM note on her phone while the laptop holds newly entered marks. **Pause before backing up or restoring.** A new full backup replaces the previous Drive copy. A full restore replaces local records on the receiving device. The two histories do not merge automatically.

Use **Download JSON** on each device and keep the files separately. Compare the changes, choose one device and re-enter any missing updates there. Once that device holds the complete record, back it up to Drive and restore on the other device. Verify both the note and the marks.

A PDF or CSV is useful for reviewing selected records. A full backup preserves the relationships needed to restore the app. Keep backups private because they can include student details, marks and personal notes. Losing the device or clearing site data can remove work saved since the last backup.

## When would the design change?

If teachers routinely switch devices during a teaching day, automatic synchronization deserves a closer look. A useful first test would be to edit the same attendance mark offline on two devices, reconnect them in either order and check whether the teacher can see and resolve the disagreement. Silently losing a correction would undermine the reason for keeping a register.

A smaller improvement would be to show how many teaching days have passed since the last successful backup. That would make the current risk easier to judge without interrupting attendance.

## Why a PWA fits the way teachers work

Most teachers I spoke with used a smartphone every day. It was easy to handle in class and convenient for a quick check between lessons. They typically opened a laptop once a month to review attendance, compare results and look for patterns across the class.

That monthly review shaped my decision to build a **progressive web app (PWA)**. A phone-only app would leave teachers without a laptop view when they needed to compare a full month of records. With a PWA, they can keep the app on their phone’s home screen for daily use and open the same app in a laptop browser at month-end.

The timing also makes a manual transfer practical. Teachers can back up their phone to Google Drive before the monthly review, restore on the laptop and bring any edits back to the phone afterward.

[Database design](../database/database.md) · [How the app helps a teacher](010-how-the-app-helps-teachers.md) · [All case studies](../README.md)
