## 👤 Project Author Details

- **Name:** Sanket Aghav
- **Email:** sankettaghav@gmail.com

# RecipeBot - Full Stack Application

A comprehensive full-stack application combining a Django REST backend with an Angular admin dashboard for managing recipes, users, and AI-powered chat interactions.


## 🎯 Project Overview

**RecipeBot** is a full-stack web application designed to manage recipes, user profiles, and facilitate AI-powered conversations. It consists of:

1. **Django Backend** (`RecipeBot-main/`) - REST API server with recipe management, user authentication, and AI-powered chat features
2. **Angular Admin Dashboard** (`AngularAdmin/`) - Modern, responsive admin panel for managing users, recipes, and system data

The application integrates with Google's Gemini AI to provide intelligent recipe recommendations and conversational assistance to users.

---


## ✨ Key Features

### Backend Features
- ✅ User authentication and authorization
- ✅ Recipe management (CRUD operations)
- ✅ User profile management with dietary preferences
- ✅ Chat history tracking
- ✅ API usage monitoring
- ✅ Admin user management
- ✅ Google Gemini AI integration
- ✅ RESTful API endpoints
- ✅ CORS support for frontend integration

### Frontend Features
- ✅ Admin authentication and login
- ✅ User management dashboard
- ✅ Recipe management interface
- ✅ User profile viewing
- ✅ Chat history visualization
- ✅ Responsive, modern UI
- ✅ Route guards and protected pages
- ✅ Real-time data updates

---

## 📦 Prerequisites

### System Requirements
- **Operating System:** Windows, macOS, or Linux
- **Python:** 3.10 or higher
- **Node.js:** v18 or higher
- **npm:** v9 or higher (comes with Node.js)
- **Git:** Latest version (for cloning the repository)

### Required Tools
- Command line/Terminal access
- Code editor (VS Code, PyCharm, etc.)

---

## 📁 Project Structure

```
Submission/
├── README.md (this file)
├── AngularAdmin/
│   ├── src/
│   │   ├── app/
│   │   │   ├── components/
│   │   │   │   ├── dashboard/
│   │   │   │   └── login/
│   │   │   ├── guards/
│   │   │   ├── services/
│   │   │   ├── app.routes.ts
│   │   │   ├── app.component.ts
│   │   │   └── app.component.scss
│   │   ├── index.html
│   │   ├── main.ts
│   │   └── styles.scss
│   ├── angular.json
│   ├── package.json
│   ├── tsconfig.json
│   └── README.md
│
└── RecipeBot-main/
    ├── mysite/
    │   ├── settings.py
    │   ├── urls.py
    │   ├── asgi.py
    │   ├── wsgi.py
    │   └── __init__.py
    ├── recipes/
    │   ├── models.py
    │   ├── views.py
    │   ├── serializers.py
    │   ├── urls.py
    │   ├── admin.py
    │   ├── forms.py
    │   ├── services.py
    │   ├── admin_views.py
    │   ├── admin_urls.py
    │   ├── signals.py
    │   ├── migrations/
    │   ├── management/
    │   ├── static/
    │   ├── templates/
    │   └── tests.py
    ├── manage.py
    ├── requirements.txt
    ├── db.sqlite3
    └── README.md
```

---

## 🚀 Installation & Setup

### Backend Setup (Django)

#### Step 1: Navigate to Backend Directory
```bash
cd RecipeBot-main
```

#### Step 2: Create a Python Virtual Environment
```bash
# On macOS/Linux
python3 -m venv venv

# On Windows
python -m venv venv
```

#### Step 3: Activate the Virtual Environment
```bash
# On macOS/Linux
source venv/bin/activate

# On Windows (Command Prompt)
venv\Scripts\activate

# On Windows (PowerShell)
venv\Scripts\Activate.ps1
```

**You should see `(venv)` prefix in your terminal after activation.**

#### Step 4: Install Required Dependencies
```bash
pip install -r requirements.txt
```

**Note:** This will install all necessary packages including:
- Django 6.0
- Django REST Framework
- django-cors-headers
- Google GenAI
- Pillow
- And other dependencies

#### Step 5: Apply Database Migrations
```bash
python manage.py migrate
```

#### Step 6: Create Admin Users (Optional)
If you want to create additional admin users, run:
```bash
python manage.py create_admin_users
```

---

### Frontend Setup (Angular)

#### Step 1: Navigate to Frontend Directory
```bash
cd AngularAdmin
```

#### Step 2: Install Angular Dependencies
```bash
npm install
```

**This will install all required packages including:**
- Angular 17.0.0
- Angular CLI
- Angular Router
- RxJS
- And other dependencies

