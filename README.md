# Student Performance Tracker

A terminal-based Python app to track and manage student grades.
Built as my first independent project, to go beyond classroom exercises and build something functional from scratch.

## What it does

- Add students with their letter grades
- View a complete roster
- Case-insensitive search for quick lookup
- Leaderboard sorting using a modified bubble sort (S > A > B > C > D > F)

## Run it

Requires Python 3.

```bash
python "prj 1.py"
```

## Menu

```text
---Student performance tracker---
1. Add student
2. View students
3. Search students
4. Sort students
5. Exit
```

## Grades

| Grade | Weight |
|---|---|
| S | 5 |
| A | 4 |
| B | 3 |
| C | 2 |
| D | 1 |
| F | 0 |

Use one of these letters when adding a student. The leaderboard sorts by these weights, highest first.

## What I learned

- Implementing and modifying a sorting algorithm for a real use case
- Structuring a CLI app with a clean user flow
- Working with Python lists and string handling

## Ideas for next steps

- Validate grades on input (an unknown letter currently breaks the leaderboard)
- Save students to a file so data survives between runs
- Add delete and edit options
