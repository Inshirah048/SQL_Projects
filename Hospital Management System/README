# Hospital Management System (MySQL)

This is a MySQL project I built to practice relational database design — modeling a hospital's day-to-day operations: departments, doctors, nurses, patients, appointments, bed and room admissions, surgeries, and staff shifts.

I followed along with a YouTube tutorial for the general approach, then extended it with my own schema tweaks and a set of analytical queries on top.

## What's in here

- `Hospital_Management_System_file.sql` – creates the database and all 14 tables, then loads them with sample data (about 1,500 patients, 400 doctors, 1,000 appointments, and so on)
- `HMS_DQL_File.sql` – 15 SQL queries answering real hospital-ops questions, from simple joins to more involved ones like staff utilization and post-surgery outcome rates
- `hospital_management_questions.docx` – the 15 questions in plain English
- `Hospital Management System.xlsx` – the raw data behind the tables, one sheet per table

## The schema

14 tables covering:

- **Org structure:** Department, Room, Ward, Bed
- **Staff:** Doctor, Nurse, Helpers, StaffShift
- **Patients & care:** Patients, Appointment, MedicalRecord
- **Admissions:** BedRecords, RoomRecords
- **Surgery:** SurgeryRecord

Foreign keys tie everything together — e.g. every bed admission points back to a patient, a bed, a nurse, and a helper, so you can trace who did what for whom.

## Running it

1. Create the schema and load the data:
   ```
   mysql -u your_user -p < Hospital_Management_System_file.sql
   ```
2. Run the queries:
   ```
   mysql -u your_user -p < HMS_DQL_File.sql
   ```

## Heads up before you run the queries

I actually ran this end-to-end against a real MySQL server before writing this README, and ran into two things worth knowing about:

1. **The database name doesn't match.** `HMS_DQL_File.sql` starts with `USE HOSPITAL_MANAGEMENT_SYSTEM;`, but the database created in the other file is `HospitalManagementSystem` (no underscores, mixed case). On its own this just throws "Unknown database" — fix by changing that first line to match.
2. **Table name casing.** The schema creates tables like `Appointment`, `Doctor`, `Patients` (capitalized), but the queries reference them in lowercase (`appointment`, `doctor`, `patients`). MySQL on Windows and Mac doesn't care about this, so it'll probably run fine on those. On a Linux MySQL server it's case-sensitive by default and will throw "table doesn't exist." Worth lowercasing the table names in the CREATE statements, or fixing the casing in the queries, to make it portable.
3. There's also a small alias typo in the "next follow-up visit" query — it defines the patients table alias as `p` but then references `P.Fname` (capital P). Same fix either way: match the case.

None of these are deep logic problems — the actual joins and business logic in all 15 queries are sound, I checked every one against the loaded data and they return sensible results. It's just naming consistency stuff that's an easy fix before it goes live.

## Bonus queries

I added 5 more queries in `extra_questions.sql`, going a bit further than the original 15 — doctors with zero surgeries, ward occupancy on a given date, top helpers by admissions assisted, surgery counts by surgeon specialty, and average length of stay comparing bed vs. room admissions.
