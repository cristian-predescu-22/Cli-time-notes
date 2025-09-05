Perfect choice 🎯 — a CLI Time Tracker is small, useful, and touches nearly every professional tool. Let’s map it out so you know what tools you’ll use and what your learning/progress roadmap looks like.


---

📌 Project: CLI Time Tracker with PostgreSQL


---

🛠 Tools You’ll Use

Core Project

Python → language for the CLI.

click or argparse → for CLI argument parsing.

PostgreSQL → database to store time logs.

SQLAlchemy → ORM (models, queries).

Alembic → database migrations.


Professional Workflow

Git & GitHub → version control, hosting, PRs/issues.

Docker → containerize the app.

Docker Compose → run app + Postgres together.

pytest → automated testing.

GitHub Actions → CI (tests run on push/PR).

Black, Ruff/Flake8, mypy → formatting, linting, type checking.

pre-commit hooks → enforce code quality before commits.

MkDocs/Sphinx → documentation, deployed on GitHub Pages.

PyPI/TestPyPI → package & install with pip install timetracker.



---

📂 Core Features

1. Start tracking a task

timetracker start "writing blog"

→ Inserts row into DB with start timestamp.


2. Stop tracking a task

timetracker stop

→ Updates last “active” task with end timestamp.


3. View report

timetracker report --day
timetracker report --week

→ Summarizes total time spent.


4. List tasks

timetracker list --status active
timetracker list --all




---

📈 Roadmap: Start → Finish

Here’s how your project progression might look, step by step.
Each phase = you read official docs, try examples, then implement.


---

Phase 1 — Setup & Git Basics

Install Python + PostgreSQL on Ubuntu.

Create timetracker/ project folder.

Initialize git, create GitHub repo, push first commit.

Write a README.md with project goals.


Docs to read:

Git basics (git init, git add, git push).

GitHub docs (repos, PRs, issues).



---

Phase 2 — Core CLI (Prototype)

Use click to create a basic CLI with commands: start, stop, list.

Store data temporarily in JSON or in-memory (to get the CLI working fast).


Docs to read:

Click docs

Python datetime module docs.



---

Phase 3 — Database Integration

Write a docker-compose.yml with a Postgres container.

Add SQLAlchemy models: Task, Session (start/end time).

Add Alembic migrations to create tables.


Docs to read:

PostgreSQL docs

SQLAlchemy ORM docs

Alembic migrations



---

Phase 4 — Implement Features

timetracker start inserts a row.

timetracker stop updates the row.

timetracker report queries DB for summaries.

timetracker list shows open/closed tasks.


Docs to read:

SQLAlchemy query guide.

PostgreSQL date/time functions.



---

Phase 5 — Testing & CI/CD

Write pytest tests for CLI + DB.

Configure GitHub Actions to:

Spin up a Postgres service.

Run your tests automatically.



Docs to read:

pytest docs

GitHub Actions workflows guide.



---

Phase 6 — Code Quality

Add Black (formatter), Ruff/Flake8 (linting), mypy (type checking).

Configure pre-commit hooks so they run before commits.


Docs to read:

Black

Ruff

pre-commit



---

Phase 7 — Packaging

Add pyproject.toml.

Make timetracker installable with pip install -e ..

Test uploading to TestPyPI.


Docs to read:

Python packaging guide



---

Phase 8 — Documentation

Add docstrings + usage examples.

Use MkDocs or Sphinx to generate docs.

Deploy docs to GitHub Pages.


Docs to read:

MkDocs

Sphinx



---

Phase 9 — Dockerization

Write Dockerfile for the app.

Update docker-compose.yml so:

docker compose up runs Postgres + your app.

You can run docker compose run cli start "task".



Docs to read:

Dockerfile reference

Docker Compose docs



---

Phase 10 — Polish & Optional Extras

Add ASCII charts for reports (e.g. hours/day).

Add tags/categories for tasks.

Export reports to CSV/Markdown.

Add a Makefile (make test, make build, etc.).

Write final README with badges, usage examples, and screenshots.



---

✅ By the end:
You’ll have a professional-grade CLI tool, fully containerized, tested, packaged, documented, and hosted on GitHub — basically what real dev teams build, but small enough for you to finish.


---

Would you like me to draft a minimal project skeleton (folder structure + click CLI entry + docker-compose.yml + Postgres service) so you can start Phase 1–2 right away?

Got it 👍 — there is a package on PyPI called time-tracker (and a few similar ones), but for your project we’ll build everything from scratch. So let’s just call it “core time tracker code”.

And yes — we’ll make it a CLI tool where you control everything through args/options.


---

📌 Core Time Tracker Code — CLI Design

We’ll use Python + click (or argparse if you prefer) to define the CLI commands and their arguments.


---

🎯 CLI Commands & Arguments

1. Start Tracking

timetracker start "task name" [OPTIONS]

Args/Options:

task name → required (string, e.g., "writing blog")

--tag or -t → optional, add category/tag (e.g., --tag work)

--project or -p → optional, assign to project



---

2. Stop Tracking

timetracker stop [OPTIONS]

Args/Options:

--task-id → optional, stop a specific task (default = last active one)



---

3. List Tasks

timetracker list [OPTIONS]

Args/Options:

--status → choices: active, completed, all (default = active)

--limit → number of tasks to show (default = 10)



---

4. Report

timetracker report [OPTIONS]

Args/Options:

--day YYYY-MM-DD → report for a specific day

--week YYYY-WW → report for a week

--month YYYY-MM → report for a month

--project → filter by project

--tag → filter by tag

--format → output format: table (default), json, csv



---

5. Delete / Edit Task

timetracker delete TASK_ID
timetracker edit TASK_ID [OPTIONS]

Edit Options:

--name → new task name

--tag → update tag

--project → update project

--start / --end → adjust times



---

6. Database Management (admin utilities)

timetracker init-db
timetracker migrate

For DB setup + Alembic migrations.


---

📂 Project Skeleton (very first version)

timetracker/
├── core_time_tracker/       # main package
│   ├── __init__.py
│   ├── cli.py               # CLI entrypoint
│   ├── db.py                # SQLAlchemy engine/session
│   ├── models.py            # Task model
│   ├── commands.py          # logic for start/stop/list/report
│   └── utils.py             # helper functions (dates, formatting)
├── migrations/              # Alembic migrations
├── tests/                   # pytest tests
├── Dockerfile
├── docker-compose.yml
├── pyproject.toml
├── README.md
└── .github/workflows/ci.yml


---

✅ Next Step

We’ll begin with a barebones cli.py that defines these commands (but doesn’t yet connect to Postgres). Then in later phases, we’ll wire it to SQLAlchemy + Alembic + Docker.


---

Would you like me to write the first draft of cli.py (just the command definitions + args, no DB yet) so you can start Phase 2 (Core CLI Prototype)?

