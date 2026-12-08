# Python Learning

My Python learning workspace, following [Harvard CS50P](https://cs50.harvard.edu/python/).

## Repository layout

```text
python-learning/
|-- cs50p/
|   |-- week_00_functions_variables/
|   |   |-- notes.md
|   |   |-- examples/
|   |   `-- problem_set/
|   |-- week_01_conditionals/
|   |-- ...
|   |-- week_09_et_cetera/
|   `-- final_project/
|-- docs/
|   `-- progress.md
|-- playground/
|-- templates/
|   `-- problem_notes.md
|-- .editorconfig
|-- .gitignore
`-- README.md
```

Every week has the same `notes.md`, `examples/`, and `problem_set/` layout. Empty folders contain `.gitkeep` so Git can preserve them; remove it once a folder has real files.

## Course map

| Week | Topic | Folder |
| --- | --- | --- |
| 0 | Functions, Variables | [week_00_functions_variables](cs50p/week_00_functions_variables/) |
| 1 | Conditionals | [week_01_conditionals](cs50p/week_01_conditionals/) |
| 2 | Loops | [week_02_loops](cs50p/week_02_loops/) |
| 3 | Exceptions | [week_03_exceptions](cs50p/week_03_exceptions/) |
| 4 | Libraries | [week_04_libraries](cs50p/week_04_libraries/) |
| 5 | Unit Tests | [week_05_unit_tests](cs50p/week_05_unit_tests/) |
| 6 | File I/O | [week_06_file_io](cs50p/week_06_file_io/) |
| 7 | Regular Expressions | [week_07_regular_expressions](cs50p/week_07_regular_expressions/) |
| 8 | Object-Oriented Programming | [week_08_object_oriented_programming](cs50p/week_08_object_oriented_programming/) |
| 9 | Et Cetera | [week_09_et_cetera](cs50p/week_09_et_cetera/) |
| Final | Final Project | [final_project](cs50p/final_project/) |

Track lectures, exercises, and problem sets in [the progress tracker](docs/progress.md).

## Local setup

From this repository in PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe --version
```

Use `.venv` as your editor interpreter. Install additional packages into this environment as a lesson needs them.

## Working on a week

1. Read or watch the lesson and update that week's `notes.md`.
2. Put lecture experiments in `examples/`, using descriptive `snake_case.py` filenames.
3. Create one folder per assignment inside `problem_set/`, keeping the required CS50 filename inside it. For example: `cs50p/week_00_functions_variables/problem_set/indoor/indoor.py`.
4. Keep each assignment's tests, small sample inputs, and optional `notes.md` beside its code. Start notes from [the template](templates/problem_notes.md).
5. Update [progress](docs/progress.md) after finishing a lesson or assignment.

Run an assignment from its own folder so relative file paths work:

```powershell
Set-Location cs50p\week_00_functions_variables\problem_set\indoor
..\..\..\..\.venv\Scripts\python.exe indoor.py
```

The example assumes you have created `indoor/indoor.py`. Keep unrelated experiments in `playground/` and the final project in [its own folder](cs50p/final_project/).
