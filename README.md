# Student_management
# Student Management System in C

## 📌 Project Overview

The **Student Management System** is a console-based application developed using the C programming language. It manages student records using a **Singly Linked List (SLL)** and provides operations such as adding, deleting, displaying, modifying, sorting, reversing, saving, and loading student information.

This project demonstrates the practical implementation of data structures, pointers, dynamic memory allocation, functions, file handling, and menu-driven programming in C.

## 🚀 Features

- **Add Student Record** – Add new students with roll number, name, and percentage.
- **Delete Student Record** – Delete student records based on available deletion options.
- **Display Records** – View student information stored in the linked list.
- **Modify Records** – Update student information by roll number, name, or percentage.
- **Sort Records** – Sort student records by name or percentage.
- **Reverse Linked List** – Reverse the order of student records.
- **Delete All Records** – Remove all student records from the list.
- **Save Records** – Store student information in a file.
- **Load Records** – Load previously saved student data when the program starts.

## 🛠️ Technologies Used

- C Programming
- Singly Linked List
- Structures
- Pointers
- Dynamic Memory Allocation
- File Handling
- Functions
- Standard C Libraries

## 📂 Project Structure

```text
Student-Management-System/
│
├── header.h
├── stuMainfile.c
├── student_add.c
├── student_delete.c
├── student_show.c
├── student_modify.c
├── student_save.c
├── student_load.c
├── student_sort.c
└── README.md
```

*Note: The file names above represent a suggested organization. Adjust them according to the actual files in your repository.*

## 📋 Student Data Structure

Each student record contains the following information:

| Field | Data Type | Description |
|---|---|---|
| Roll Number | `int` | Unique identification number |
| Name | `char[]` | Student's name |
| Percentage | `float` | Student's academic percentage |
| Next Pointer | `struct student *` | Pointer to the next student node |

The records are connected using a Singly Linked List.

## 💻 Menu Options

The program provides the following menu:

| Choice | Operation |
|---|---|
| A/a | Add a new student |
| D/d | Delete a student |
| S/s | Display student records |
| M/m | Modify student records |
| V/v | Save records |
| T/t | Sort records |
| L/l | Delete all records |
| R/r | Reverse the linked list |
| E/e | Exit the program |

## 🔧 Compilation

Compile the source files using GCC:

```bash
gcc *.c -o student_management
```

If your project contains multiple source files and you want to compile them explicitly:

```bash
gcc stuMainfile.c student_add.c student_delete.c student_show.c student_modify.c student_save.c student_load.c student_sort.c -o student_management
```

## ▶️ Execution

### Linux / macOS

```bash
./student_management
```

### Windows

```bash
student_management.exe
```

## 📚 Concepts Learned

Through this project, the following concepts are implemented and practiced:

- Structures in C
- Singly Linked Lists
- Dynamic Memory Allocation
- Pointer Manipulation
- Function Declaration and Definition
- Passing Pointers to Functions
- Searching and Updating Records
- Sorting Linked List Data
- File Operations
- Menu-Driven Programming
- Modular Programming using Header Files

## 🎯 Project Objective

The main objective of this project is to develop a practical understanding of C programming by implementing a real-world student record management system using linked lists.

It helps strengthen problem-solving skills and provides hands-on experience with pointers, dynamic memory allocation, data structures, and file handling.

## 👨‍💻 Author

**Ariharasudhan D**

Embedded Systems & C Programming Learner

---

⭐ If you find this project useful, feel free to explore the code and learn from it!
