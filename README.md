Student Service Application

This project is a student management system developed in C# .NET using both a Console Application and a WPF Application interface.
It provides functionalities for managing students, professors, subjects, grades, and departments, with persistent storage using CSV files.
Project Structure

StudentService.sln           # Visual Studio solution file
ConsoleApp/                  # Core logic, models, DAOs, controllers
WPFApp/                      # WPF interface for the system

Technologies Used

    C# .NET 6 / .NET Framework (WPF)

    Windows Presentation Foundation (WPF) for GUI

    CSV file storage for data persistence

    DAO (Data Access Object) pattern for CRUD operations

    MVC-inspired separation between ConsoleApp and WPFApp

Main Features

    Add, edit, and delete students

    Manage professors and their assigned subjects

    Maintain subject data including year and semester

    Record grades and calculate student GPA

    Search functionality for students, professors, and subjects

    Data saved and loaded from CSV files

Architecture Overview

The application is divided into two main projects:

    ConsoleApp

        Contains core classes, data access logic, and controllers

        Handles CSV file reading and writing

        Implements entity models such as Student, Professor, Subject, and Grade

    WPFApp

        Provides a graphical user interface

        Uses DTOs for displaying data from the core logic

        Implements interactive windows for adding, editing, and searching data

How to Run

    Open the StudentService.sln file in Visual Studio

    Set WPFApp as the startup project

    Build and run the solution

Future Improvements

    Implement database storage instead of CSV

    Add authentication and user roles

    Improve UI design and responsiveness

    Introduce unit testing for core functionalities
