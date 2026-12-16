# Student Wellness Case Management System

A three-tier C# console application for managing University of Johannesburg Student Wellness support cases, with role-based access for Students and Administrators and CSV flat-file persistence.

![C#](https://img.shields.io/badge/C%23-10-239120?style=flat-square&logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-6.0-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![App Type](https://img.shields.io/badge/App-Console-4D4D4D?style=flat-square)

## Overview

Built for the **DSW03A1 — Development Software 3A** module at the University of Johannesburg (Graded Tutorial 2), this console application models a Student Wellness helpdesk where students log support cases and administrators review, close, or remove them. The solution is structured into Presentation, Business Logic, and Data Access layers with one-way dependencies.

## Features

- **Authentication & session management (`AuthService`)** — Authenticates users against `users.txt` (case-insensitive email matching) and tracks the active user's email, name, and role in session state until logout.
- **Student menu** — View only cases belonging to the signed-in student and create new cases across categories (`Academic`, `Financial`, `Accommodation`, `Mental Health`, `Wellness`) with automatic sequential `C###` ID generation.
- **Administrator menu** — View all cases in a formatted table, close open cases (preventing duplicate closes), and delete non-closed cases (closed cases are protected from deletion).
- **Resilient flat-file I/O (`FileHandler`)** — Skips header rows, blank lines, wrong column counts, empty fields, and invalid statuses (only `Open`, `Closed`, and `In Progress` are accepted), and persists all changes back to `cases.txt`.

## Tech Stack

| Layer | Technology |
|-------|------------|
| Language & Runtime | C#, .NET 6 (`net6.0`) |
| Presentation | Console Application (`DSW03A1.Presentation`) |
| Business Logic | C# Class Library (`DSW03A1.BusinessLogic`) |
| Data Access | Flat-file CSV I/O via `StreamReader` / `StreamWriter` (`DSW03A1.DataAccess`) |

## Architecture

```mermaid
flowchart LR
    UI["DSW03A1.Presentation<br/>(Program.cs Console Menus)"] --> BLL["DSW03A1.BusinessLogic<br/>(AuthService, CaseService)"]
    BLL --> DAL["DSW03A1.DataAccess<br/>(FileHandler)"]
    DAL --> Files[("users.txt & cases.txt")]
```

| Project | Responsibility | Key Files |
|---------|----------------|-----------|
| `DSW03A1.Presentation` | Console menus, prompts, and tabular output | `Program.cs` |
| `DSW03A1.BusinessLogic` | Login/session state, role workflows, validation, ID generation | `AuthService.cs`, `CaseService.cs` |
| `DSW03A1.DataAccess` | Reading/validating `users.txt` and `cases.txt`, rewriting `cases.txt` | `FileHandler.cs` |

## Data File Format

The application reads `./users.txt` and `./cases.txt` from its working directory:

**`users.txt`**
```csv
email,password,name,role
student@uj.ac.za,pass123,Thabo Mokoena,Student
admin@uj.ac.za,admin123,Wellness Admin,Administrator
```

**`cases.txt`**
```csv
caseId,studentEmail,issueType,status
C001,student@uj.ac.za,Academic,Open
C002,student@uj.ac.za,Financial,Closed
```

## Sample Console Output

```text
====== UJ Student Wellness Case Management System ======
1. Login
2. Exit
Select an option: 1
Enter email: student@uj.ac.za
Enter password: ********

Welcome, Thabo Mokoena! Role: Student

====== Student Menu | Thabo Mokoena ======
1. View My Cases
2. Create New Case
3. Logout
Select an option: 1

--- Your Cases ---
CaseID   Student Email                  Issue Type           Status
-----------------------------------------------------------------------------
C001     student@uj.ac.za               Academic             Open
```

## Getting Started

### Prerequisites

- [.NET 6 SDK](https://dotnet.microsoft.com/download/dotnet/6.0) (or a newer .NET SDK with the `net6.0` runtime installed)

### Build and Run

```bash
git clone https://github.com/siba18k/223003057_Dube_GradedTut2.git
cd 223003057_Dube_GradedTut2
dotnet build DSW03A1.sln
```

Place `users.txt` and `cases.txt` in your working directory (or `DSW03A1.Presentation/bin/Debug/net6.0/` when running from Visual Studio), then run:

```bash
dotnet run --project DSW03A1.Presentation
```

## What I Learned

- Keeping `Console.ReadLine`/`Console.WriteLine` strictly in the Presentation layer while returning structured results from `AuthService` and `CaseService` makes role-based workflows much easier to reason about.
- Validating flat-file records at load time (`IsValidCaseRecord` and `IsValidStatus`) prevents corrupt CSV lines from crashing downstream business logic.
- Enforcing domain rules such as blocking deletion of `Closed` cases belongs in the Business Logic layer rather than in UI menu conditionals.

## Author

**Sibahle Dube** · [GitHub](https://github.com/siba18k) · [LinkedIn](https://www.linkedin.com/in/sibahle-dube-6553a8338/)
