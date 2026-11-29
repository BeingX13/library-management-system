# Library Management System
A menu-driven console application for managing a library, built with Python and SQLite.

## Features
- Multiple bookshelves (one SQLite table per shelf): add, update, delete and display books
- Search books by ID, title or author
- Customer records with unique IDs
- Issue and return books with receipt numbers and due dates
- Fine calculation for late returns
- Borrowing history

## Tech
Python 3 and its standard library (`sqlite3`, `datetime`, `math`). No external packages.

## Run
library.py


## Known issues

I'm fixing these in upcoming commits:

- "Move books", "Search customer by UID" and "Search history" crash
- Issue book checks the quantity of the last book on the shelf, not the selected one
- Return book prints "Book not found" for every non-matching record
- Due date is 7 days, but fines only start after 14

## Roadmap

- Fix the bugs above
- Replace the nested menu calls with a proper loop
- Build a Flask web version on the same database
