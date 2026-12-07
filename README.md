StudyPilot: Smart Study Planner and Exam Scheduler

A Python program that helps college students plan their study time before exams. It ranks subjects by priority, estimates the hours each one needs, shares daily study time between them, and warns about exam clashes or not enough time.

Course: Computational Thinking and Programming (2026CSAE100)

Team:

Name	Roll No.	Files
Sufiyan Khan	s26cseu3333	storage.py, main.py, README
Ansh Chaudhary	s26cseu3332	planner.py
Ojasv Singh	s26cseu3337	analysis.py, validators.py, tests.py
Problem Statement

Before exams, students have limited time and many subjects. They often do not know which subject to study first, how many hours it needs, or whether their daily study time is enough. Exam clashes are also noticed too late. StudyPilot helps students decide all of this.

Intended users: college students preparing for exams.

Features
Store subject details (name, exam date, difficulty, confidence) in CSV files
Priority score and ranking (HIGH / MEDIUM / LOW)
Study hours needed per subject, minus hours already studied
Today's study plan: daily hours shared by priority
Conflict check: exam CLASH, BACK-TO-BACK exams, NOT ENOUGH TIME
Log hours studied and view progress
Rule-based advice, simple text bar chart, and a saved text report
Input validation for menu choices, dates and numbers

Menu options: add subject, view ranked subjects, delete subject, set daily study hours, today's study plan, log hours studied, view progress, check conflicts, save report (0 to exit).

How It Works
Start the program and read the data from the CSV files.
Show the menu and read the choice (0 to 9). Wrong input is rejected and asked again.
Do the chosen work and save changes to the CSV files.
Return to the menu. Stop when the user chooses 0.
Priority score
urgency = 5 if days_left <= 3, 4 if <= 7, 3 if <= 14, 2 if <= 21, else 1
score   = 20 * (0.4 * difficulty + 0.3 * (6 - confidence) + 0.3 * urgency)

A subject scores higher when it is harder, when the student is less confident, and when the exam is nearer. Score 70+ is HIGH, 50+ is MEDIUM, below 50 is LOW.

Hours needed
hours_needed = round(difficulty * 4 * (1 + (5 - confidence) * 0.2))
Today's plan

Each subject with hours left and an exam not yet over gets daily_hours * subject_score / total_of_all_scores, rounded to the nearest 0.5 hour.

Project Structure
File	Purpose
main.py	Shows the menu and connects all the parts
storage.py	Reads and saves the CSV files
planner.py	Priority score, ranking, hours needed, today's plan
analysis.py	Conflict check, advice, text bar chart, report
validators.py	Checks that the user types correct values
tests.py	12 automated tests
data/	CSV files (subjects, hours, log)
reports/	Saved sample report
screenshots/	Output screenshots
docs/	Milestone 1 proposal and final report (PDF)
How to Run

Requires Python 3. Only the standard library is used (csv, os, datetime, unittest).

python main.py

Run the tests:

python tests.py
Sample Output

Sample data, with today's date set to 2 December 2026:

# Subject                 Exam        Days  Score  Priority
1 Mathematics             2026-12-14  12    76.0   HIGH
2 Physics                 2026-12-14  12    60.0   MEDIUM
3 Chemistry               2026-12-18  16    54.0   MEDIUM
4 Computational Thinking  2026-12-17  15    48.0   LOW
5 English                 2026-12-23  21    40.0   LOW
6 Environmental Science   2026-12-28  26    40.0   LOW

! CLASH: Mathematics and Physics are on the same day.
! BACK-TO-BACK: Computational Thinking and Chemistry are on consecutive days.
! NOT ENOUGH TIME: you need about 6.4 h per day but you study 5 h per day.
Project Timeline
Milestone 1 (proposal and prototype): problem statement, objectives, module plan, flowchart, and milestone1_prototype.py, which reads data/subjects.csv and prints subjects ranked by priority score and hours needed.
Final project: full menu-driven program with study plan, conflict detection, progress tracking, report generation, input validation and 12 automated tests (all passing).
Python Concepts Used

Functions, lists, dictionaries, tuples, if / elif / else, for and while loops, try / except, file handling with the csv module, the datetime module, sorting with a key, and unittest.

Future Improvements
Full day-by-day plan up to the last exam
Charts with Matplotlib
Different study hours for different days of the week
A graphical screen with buttons instead of a text menu
Acknowledgement

Generative AI tools were used for learning and help in preparing the project. All team members have reviewed the code and can explain it.
