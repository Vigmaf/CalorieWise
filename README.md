# CalorieWise

CalorieWise, a Python desktop application that estimated daily calorie and macro targets using the Mifflin-St Jeor formula.

## Features

- Estimates resting metabolic rate and daily energy expenditure
- Adjust the calorie target for weight loss, maintenance, or gain
- Shows protein, carb, and fat target in a Results dashboard
- Saves calculations locally in SQLite, saved results can be reopened or deleted from the History page

## Run from source on Windows

Tested with Python 3.13. Open PowerShell and run:

```powershell
git clone https://github.com/Vigmaf/CalorieWise.git
cd CalorieWise
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe main.py
```

The application creates `caloriewise.db` automatically on first launch

## Run the tests

From the repository folder, after installation of the dependencies run:

```powershell
.\.venv\Scripts\python.exe -m -unittest discover -v
```