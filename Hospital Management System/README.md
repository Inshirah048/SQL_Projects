# Hospital Management System (MySQL)

This project is a MySQL-based Hospital Management System developed to practice database design, SQL queries, and data analysis.

The database represents a hospital environment by managing different entities such as departments, doctors, nurses, patients, appointments, room and bed allocations, surgeries, and staff schedules.

I followed a tutorial to understand the initial database structure and then modified the design, added my own improvements, and created SQL queries to analyze hospital-related scenarios.

---

## Project Contents

The repository contains:

- **Hospital_Management_System_file.sql**  
  Creates the database, tables, relationships, and inserts sample data.

- **HMS_DQL_File.sql**  
  Contains SQL queries to retrieve information and analyze hospital operations.

- **hospital_management_questions.docx**  
  Contains the problem statements/questions used for writing SQL queries.

- **Hospital Management System.xlsx**  
  Contains the raw dataset used to populate the database tables.

---

## Database Structure

The database consists of 14 related tables:

### Organization Management
- Department
- Room
- Ward
- Bed

### Staff Management
- Doctor
- Nurse
- Helpers
- StaffShift

### Patient Management
- Patients
- Appointment
- MedicalRecord

### Admission & Surgery Management
- BedRecords
- RoomRecords
- SurgeryRecord

The tables are connected using primary keys and foreign keys to maintain relationships between patients, medical staff, appointments, admissions, and surgeries.

---

## SQL Queries

The project includes SQL queries covering different levels of database operations:

- Retrieving patient and doctor information
- Appointment analysis
- Medical record queries
- Room and bed utilization
- Staff-related analysis
- Surgery outcome analysis

The queries include concepts such as:

- SELECT statements
- Filtering
- Joins
- Aggregate functions
- GROUP BY
- Subqueries
- Stored procedures

---

## How to Run

### 1. Create the Database
Run the following SQL file first:
Hospital_Management_System_file.sql


This will create the required tables and insert sample data.

### 2. Execute Queries

After creating the database, run:
HMS_DQL_File.sql


to execute the analysis queries.

---

## Notes

While testing the project, I identified a few minor compatibility issues:

- The database name in the query file should match the database name created in the schema file.
- Table name casing should be consistent, especially when running on Linux-based MySQL servers.
- A small alias naming issue exists in one query and can be fixed by keeping the same alias format.

These issues do not affect the database design or query logic and can be easily corrected.

---

## Additional Queries

I also added some extra SQL queries to further explore the database, including:

- Doctors who have not performed surgeries
- Ward occupancy analysis
- Top helpers based on assisted admissions
- Surgery count analysis by specialty
- Average admission duration comparison

---

## Skills Practiced

- Relational Database Design
- MySQL
- SQL Query Writing
- Data Relationships
- Database Analysis
- Data Modeling

Run the following SQL file first:
