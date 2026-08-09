# Quiz App (Django)

A multi-category quiz application built with Django and Bootstrap 4. Users can register, log in, take timed quizzes, and view their attempt history. Admins can manage users, quizzes, and results through a custom dashboard.

> **Status:** 🚧 In Progress — Day 3 of 9 complete

---

## Features

### ✅ Implemented (Day 1)
- Django project (`quiz_project`) and app (`core`) scaffolding
- Base layout with header, navbar, and footer
- Bootstrap 4 integration via CDN
- Static files configuration (`static/css`, `static/js`)
- Home page view and URL routing

### ✅ Implemented (Day 2)
- User registration view (`core/views.py` → `register`)
- Registration form template with Bootstrap 4 styling (`templates/core/register.html`)
- Server-side validation: password match, duplicate username, duplicate email
- Passwords hashed with `make_password()` before saving
- Success/error feedback via Django's messages framework

### ✅ Implemented (Day 3)
- Login view with `authenticate()` / `login()` (`core/views.py` → `login_view`)
- Logout view protected with `@login_required` (`core/views.py` → `logout_view`)
- Login form template (`templates/core/login.html`)
- Error message on invalid username/password
- Navbar updated to show "Hello, {username}" + Logout when authenticated, or Login/Register links when not
- `LOGIN_URL = '/login/'` set in `settings.py` for protecting future views
- Registration's `redirect('login')` now resolves correctly — the `NoReverseMatch` issue from Day 2 is resolved

### 🔜 Planned (Day 4–9)
- Quiz categories & models (Category, Quiz, Question, Option) (Day 4)
- Quiz attempt flow — one question at a time, with timer (Day 5)
- Store user answers & attempt history (Day 6)
- Admin dashboard for users, quizzes, and results (Day 7)
- UI polish and per-quiz countdown timer (Day 8)
- Admin user management — add/edit/delete + bulk CSV upload (Day 9)

---

## Tech Stack

- **Backend:** Python, Django 5+
- **Frontend:** Bootstrap 4, HTML, JavaScript, jQuery
- **Database:** SQLite (default, dev)

---

## Prerequisites

- Python 3.8+
- pip
- virtualenv (recommended)

---

## Getting Started

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd quiz_app
   ```

2. **Create and activate a virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate   # Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install django
   ```

4. **Apply migrations**
   ```bash
   python manage.py migrate
   ```

5. **Run the development server**
   ```bash
   python manage.py runserver
   ```

6. **Open the app**
   Visit [http://127.0.0.1:8000/](http://127.0.0.1:8000/) in your browser.

---

## Project Structure

```
quiz_app/
├── quiz_project/
│   ├── settings.py
│   ├── urls.py
│   └── ...
├── core/
│   ├── views.py
│   ├── models.py
│   ├── admin.py
│   └── ...
├── templates/
│   └── core/
│       ├── base.html
│       └── home.html
├── static/
│   ├── css/
│   │   └── style.css
│   └── js/
│       └── script.js
└── manage.py
```

---

## Roadmap

| Day | Milestone |
|-----|-----------|
| 1 | Project setup, base layout, static files ✅ |
| 2 | User registration system ✅ |
| 3 | User login & logout ✅ |
| 4 | Quiz categories & models |
| 5 | Quiz attempt logic (MCQ, timer) |
| 6 | Store answers & attempt history |
| 7 | Admin dashboard |
| 8 | UI polish & per-quiz timer |
| 9 | Admin user management (single + bulk CSV) |

---

## License

This project is for learning purposes.