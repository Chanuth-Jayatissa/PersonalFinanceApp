# PersonalFinanceApp

PersonalFinanceApp is a Java command-line app for tracking income, expenses, budgets, and simple reports. It uses manager classes for each finance area and file-based storage for persistence.

## Features

- Add, view, and delete expenses.
- Add and view income entries.
- Set and view a monthly budget.
- Generate a basic finance report.
- Store data through a shared file handling layer.
- Menu-driven command-line interface.

## Tech Stack

- Java
- File-based local storage
- Command-line interface

## Project Structure

- src/Main.java - menu loop and user input flow
- src/ExpenseManager.java - expense operations
- src/IncomeManager.java - income operations
- src/BudgetManager.java - budget operations
- src/ReportGenerator.java - report output
- src/FileHandler.java - file read/write helpers

## Getting Started

Compile and run from the repository root:

```bash
javac src/*.java
java -cp src Main
```

## Status

Beginner/intermediate Java project. It is useful as a simple CLI app demonstrating separation of responsibilities, file handling, and basic user workflows.
