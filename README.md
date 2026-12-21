# Python School Projects

A school team project covering student records, railway data and a stack in Python.

[Live showcase](https://abdurrah0006.github.io/python-school-projects/) · [Case study](https://abdurrah0006.github.io/#/projects/python-school-projects)

![Python School Projects preview](screenshots/cover.webp)

![A stack after pushing 42 onto the top](screenshots/view-1.webp)

## What it does

A Tkinter interface manages student records. A separate exercise writes railway records to CSV, and a stack exercise demonstrates last-in-first-out behaviour.

- Student management
- Railway CSV records
- Marks charts
- Push and pop exercises

## Technology

`Python` · `Tkinter` · `MySQL` · `Pandas` · `Matplotlib`

The desktop scripts use MySQL, Pandas and Matplotlib. The web companion illustrates the stack with an interactive example.

## Run locally

From the repository root, serve the site with Python 3.

```sh
python -m http.server 5500 --directory "showcase"
```

Open [localhost:5500](http://localhost:5500/) in a browser.

## Run the desktop projects

This school team project includes several iterations of the student record interface, a railway CSV program and a stack exercise. The online companion illustrates the stack in a browser.

```sh
python -m pip install mysql-connector-python pandas matplotlib
python stack.py
python KYF.py
python ana.py
```

Install Tkinter for your Python distribution. The student app expects a MySQL database with a Student_Management_System table matching the queries. Set MYSQL_USER and MYSQL_PASSWORD in your environment. MYSQL_HOST defaults to localhost and MYSQL_DATABASE to ana. Use sample records only.

## Implementation notes

A desktop form depends on the local database schema. Moving connection details into environment variables lets each teammate configure their own database.

I learned how persistent records differ from the in-memory state of a stack and how to make those differences visible.

## Deployment

The Pages workflow publishes from `main`. [View the workflow](.github/workflows/pages.yml).