---

## ▶️ Running the Application

### Starting the Django Backend

#### Prerequisites Met
Ensure you are:
1. In the `RecipeBot-main` directory
2. In the activated virtual environment (`(venv)` shown in terminal)

#### Start the Server
```bash
python manage.py runserver
```

**Expected Output:**
```
Watching for file changes with StatReloader
Performing system checks...

System check identified no issues (0 silenced).
February 09, 2026 - 10:00:00
Django version 6.0, using settings 'mysite.settings'
Starting development server at http://127.0.0.1:8000/
Quit the server with CONTROL-C.
```

**The backend will be available at:** `http://localhost:8000/`

---

### Starting the Angular Frontend

#### Prerequisites Met
Ensure you are in the `AngularAdmin` directory and have Node.js installed.

#### Start the Development Server
```bash
npm start
```

Or alternatively:
```bash
ng serve
```

**Expected Output:**
```
✔ Compiled successfully.

Application bundle generated successfully.
Local: http://localhost:4200/
```

**The frontend will be available at:** `http://localhost:4200/`

---

## 🔐 Environment Variables

### Backend Configuration

Create a `.env` file in the `RecipeBot-main` directory with the following variables:

```env
# Django Settings
DEBUG=True
SECRET_KEY=your-secret-key-here
ALLOWED_HOSTS=localhost,127.0.0.1

# Database
DATABASE_URL=sqlite:///db.sqlite3

# Google Gemini API
GOOGLE_GENAI_API_KEY=your-google-gemini-api-key

# CORS Settings
CORS_ALLOWED_ORIGINS=http://localhost:4200,http://localhost:3000

# Email Configuration (if needed)
EMAIL_BACKEND=django.core.mail.backends.console.EmailBackend
```

**Important:** Never commit `.env` files to version control. Add it to `.gitignore`.

---

## 🔑 Testing Credentials

### Admin Login (Angular Dashboard)

| Field | Value |
|-------|-------|
| **Username** | `admin1` |
| **Password** | `admin123` |

### Django API/Backend Login

| Field | Value |
|-------|-------|
| **Username** | `SanketAghav` |
| **Password** | `Sanket@8788` |


---

## 🛠️ Technology Stack

### Backend Technologies
- **Framework:** Django 6.0
- **API:** Django REST Framework 3.16.1
- **Database:** SQLite3 (default)
- **AI Integration:** Google GenAI
- **Authentication:** Django built-in auth + custom token auth
- **Image Processing:** Pillow 12.1.0
- **CORS:** django-cors-headers

### Frontend Technologies
- **Framework:** Angular 17.0.0
- **Language:** TypeScript 5.2
- **Styling:** SCSS
- **Build Tool:** Angular CLI 17.0.0
- **HTTP Client:** Angular HttpClient
- **Routing:** Angular Router
- **Reactive Programming:** RxJS 7.8.0

### Additional Technologies
- **Version Control:** Git
- **Package Management:** npm (Node Package Manager), pip (Python Package Manager)
- **Environment Management:** Python Virtual Environment

---

## 📂 Project Structure Details

### Backend (`RecipeBot-main/`)

#### Key Directories
- **`mysite/`** - Django project configuration
  - `settings.py` - Project settings and configurations
  - `urls.py` - Main URL routing
  - `asgi.py` - ASGI configuration for production
  - `wsgi.py` - WSGI configuration for production

- **`recipes/`** - Main Django app
  - `models.py` - Database models (Recipe, User, ChatHistory, etc.)
  - `views.py` - API views and endpoints
  - `serializers.py` - DRF serializers for data validation
  - `services.py` - Business logic and utilities
  - `urls.py` - App-specific URL routing
  - `admin.py` - Django admin configurations
  - `migrations/` - Database migration files

#### Key Files
- `manage.py` - Django management command utility
- `requirements.txt` - Python dependencies
- `db.sqlite3` - SQLite database file

---

### Frontend (`AngularAdmin/`)

#### Key Directories
- **`src/app/`** - Angular application source code
  - `components/` - Reusable Angular components
    - `dashboard/` - Main dashboard component
    - `login/` - Login component
  - `services/` - Angular services for API communication
    - `auth.service.ts` - Authentication service
    - `api.service.ts` - API communication service
  - `guards/` - Route guards for protection
    - `auth.guard.ts` - Authentication guard

#### Key Files
- `package.json` - Node.js dependencies and scripts
- `angular.json` - Angular CLI configuration
- `tsconfig.json` - TypeScript configuration
- `src/main.ts` - Application entry point
- `src/index.html` - Main HTML file
- `src/styles.scss` - Global styles

---