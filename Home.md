# Practical Python Programming — Course Wiki

> **From first script to full-stack: hands-on, code-first, no fluff.**
>
> **Author:** Prof. Etemi Joshua Garba | **Year:** 2025 | **License:** MIT

---

## 📚 Course Overview

This repository is a **complete, runnable companion** to the *Practical Python Programming* course. Every file was lifted from a slide in the course deck and turned into a working program you can execute, read, and modify. The course teaches Python the way you actually use it — **the code is the lesson; explanations stay short.**

The material is organized in three progressive parts, culminating in a full-stack capstone that ties all three advanced layers together.

### Learning Objectives

By working through this repository you will be able to:

- ✅ Write and run Python scripts using variables, control flow, and functions
- ✅ Structure larger programs with modules, files/JSON, exceptions, and OOP
- ✅ Build a user interface, reason about algorithmic cost, and persist data
- ✅ Assemble a layered application: **Frontend → Logic → Backend → Database**

---

## 🗂️ Repository Structure

```
practical-python-programming/
├── README.md                 # Main documentation
├── LICENSE                   # MIT License
├── CONTRIBUTING.md           # Contribution guidelines
├── requirements.txt          # Part 3 + Capstone dependencies
├── .gitignore
├── docs/
│   ├── course-guide.md       # How the repo follows the 3-part course
│   └── slide-to-code-map.md  # Every source file → its slide & topic
└── src/
    ├── part1_beginners/      # 9 runnable scripts
    ├── part2_intermediate/   # 10 runnable scripts
    ├── part3_advanced/
    │   ├── frontend/         # Tkinter, Streamlit
    │   ├── logic/            # Big-O, binary search, stacks/queues
    │   └── backend/          # SQLite, repository, FastAPI
    └── capstone/             # Student Results Portal (all layers)
```

---

## 🎯 Prerequisites

- **Python 3.12+**
- A terminal and an editor (VS Code + official Python extension recommended)
- Curiosity — the only real prerequisite

---

## ⚙️ Setup

```bash
# Clone and create an isolated environment per project
python -m venv .venv
source .venv/bin/activate        # macOS / Linux
.venv\Scripts\activate           # Windows

pip install -r requirements.txt  # Only needed for Part 3 and Capstone
```

**Parts 1 and 2 use only the standard library — no install required.**

---

## 📖 Part 1 — Absolute Beginners (`src/part1_beginners/`)

**Zero to writing useful scripts:** printing and running code, variables and types, operators, strings, `if/elif/else`, `for`/`while`, the four core collections, and functions. Closes with the **Number Guessing Game**, which combines input, loops, conditionals, and functions.

Everything here uses only the standard library.

### Files & Slide Mapping

| Slide | Topic | File | Description |
|------:|-------|------|-------------|
| 4 | Setup & Your First Program | `hello.py` | Print, run, basic syntax |
| 5 | Variables & Core Data Types | `types.py` | int, float, str, bool, None |
| 6 | Operators & Expressions | `operators.py` | Arithmetic, comparison, logical |
| 7 | Working with Strings | `strings.py` | f-strings, methods, slicing |
| 8 | Decisions: if / elif / else | `grading.py` | Conditional logic |
| 9 | Repeating Work: for & while | `loops.py` | Iteration patterns |
| 10 | Collections: list, tuple, dict, set | `collections_demo.py` | Four core data structures |
| 11 | Functions | `functions.py` | Definitions, parameters, returns |
| 12 | Mini-Project: Number Guessing Game | `guessing_game.py` | Combines all Part 1 concepts |

### Running Part 1

```bash
python src/part1_beginners/hello.py
python src/part1_beginners/guessing_game.py
```

---

## 📖 Part 2 — Intermediate (`src/part2_intermediate/`)

**From scripts to well-structured programs:** your own modules and virtual environments, files and JSON, exception handling, comprehensions and lambdas, object-oriented programming (classes, inheritance, dunder methods), and generators and decorators. Closes with the **Contact Book CLI**, which combines OOP, JSON persistence, exceptions, and comprehensions.

### Files & Slide Mapping

| Slide | Topic | File | Description |
|------:|-------|------|-------------|
| 14 | Modules, pip & Virtual Environments | `utils.py`, `modules_demo.py` | Import system, packaging |
| 15 | Files & JSON | `persist.py` | File I/O, JSON serialization |
| 16 | Error Handling | `errors.py` | try/except, custom exceptions |
| 17 | Comprehensions & Lambdas | `concise.py` | List/dict/set comprehensions |
| 18 | OOP I: Classes | `oop_basics.py` | Classes, attributes, methods |
| 19 | OOP II: Inheritance & Dunder Methods | `oop_inherit.py` | Inheritance, `__str__`, `__repr__` |
| 20 | Generators & Decorators | `generators_demo.py`, `decorators_demo.py` | yield, @decorator syntax |
| 21 | Mini-Project: Contact Book (CLI) | `contact_book.py` | Full CLI application |

