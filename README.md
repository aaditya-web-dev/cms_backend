# 🖥️ Content Management System (CMS) – Backend

A **scalable, secure, and modular Content Management System (CMS) backend** built using **Django REST Framework (DRF)**.  
This system is designed to manage **dynamic pages, nested sub-pages, reusable modular content sections**, and **user roles** with **JWT authentication** and **Role-Based Access Control (RBAC)**.

---

## ✨ Key Highlights

- 🔐 **JWT Authentication** for secure API access
- 👨‍💻 **Role-Based Access Control (RBAC)** with fine-grained permissions
- 📄 **Dynamic Pages & Sub-pages** with hierarchical structure
- 📂 **Modular Content Sections** reusable across pages
- ⚡ **Optimized Database Queries** using `select_related` & `prefetch_related`
- 🌐 **RESTful APIs** following production-grade REST standards
- 🛠️ **Modular & Scalable Architecture** suitable for enterprise use

---

## 🚀 Features

### 📄 Pages & Sub-pages Management
- Create, update, delete, and retrieve pages dynamically
- Support for nested sub-pages (parent-child hierarchy)
- Slug-based routing for SEO-friendly URLs
- Page status control (draft / published / archived)

---

### 📂 Content Sections
- Create reusable modular content sections
- Assign multiple sections to pages
- Control:
  - Section order per page
  - Active/inactive state
- Easy assignment and unassignment of sections
- Automatic order normalization to maintain hierarchy

---

### 👨‍💻 User Roles & Permissions
- Built-in roles:
  - **SuperAdmin**
  - **Admin**
  - **SEO**
  - Custom roles supported
- Fine-grained CRUD permissions per role
- Permissions enforced at:
  - View level
  - Serializer level
  - API action level

---

### 🔐 JWT-based Authentication
- Secure authentication using **JSON Web Tokens**
- Access & Refresh token support
- Token rotation and expiration handling
- Role-based access enforced after authentication

---

### 🌐 RESTful API Endpoints
- Standard CRUD endpoints with pagination
- Custom endpoints for:
  - Navigation tree generation
  - Section assignment
  - Section ordering
- Clean, predictable API responses
- Version-ready API structure (`/api/v1/`)

---

### ⚡ Optimized Performance
- Query optimization using:
  - `select_related`
  - `prefetch_related`
- Minimal payload responses using serializer field control
- Efficient ordering logic for content sections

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






