# Student Performance Tracker – Python

**Prepared by:** Karim Al Ajami  
**Programming Language:** Python 3  
**Project Type:** Student Record Management System

## Project Overview

Student Performance Tracker is a Python-based application designed to simplify student record management and academic performance monitoring.

The application allows users to manage student information, enter academic grades, calculate averages automatically, and generate performance summaries.

The main objective is to provide a simple and organized system for tracking student academic progress.

## Project Objectives

- Manage student records efficiently.
- Store student information and academic grades.
- Calculate student averages automatically.
- Evaluate academic performance.
- Generate class performance summaries.
- Practice Python programming and file handling.

## Main Features

### 1. Student Record Management
- Add new student records.
- Assign a unique ID to each student.
- View all registered students.
- Search for students by ID or name.
- Delete student records.

### 2. Grade Management
- Enter grades for different subjects.
- Validate grades between 0 and 100.
- Automatically calculate student averages.
- Assign letter grades from A to F.

### 3. Performance Evaluation
- Determine whether a student passes or needs improvement.
- Display individual academic performance.
- Identify the highest-performing student.

### 4. Performance Summary
- Display the total number of students.
- Calculate the overall class average.
- Count students who passed.
- Count students who need improvement.
- Identify the top-performing student.

### 5. Data Storage
- Save student records in a JSON file.
- Load previously saved records.
- Keep student information available between application sessions.

## Technologies Used

- **Programming Language:** Python 3
- **Data Storage:** JSON
- **Testing:** Python unittest
- **Libraries:** Python Standard Library

## Project Structure

```text
Student_Performance_Tracker/
│
├── data/
│   └── students.json
│
├── tracker/
│   ├── __init__.py
│   ├── app.py
│   ├── grades.py
│   └── storage.py
│
├── tests/
│   └── test_grades.py
│
├── main.py
├── requirements.txt
├── PROJECT_REPORT.md
└── README.md
```

## Installation and Setup

Follow these steps to run the application:

1. Install Python 3.10 or later.
2. Download or clone this repository.
3. Extract the project folder if downloaded as a ZIP file.
4. Open the project folder in Visual Studio Code or another Python editor.
5. Open the terminal inside the project directory.
6. Run the following command:

```bash
python main.py
```

No additional packages are required.

## Grade Calculation System

The application calculates the average using the following formula:

**Average = Total Grades / Number of Subjects**

The grading scale is:

| Average | Letter Grade |
|---|---|
| 90–100 | A |
| 80–89.99 | B |
| 70–79.99 | C |
| 60–69.99 | D |
| 50–59.99 | E |
| Below 50 | F |

**Passing Criteria:** A student passes when the average is 50 or higher.

## Running Tests

The project includes unit tests to verify grade calculations and performance evaluation.

Run the following command:

```bash
python -m unittest discover -s tests -v
```

## Future Improvements

Possible future enhancements include:

- Developing a graphical user interface (GUI).
- Adding the ability to update student records.
- Supporting additional academic subjects.
- Exporting performance reports to PDF or Excel.
- Adding charts to visualize student performance.
- Implementing user authentication.

## Conclusion

Student Performance Tracker is a simple and practical Python application that demonstrates how programming can help organize student information and evaluate academic performance.

The project applies fundamental programming concepts such as functions, loops, conditional statements, dictionaries, lists, file handling, and automated testing.

## Author

**Karim Al Ajami**
