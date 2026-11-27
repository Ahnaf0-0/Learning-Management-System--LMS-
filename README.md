# 🎓 Learnex: Learning Management System

A **C# Windows Forms** desktop application with a **SQL Server** database. Learnex gives administrators, teachers and students their own dashboards for managing users, courses, assignments, quizzes and grades.

> **Course:** Object Oriented Programming 2 (CSC2210), Spring 2024-25, Section W, Group 0012  
> **University:** American International University-Bangladesh (AIUB), Faculty of Science & Technology  
> **Supervised by:** Syeda Ashrafa Islam  
> **Goal:** apply what we learned in the course: C# classes and inheritance, Windows Forms GUI design, event handling, exception handling, file handling and ADO.NET database integration

## 📑 Table of Contents

- [Overview](#-overview)
- [Screenshots](#-screenshots)
- [Features](#-features)
- [OOP Concepts Applied](#-oop-concepts-applied)
- [ER Diagram](#-er-diagram)
- [Technology](#-technology)
- [Setup](#-setup)
- [Project Structure](#-project-structure)
- [Known Limitations](#-known-limitations)
- [Team](#-team)
- [Acknowledgements](#-acknowledgements)

## 📖 Overview

Learnex centralizes course management for an academic institution. After login, the app detects whether the user is an **admin**, **teacher** or **student** and opens the matching dashboard. Each role only sees the functions that belong to it:

- **Admins** manage users and courses, and assign teachers and students to courses. They do not touch grades or quizzes.
- **Teachers** create quizzes, review assignment submissions and manage their courses.
- **Students** see their courses, upload assignments, take quizzes and view their grades.

## 📸 Screenshots

| Home page | Login |
|---|---|
| ![Home page](screenshots/home-page.jpg) | ![Login](screenshots/login.jpg) |

| Student dashboard (schedule, quizzes, results) | Teacher: quiz and question bank |
|---|---|
| ![Student dashboard](screenshots/student-dashboard.jpg) | ![Teacher quiz](screenshots/teacher-quiz.jpg) |

**Admin: Manage Faculty** (insert, update, delete and search):

![Admin manage faculty](screenshots/admin-manage-faculty.jpg)

## ✨ Features

**Everyone**
- Home, About, Courses and Contact pages
- Sign up (name, username, password, email with `@`, 11-digit phone number), login with automatic role detection, forgot password
- Profile pages

**Admin**
- Dashboard, profile and report button
- Manage Faculty and Manage Student: insert, update, delete and search, with confirmation before delete
- Add courses and assign teachers and students to courses

**Teacher**
- Dashboard, profile and course list
- Create, edit and delete quizzes. Each question has four options and a correct answer
- View student assignment submissions and download the files

**Student**
- Dashboard with course, quiz and assignment counts
- Calendar with reminders (a timer checks for them every minute)
- Upload assignment files
- Attempt quizzes. The app scores them automatically and records a grade
- Grade report

## 🧠 OOP Concepts Applied

| Concept | Where it is used |
|---|---|
| Classes and objects | Every screen is a class, for example `LoginForm`, `Admin_Dashboard`, `studentDashboard`, `facultyQuiz` |
| Inheritance | All screens inherit from `System.Windows.Forms.Form` |
| Partial classes | Each form is split into a `.cs` file (our logic) and a `.Designer.cs` file (generated layout) |
| Encapsulation | `DbConnection` is a static class that keeps the connection string private and exposes only `GetConnection()` |
| Constructors with parameters | The logged-in username is passed to each dashboard: `new Admin_Dashboard(username)`, `new gradeReport(studentUsername)` |
| Polymorphism | Dashboards are created as `Form` references, for example `Form dashboard = new studentDashboard(username);` |
| Events and delegates | Button and mouse events, plus lambda handlers such as `dashboard.FormClosed += (s, args) => Application.Exit();` |
| Exception handling | `try/catch` around database calls, with `MessageBox` error messages |
| Resource management | `using` blocks for `SqlConnection`, `SqlCommand` and file dialogs |
| Transactions | Sign-up and teacher inserts write to several tables inside one SQL transaction with rollback on failure |
| Helper classes | `roundedRegion` (rounded windows) and `dragForm` (drag borderless windows with a native call) |
| File handling | Assignments are read with `File.ReadAllBytes`, stored as `VARBINARY(MAX)` and downloaded with `SaveFileDialog` |
| ADO.NET | `SqlCommand` with `SqlParameter` values, `ExecuteScalar`, and `DataGridView` binding |

## 🧩 ER Diagram

![ER diagram](screenshots/er-diagram.png)

**Entities:** Admin, Teacher, Student, Course, Grade, Assignment, Submission_Info, Quiz, Questions and Quiz Attempt.
The database has 30 tables and 14 views, normalized from UNF to 3NF. Phone numbers are multivalued attributes, so they live in separate tables (`LMS_TeacherPhone`, `LMS_StudentPhone`).

## 🛠️ Technology

| Item | Details |
|---|---|
| Language | C# (.NET Framework 4.8) |
| GUI | Windows Forms |
| Database | Microsoft SQL Server (Express) |
| Data access | ADO.NET (`System.Data.SqlClient`) |
| IDE | Visual Studio |

## 🚀 Setup

1. Install **Visual Studio** with the **.NET desktop development** workload, and **SQL Server Express** with SQL Server Management Studio.
2. Create a database named `LMS` and load our schema and data into it (the report lists the SQL).
3. Open `LMS/LMS.sln` in Visual Studio.
4. Open `LMS/Database Connection/DbConnection.cs` and change the server name in the connection string to match your own SQL Server instance (it is currently `LMS\SQLEXPRESS`).
5. Press **F5** to build and run. The app opens the home page.

## 📁 Project Structure

```
LMS/
├── Program.cs                  # Entry point (opens Homepage)
├── Database Connection/        # DbConnection.cs
├── LogIn Panel/                # Homepage, About, Courses, Contact, LoginForm, Sign_Up, forgetPass
├── adminPanel/                 # Admin_Dashboard, AdProfile, Manage_Faculty, Manage_Student,
│                               #   courseAdd, assignCources
├── facultyPanel/               # FacultyDashboard, ProfileForm, CourseForm, TAssignment, facultyQuiz
├── studentPanel/               # studentDashboard, studentProfile, studentAssignment, Quiz,
│                               #   QuizAttempt, gradeReport
├── Rounded Region/             # roundedRegion, dragForm (window helpers)
└── pictures/                   # Images used by the screens
```

## ⚠️ Known Limitations

This is a course project, so some parts are simplified:

- Passwords are stored as plain text in the database.
- The connection string is fixed to one computer (`LMS\SQLEXPRESS`) and must be changed on any other machine.
- Messaging, anonymous feedback and notifications from the project proposal exist in the database design but are not available in the app screens.
- The database script is not in this repository. Our report contains the SQL, but you need to create the `LMS` database yourself.

## 👥 Team

| Name | ID |
|---|---|
| Hasibur Rahman Rahim | 22-47044-1 |
| Ahnaf Hasan | 23-53376-3 |
| MD Fatin Hasnat Patwary | 23-53353-3 |
| Tarikul Islam Joy | 23-53237-3 |

## 🙏 Acknowledgements

Special thanks to **Syeda Ashrafa Islam**, our OOP 2 supervisor, for her guidance and support throughout this project and the course.
