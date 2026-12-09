# To-Do List App (Streamlit)

A clean and simple **to-do list web app** built with **Python and Streamlit**.
Add tasks with categories, tick them off, filter them, delete them, and your list is saved
automatically, so your tasks are still there the next time you open the app.

## Demo
![Demo](demo/todo_app_demo.gif)

## Features
- **Add tasks** from the sidebar with a category: Work, Personal, Urgent or Others
- **Mark tasks as completed** with a checkbox (completed tasks appear with a strikethrough)
- **Filter tasks** by category (All, Work, Personal, Urgent, Others)
- **Delete** any single task with the trash button
- **Clear all completed tasks** with one click
- **Automatic saving:** tasks are stored in a local `tasks_data.json` file, so nothing is lost when you close the app

## Tech stack
Python 3.8+, Streamlit, JSON (for storage)

## Installation

```bash
git clone https://github.com/YOUR_USERNAME/Todo-App-Streamlit.git
cd Todo-App-Streamlit
pip install -r requirements.txt
```

## Usage

```bash
streamlit run app.py
```

The app opens in your browser at `http://localhost:8501`.

### How to use
1. Type a task in **Task Description** in the sidebar and choose a **Category**.
2. Click **Add Task**.
3. Tick the checkbox next to a task when it is done.
4. Use **Filter by Category** to see only one type of task.
5. Click the trash icon to delete a task, or **Clear All Completed Tasks** to remove all finished ones.

## How the data is stored
Tasks are saved in `tasks_data.json` in the project folder. Each task looks like this:

```json
{
  "id": "f4cad94e55644239b66207d888f978ac",
  "task": "Pay electricity bill",
  "category": "Personal",
  "completed": true
}
```

This file is created automatically and is listed in `.gitignore`, so your personal tasks are not uploaded to GitHub.

## Project structure
```
Todo-App-Streamlit/
├── app.py
├── requirements.txt
├── README.md
├── LICENSE
├── .gitignore
├── demo/
│   ├── todo_app_demo.gif
│   └── todo_app_demo.mp4
└── images/
    └── screenshot.png
```

## Future improvements
- Due dates and reminders
- Edit an existing task
- Search tasks
- Multiple users with login

## Author
Rimsha Abbas

## License
MIT License - see the [LICENSE](LICENSE) file.
