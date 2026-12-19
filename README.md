# TaskMaster — Project & Task Management

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Django 5.2](https://img.shields.io/badge/Django%205.2-092E20?style=flat-square&logo=django&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

A team project-management app built with Django and Tailwind CSS. Teams create projects, add members,
and move tasks across a Kanban board, with roles controlling who can do what.

---

## Screenshots

<img width="100%" alt="Dashboard" src="https://github.com/user-attachments/assets/55a8b899-298c-452b-99be-a451d81477de" />
<p align="center"><em>Dashboard</em></p>

<img width="100%" alt="Project Kanban board" src="https://github.com/user-attachments/assets/8d32497b-707a-4456-aaf9-e81a9ffbd6bf" />
<p align="center"><em>Project Kanban board</em></p>


---

## Features

**Accounts and roles**
- Custom user model with **Admin / Manager / Member** roles, avatar, bio and phone
- Registration, login, logout, profile and settings pages

**Projects**
- Create, edit and delete projects; assign team members
- Status lifecycle from *Planning* to *Completed*
- Automatic progress percentage from completed tasks
- Due dates with overdue detection

**Tasks**
- Kanban board: **To Do → In Progress → Review → Completed**
- Assignee, priority and due date
- Status updates from the board (`/tasks/<id>/update-status/`)
- Threaded comments on each task
- Attachment model for file uploads

**Dashboard**
- Counts of projects and tasks, recent activity and quick actions

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python, Django 5.2 |
| Database | SQLite (development) |
| Frontend | Django templates, Tailwind CSS, JavaScript |
| Media | Pillow (avatars and attachments) |

---

## Data Model

```
CustomUser ──< Project (owner, members M2M)
                 └──< Task (assignee, priority, status, due_date)
                        ├──< Comment (author)
                        └──< Attachment (file)
```

Business logic lives on the models — for example `Project.get_progress()` and `is_overdue()` on projects and tasks.

---

## Project Structure

```
taskmaster/     Settings and root URLs
accounts/       Custom user, auth and profile views
projects/       Project CRUD, dashboard, Kanban board
tasks/          Task CRUD, status updates, comments
templates/      Tailwind-styled templates
```

### Main routes

| Route | Page |
|---|---|
| `/login/`, `/register/` | Authentication |
| `/projects/dashboard/` | Dashboard |
| `/projects/` | All projects |
| `/projects/<id>/` | Project detail + Kanban board |
| `/tasks/<id>/` | Task detail + comments |
| `/profile/` | User profile |

---

## Local Setup

**Prerequisites:** Python 3.10+, pip

```bash
git clone https://github.com/Shivam-123-yadav/TaskMaster.git
cd TaskMaster

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install -r requirements.txt
```

### Configuration

Secrets are read from environment variables, never committed. Copy the template and fill it in:

```bash
cp .env.example .env
```

| Variable | Purpose |
|---|---|
| `DJANGO_SECRET_KEY` | Django cryptographic signing key |
| `DJANGO_DEBUG` | `True` locally, `False` in production |
| `DJANGO_ALLOWED_HOSTS` | Comma-separated hostnames, e.g. `localhost,127.0.0.1` |

### Run

```bash
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Open http://127.0.0.1:8000/ (admin panel at `/admin/`).

---

## Author

**Shivam Yadav** — Python / Django Developer · [GitHub](https://github.com/Shivam-123-yadav)
