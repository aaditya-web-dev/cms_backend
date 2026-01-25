# Content Management System (CMS) – Backend

A scalable and secure **Content Management System (CMS) backend** built using **Django REST Framework**, designed to manage dynamic pages, sub-pages, modular content sections, and user roles with **JWT authentication** and **Role-Based Access Control (RBAC)**.

---

## 🚀 Features

- RESTful APIs for managing:
  - Pages
  - Sub-pages
  - Content sections
  - User roles & permissions
- JWT-based authentication for secure API access
- Role-Based Access Control (RBAC) to enforce permission-driven operations
- Modular and reusable backend architecture
- Optimized database queries for improved performance
- Production-ready API structure following REST standards

---

## 🛠 Tech Stack

- **Backend:** Python, Django, Django REST Framework
- **Database:** MySQL
- **Authentication:** JWT (JSON Web Tokens)
- **Authorization:** Role-Based Access Control (RBAC)
- **API Testing:** Postman

---

## 📂 Project Structure (High Level)

```bash
cms_backend/
├── cms_backend/                # Django project configuration
│   ├── __init__.py
│   ├── asgi.py                 # ASGI configuration for async servers
│   ├── urls.py                 # Root URL configuration
|   └── settings.py             # settings
│   └── wsgi.py                 # WSGI configuration for deployment
│
├── content/                    # Content management app
│   ├── migrations/             # Database migrations
│   ├── admin.py                # Django admin customizations
│   ├── apps.py                 # App configuration
│   ├── models.py               # Database models
│   ├── serializers.py          # DRF serializers
│   ├── tests.py                # Unit and integration tests
│   ├── urls.py                 # App-level URL routing
│   └── views.py                # API views / business logic
│
├── core/                       # Core/shared application
│   ├── migrations/             # Database migrations
│   ├── utils/                  # Shared utility functions
│   ├── __init__.py
│   ├── admin.py                # Admin configurations
│   ├── apps.py                 # App configuration
│   ├── models.py               # Common/shared models
│   ├── permissions.py          # Custom permission classes
│   ├── serializers.py          # Common serializers
│   └── tests.py                # Core app tests
│
└── manage.py                   # Django management script

```

---

## 🔐 Authentication & Authorization

- Implemented **JWT-based authentication** for stateless and secure user sessions
- Role-based access control ensures:
  - Only authorized users can create, update, or delete content
  - Permissions are enforced at the API level

---

## 📡 API Capabilities

- Create, read, update, and delete pages and sub-pages
- Manage modular content sections dynamically
- Secure endpoints with JWT authentication
- Clean, reusable, and scalable API architecture

---

## 🧪 API Testing

- APIs tested and validated using **Postman**
- Ensured:
  - Correct request/response handling
  - Secure access control
  - Compliance with REST standards

---






