# Translator Chatbot

A powerful, full-stack **AI Language Translator & Text-to-Speech (TTS) Web Application** built with **Django**, **Bootstrap 5**, and Python speech-processing libraries.

---

## Features

- **Multi-Language Translation**: Instant real-time translation powered by `deep-translator` (Google Translate integration).
- **Speech Recognition**: Voice-to-text translation capability using Python's `speech_recognition`.
- **Text-to-Speech (TTS)**: Audio playback of translations powered by `gTTS` and fallback `pyttsx3` support.
- **Secure Authentication**: Custom User model based on email login, registration, and session management.
- **CSRF Protection**: Fully secured AJAX forms with proper CSRF token handling and `@ensure_csrf_cookie` view protection.
- **Admin Dashboard**:
  - Manage users (add, edit staff permissions, delete).
  - Inspect SQLite database tables and schema directly from the web interface.
- **Modern UI/UX**: Clean gradient designs, glassmorphism cards, micro-animations, responsive layout with Bootstrap 5 & SVG/FontAwesome icons.

---

## Tech Stack

- **Backend**: Python 3.10+, Django 4.2
- **Database**: SQLite3 (Default)
- **NLP & Speech Libraries**:
  - `deep-translator` (Translation engine)
  - `gTTS` / `pyttsx3` (Text-to-Speech engines)
  - `SpeechRecognition` (Voice input processing)
  - `pdfplumber` & `python-docx` (Document text extraction)
- **Frontend**: HTML5, Vanilla CSS3, JavaScript (Fetch API), Bootstrap 5.3, FontAwesome 6 SVG Icons

---

## Project Structure

```text
project/
├── cookies.txt
└── translator_chatbot/
    ├── check_db.py             # Utility script to inspect database users & sessions
    ├── create_admin.py         # Script to generate default admin user
    ├── db.sqlite3              # SQLite database file
    ├── manage.py               # Django management script
    ├── requirements.txt        # Python package dependencies
    ├── chatbot/                # Primary Django application
    │   ├── admin.py
    │   ├── apps.py
    │   ├── forms.py
    │   ├── models.py           # User, Translation, Contact, UserLanguage models
    │   ├── urls.py             # Route definitions
    │   └── views.py            # Translation, TTS, Auth, and Admin logic
    ├── templates/              # HTML Templates
    │   ├── admin_dashboard.html
    │   ├── chatbot.html        # Main interactive translation UI
    │   ├── home.html           # Landing page
    │   ├── login.html          # Authentication login page
    │   ├── manage_users.html   # Admin user management
    │   ├── register.html       # Authentication registration page
    │   └── view_database.html  # Database table viewer
    └── translator_chatbot/     # Django project configuration
        ├── settings.py         # Settings & middleware configuration
        ├── urls.py             # Root URL routing
        └── wsgi.py
```

---

## Quick Start Guide

### 1. Prerequisites
- Python 3.10 or higher installed.

### 2. Set Up Virtual Environment & Install Dependencies

Open your terminal in the `translator_chatbot` directory:

```bash
cd translator_chatbot

# Create virtual environment (if not already created)
python -m venv .venv

# Activate virtual environment
# Windows (PowerShell):
.venv\Scripts\Activate.ps1
# Windows (CMD):
.venv\Scripts\activate.bat
# Linux/macOS:
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### 3. Run Database Migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### 4. Create Admin Account

To generate the default admin user account, run:

```bash
python create_admin.py
```

#### Default Admin Credentials:
- **Email**: `admin@example.com`
- **Username**: `admin`
- **Password**: `admin123`

### 5. Start the Development Server

```bash
python manage.py runserver
```

Open your browser and navigate to:
**[http://127.0.0.1:8000/](http://127.0.0.1:8000/)**

---

## Application Routes & Endpoints

| URL Route | View / Function | Access | Description |
| :--- | :--- | :--- | :--- |
| `/` | `landing_page` | Public | Landing / Home page with feature highlights and contact form |
| `/login/` | `login_view` | Public | User authentication login page |
| `/register/` | `register_view` | Public | New user registration page |
| `/chatbot/` | `chatbot_view` | Authenticated | Main interactive translation and TTS interface |
| `/translate/` | `translate` | Authenticated (POST) | API endpoint handling text/audio translation requests |
| `/speak/` | `speak` | Authenticated (POST) | API endpoint generating base64 audio for text playback |
| `/admin-dashboard/`| `admin_dashboard` | Admin / Staff | Admin overview with system metrics |
| `/manage-users/` | `manage_users` | Admin / Staff | User list, account creation, and user deletion |
| `/view-database/` | `view_database` | Admin / Staff | SQLite table structure and live data browser |
| `/logout/` | `logout_view` | Authenticated | Logs out current session and redirects to home |

---

## Security Features

- **CSRF Token Handling**: Django `CsrfViewMiddleware` enabled across all endpoints.
- **Cookie Security**: `@ensure_csrf_cookie` decorator applied to render views to ensure the `csrftoken` cookie is dispatched for AJAX fetch headers (`X-CSRFToken`).
- **Custom User Model**: Authentication uses normalized `email` fields via a custom `UserManager`.

---

## License

This project is open-source and available for educational and commercial development.
