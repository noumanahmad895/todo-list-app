# ✅ Python CLI To-Do List Application

A lightweight, menu-driven command-line task manager built in Python featuring full CRUD (Create, Read, Update, Delete) operations, input validation, and persistent local storage using JSON.

---

## ✨ Features
* **Add Tasks:** Create new tasks with empty-input validation.
* **View Tasks:** Display all tasks numbered sequentially with live status indicators (`[Pending]` or `[Done]`).
* **Mark Tasks as Done:** Update task completion status by task number.
* **Delete Tasks:** Remove tasks safely with index bounds and error handling (`try/except`).
* **Persistent JSON Storage:** Automatically loads existing tasks on startup and saves all updates to `tasks.json` upon exit.

---

## 🛠️ Tech Stack
* **Language:** Python 3.x
* **Built-in Modules:** `json` (data serialization), `os` (file path verification)

---

## 🚀 How to Run
1. **Clone the repository:**
   ```bash
   git clone https://github.com/noumanahmad895/todo-list-app.git
   cd todo-list-app
   ```
2. **Run the Python script:**
   ```bash
   python todo.py
   ```
   *(Replace `todo.py` with your actual `.py` filename if different. A `tasks.json` file will automatically be created in the same folder when you exit the menu.)*
