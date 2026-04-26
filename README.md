# University Management System

A robust University Management System developed in C++ using Object-Oriented Programming (OOP) principles. The system manages academic data, attendance, and course registrations through an interactive console interface.

## 🚀 Key Features

### 1. Administrative Portal
* **Unique ID Validation:** Prevents duplicate registration of Students and Teachers.
* **Account Management:** Create and manage student/faculty credentials.
* **Course Catalog:** Add new courses to the university database.

### 2. Faculty Dashboard
* **Attendance Management:** Mark and track student attendance by course code.
* **Grade Upload:** Enter Midterm and Final exam scores for registered students.

### 3. Student Portal
* **Course Registration:** Sign up for available courses (with duplicate checks).
* **Academic Records:** View real-time attendance percentages and official grade transcripts.
* **Fee Status:** Check current billing and payment records.

## 🛠️ Technical Implementation
* **Encapsulation & Inheritance:** Uses a base `User` class with derived `Student`, `Teacher`, and `Admin` classes.
* **File Handling:** All data is persistently stored in `.txt` files, acting as a flat-file database.
* **Data Validation:** Includes logic to ensure IDs are unique and inputs are sanitized.

## 📂 File Structure
For the system to run correctly, the following files must be in the root directory:
* `students.txt` - Student profiles and credentials
* `teachers.txt` - Faculty profiles
* `courses.txt` - Available course list
* `registrations.txt` - Student-course mappings
* `attendance.txt` - Daily attendance logs
* `marks.txt` - Academic scoring records
* `fees.txt` - Financial records

## 💻 How to Run
1. Clone the repository.
2. Ensure you have a C++ compiler (like GCC or MinGW).
3. Compile the main file: `g++ main.cpp -o FlexSystem`
4. Run the executable: `./FlexSystem`
