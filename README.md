# 🏥 Doctors Portal – REST API

A RESTful API for managing doctors, patients, and appointments, built as part of a backend coding challenge.

The goal of this project was to design and implement a simple booking system with authentication and user-specific data access.

---

## 🚀 About the Project

This project was created as part of a technical challenge to evaluate backend development skills.  
It focuses on building a clean and functional REST API using Django and Django REST Framework.

The system models a basic healthcare booking platform where users can manage patients, doctors, and appointments.

---

## 🛠️ Features

- Manage patients, doctors, and appointments via REST API
- JWT / authentication-based access control
- User-specific appointment visibility
- Full CRUD operations (GET, POST, DELETE)
- Clean separation of models and endpoints

---

## 📘 API Endpoints

### Public Endpoints

**GET /api/patients/**
- Retrieve all patients

**GET /api/doctors/**
- Retrieve all doctors

---

### Protected Endpoints (Authentication Required)

**GET /api/appointments/**
- Retrieve appointments for the authenticated user only

**POST /api/appointments/**
- Create a new appointment

**DELETE /api/appointments/<id>/**
- Delete an appointment (owned by the user)

---

## 🧩 Tech Stack

- Python
- Django
- Django REST Framework
- SQLite

---

## 🔐 Authentication

Some endpoints require authentication.  
Authenticated users can only access and manage their own appointments.

---

## ▶️ Getting Started

```bash
# Clone the repository
git clone https://github.com/Rio741/doctors-portal.git

# Navigate into the project
cd doctors-portal

# Create virtual environment
python -m venv venv

# Activate environment (Windows)
venv\Scripts\activate

# Activate environment (Mac/Linux)
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Apply migrations
python manage.py migrate

# Start the server
python manage.py runserver