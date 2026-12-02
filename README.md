
# Personal Expense Tracker (CLI)

A simple Python command-line application to manage personal expenses.

## Features

- Add expenses (amount, category, description)
- View all expenses in a table
- Calculate total spending
- View spending by category
- Save expenses to JSON
- Load existing expenses when restarting

## Project Structure

```text
expense-tracker/
├── src/
│   ├── main.py
│   ├── tracker.py
│   └── storage.py
├── data/
│   └── expenses.json
├── README.md
├── requirements.txt
└── .gitignore
```

## Requirements

- Python 3
- tabulate

## Installation

Create and activate a virtual environment.

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

## Run the application

```bash
python src/main.py
```
