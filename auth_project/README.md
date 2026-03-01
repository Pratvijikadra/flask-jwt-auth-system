# 🔐 Flask JWT Authentication System

A production-ready authentication system built using Flask.  
This project implements secure user registration, login, and protected routes using JWT (JSON Web Tokens).

---

## 🚀 Features

- User Registration
- Secure Password Hashing
- User Login
- JWT Access Token
- JWT Refresh Token
- Protected Routes
- Role-based field support
- Modular Flask Architecture
- Database Migrations using Flask-Migrate

---

## 🛠 Tech Stack

- Python
- Flask
- Flask-SQLAlchemy
- Flask-JWT-Extended
- Flask-Migrate
- SQLite (can be replaced with PostgreSQL/MySQL)

---

## 📂 Project Structure

auth_project/
│
├── app/
│   ├── __init__.py
│   ├── extensions.py
│   ├── config.py
│   │
│   ├── models/
│   │     ├── __init__.py
│   │     └── user_model.py
│   │
│   ├── auth/
│   │     ├── __init__.py
│   │     ├── routes.py
│   │     └── decorators.py
│   │
│   └── utils/
│         └── response.py
│
├── .env
├── requirements.txt
└── run.py

---
## ⚙️ Setup Instructions

### 1️⃣ Clone Repository

```bash
git clone https://github.com/Pratvijikadra/flask-jwt-auth-system.git
cd flask-jwt-auth-system

2️⃣ Create Virtual Environment
python -m venv venv
venv\Scripts\activate     # Windows

3️⃣ Install Dependencies
pip install -r requirements.txt

4️⃣ Initialize Database
flask db init
flask db migrate
flask db upgrade

5️⃣ Run Application
python run.py

Server will start at:
http://127.0.0.1:5000/

🔐 API Endpoints
➤ Register

POST /api/auth/register

{
  "username": "pratvi",
  "email": "pratvi@gmail.com",
  "password": "123456"
}

➤ Login

POST /api/auth/login

{
  "email": "pratvi@gmail.com",
  "password": "123456"
}


Response:

{
  "access_token": "...",
  "refresh_token": "..."
}

➤ Protected Profile Route

GET /api/auth/profile

Header:

Authorization: Bearer <access_token>

🔒 Security Implementation
Password hashing using Werkzeug
JWT-based stateless authentication
Token validation using decorators
Identity stored securely inside token
Role field ready for RBAC implementation


👩‍💻 Author
Developed by Pratvi Jikadra