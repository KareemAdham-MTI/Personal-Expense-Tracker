# Personal Expense Tracker

A Python command-line application built with Object-Oriented Programming (OOP) and SQLite to track daily income and expenses.

## Features
- **Add Record:** Log income or expense entries with title, amount, category, type, and date.
- **View & Filter:** View all transactions in a formatted table or filter by category and type (`Income` / `Expense`).
- **Edit & Delete:** Update the amount or category of an entry by ID, or permanently delete a record.
- **Financial Summary:** Calculate total income, total expenses, net balance, and spending per category.
- **SQLite Persistence:** Automatically initializes `expenses.db` and executes parameterized CRUD queries.

## Project Structure
- `Personal_Expense_Tracker.ipynb`: Main Jupyter Notebook containing the OOP classes (`Transaction`, `DatabaseManager`, `ExpenseTrackerApp`), sample verification output, and interactive CLI menu.
- `README.md`: Project overview and usage instructions.

## How to Run
1. Open `Personal_Expense_Tracker.ipynb` in Jupyter Notebook, JupyterLab, or VS Code.
2. Run all cells in order to initialize the database and launch the interactive command-line menu.
