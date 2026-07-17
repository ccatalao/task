# Task

A simple Django CRUD app for managing tasks.

## Setup

```
python -m venv .venv
.venv\Scripts\Activate.ps1   # Windows PowerShell
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser   # optional, for /admin/
python manage.py runserver
```

Then visit http://127.0.0.1:8000/.

## Features

- List, create, view, edit, and delete tasks
- Each task has a title, description, and status (To Do / Doing / Done)
- Django admin available at `/admin/`