### Running Part 2

Run from inside the folder so local imports resolve:

```bash
cd src/part2_intermediate
python oop_inherit.py            # imports BankAccount from oop_basics.py
python contact_book.py           # interactive CLI
cd -
```

---

## 📖 Part 3 — Advanced (`src/part3_advanced/`)

Real applications have three layers; learn each one independently.

### 3A — Frontend (UI/UX) (`src/part3_advanced/frontend/`)

The UI collects input and shows output; logic lives elsewhere.

| Slide | Topic | File | Description |
|------:|-------|------|-------------|
| 25 | Tkinter: A Desktop App | `temp_gui.py` | Native desktop GUI |
| 26 | Streamlit: Web UIs | `loan_app.py` | Interactive web dashboard |

```bash
# Tkinter (needs a display)
python src/part3_advanced/frontend/temp_gui.py

# Streamlit
streamlit run src/part3_advanced/frontend/loan_app.py
```

### 3B — Logic (Algorithms & Data Structures) (`src/part3_advanced/logic/`)

Pure Python, no framework. Reasoning about algorithmic cost and data structures.

| Slide | Topic | File | Description |
|------:|-------|------|-------------|
| 27 | Big-O: How Code Scales | `big_o.py` | Time complexity intuition |
| 28 | Searching & Sorting | `searching.py` | Binary search, sorting algorithms |
| 29 | Stacks, Queues & When to Use What | `structures.py` | LIFO, FIFO, heap operations |

```bash
python src/part3_advanced/logic/searching.py
python src/part3_advanced/logic/structures.py
```

### 3C — Backend (Data Access & Database) (`src/part3_advanced/backend/`)

SQLite with parameterized queries, the repository/DAL pattern, and a FastAPI service. Only the repository writes SQL.

| Slide | Topic | File | Description |
|------:|-------|------|-------------|
| 30, 32 | Data Access Layer / Repository Pattern | `repository.py` | DAL pattern, in-memory demo |
| 31 | SQLite: A Real Database | `db.py` | SQLite operations |
| 33 | REST API with FastAPI | `api.py` | FastAPI endpoints |

```bash
cd src/part3_advanced/backend
python repository.py              # in-memory demo
uvicorn api:app --reload         # REST API at http://127.0.0.1:8000/docs
cd -
```

---

## 🎓 Capstone — Student Results Portal (`src/capstone/`)

**One project wiring all three advanced layers together:**
Streamlit dashboard → FastAPI API → pure-Python logic → repository DAL → SQLite.

Calls flow down, data flows up, and no layer skips a level.

### Architecture

```
dashboard.py   Frontend  (Streamlit)   search a student, chart scores
api.py         API       (FastAPI)     add score, transcript, top students
logic.py       Logic     (pure Python) GPA, ranking, duplicate detection
repository.py  DAL       (SQL only)    parameterized queries
database.py    Database  (SQLite)      students, courses, scores
```

### Definition of Done (from the slide)

- [x] UI never imports `sqlite3`
- [x] All queries parameterized
- [x] Logic functions are unit-testable (`logic.py` is pure)
- [x] README with run instructions
- [x] `requirements.txt` committed

### Running the Capstone

```bash
cd src/capstone

# 1. Start the API (creates results.db)
uvicorn api:app --reload

# 2. In another terminal, launch the dashboard
streamlit run dashboard.py
```

---

## 📋 Documentation Index

| Document | Purpose |
|----------|---------|
| [`README.md`](../README.md) | Main project documentation |
| [`docs/course-guide.md`](../docs/course-guide.md) | Teaching arc, part by part |
| [`docs/slide-to-code-map.md`](../docs/slide-to-code-map.md) | Every `.py` file → its slide |
| [`src/capstone/README.md`](../src/capstone/README.md) | Capstone walkthrough & definition of done |

---

## 🔄 Use, Adoption & Reuse

This project is released under the **MIT License**. You may:

- ✅ Use, copy, modify, merge, publish, distribute
- ✅ Build upon it — for teaching, learning, or production
- ✅ **Without seeking explicit permission**

Attribution is appreciated but the only formal requirement is keeping the license notice. If you prefer a public-domain dedication instead, The Unlicense is a drop-in alternative that this project is equally comfortable being released under.

---

## 👤 Author

**Prof. Etemi Joshua Garba** — course design, slides, and source code, 2025.

---

## 🔗 Quick Links

- **Repository:** https://github.com/etemigarba/practical-python-programming
- **Issues:** https://github.com/etemigarba/practical-python-programming/issues
- **License:** [MIT](https://opensource.org/licenses/MIT)