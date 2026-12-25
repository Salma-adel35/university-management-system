# University Management System

A C++17 console program that links students, professors and courses, and saves them to CSV files.

## What it does

- Loads students, professors, courses and enrollments from `data/`
- Adds students, professors and courses, assigns professors and enrolls students
- Displays each student with their courses, and each course with its professor and students
- Saves everything back to CSV

`main()` runs a short demo: it loads the data, adds one new student, professor and course, prints the result and saves it.

## Design

| Class | Role |
| --- | --- |
| `university` | Owns all the records and handles loading and saving |
| `student`, `professor`, `course` | Hold the data and the links between records |

The `university` class owns every record through `shared_ptr`. The links between students, courses and professors use `weak_ptr`, so records that point to each other do not cause memory leaks.

## Build and run

You need a C++17 compiler.

```bash
git clone https://github.com/Salma-adel35/university-management-system.git
cd university-management-system
g++ -std=c++17 src/main.cpp -o university
./university
```

## Data format

The program expects these columns. Only `enrollments.csv` has a header row.

| File | Columns | Example |
| --- | --- | --- |
| `students.csv` | id, name, year (0 to 3), street, city | `1,Ahmed Ali,1,Main St,Ismailia` |
| `professors.csv` | id, name, department, street, city | `1,Dr. Karim Nabil,Mathematics,Elm St,Cairo` |
| `courses.csv` | code, title, credits | `3,Linear Algebra,3` |
| `enrollments.csv` | student_id, course_id | `1,3` |

The sample files in `data/` still use an older layout. Convert them to the columns above before you run the program.

## Current limits

- There is no menu yet; the demo steps are written in `main()`.
- Professor assignments are not saved, so they are lost between runs.
- `assignments.csv` is not used yet.

The `robot-sensor-system/` folder is a separate project. Its current version is in [robot-sensor-system-clean](https://github.com/Salma-adel35/robot-sensor-system-clean).

## Author

[Salma Adel](https://github.com/Salma-adel35)
