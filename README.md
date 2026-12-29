# Student Record Management System

1. Project Overview

The Student Record Management System** is a console-based application developed in C++ as a Data Structures course project. It is designed to manage student records efficiently using fundamental data structures and file handling.

The system allows users to add, view, update, delete, search, and sort student records through a menu-driven interface.

2. Project Features

The system provides the following features:

- Add Student:Add a new student record with a roll number, name, and marks.
- Display Students:View all stored student records.
- Update Student:Modify the information of an existing student.
- Delete Student:Remove a student record from the system.
- Duplicate Roll Number Check:Prevent adding students with an existing roll number.
- Search by Roll Number:Find a student using their roll number.
- Search by Name:Find a student using their name.
- Sorting:Arrange student records according to roll number, name, or marks.
- Percentage and Grade:Display the percentage and corresponding grade.
- File Handling:Save and load student records using a text file.
- Undo Delete:Restore the most recently deleted student record.

 3. Data Structures Used

Linked List

A linked list is used to store and manage student records. Each node contains student information and a pointer to the next node.

 Stack

A stack is used to store deleted student records. It supports the Undo Delete feature by restoring the most recently deleted record.

4. Technologies Used

- Programming Language:C++
- Concepts:Data Structures and File Handling
- Storage File:`students.txt`
- Application Type:Console-Based Application

5. Grading System

The project uses the following grading criteria:

 Percentage  | Grade |
 80 and above    A 
 70–79           B 
 60–69           C 
 50–59           D 
 Below 50        F 

6. File Handling

The system uses a text file named `students.txt` to store student records.

- Save:Stores student records in the file.
- Load:Reads previously saved records from the file.

7. How to Run the Project

1. Download or clone the project repository from GitHub.
2. Open the C++ source files in a compatible C++ IDE.
3. Open the main source file.
4. Compile the program.
5. Run the application.
6. Use the menu options to manage student records.

8. Main Menu

The application provides the following menu options:

1. Add Student
2. Display Students
3. Update Student
4. Delete Student
5. Search by Roll Number
6. Search by Name
7. Sort Students
8. Display Percentage and Grade
9. Save Records
10. Load Records
11. Undo Delete
12. Exit

9. Project Purpose

The main purpose of this project is to understand and apply important Data Structures concepts in a practical C++ application. It demonstrates how linked lists, stacks, searching, sorting, and file handling can be used to manage student information.

10. Conclusion

The Student Record Management System demonstrates the practical implementation of fundamental Data Structures concepts in C++. It provides basic student record management functionality and helps develop an understanding of data organization, searching, sorting, and file handling.

---

Course:Data Structures  
Department:Artificial Intelligence  
University:University of Southern Punjab, Multan