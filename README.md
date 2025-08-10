# 📝 Django + React Notes App

A full-stack **Notes Application** built with **Django REST Framework** (backend) and **React** (frontend), featuring **JWT authentication** for secure login and registration, and deployment-ready for production.

---

## 📌 Features

### **Backend (Django)**
- 🔐 **JWT Authentication** with registration & login endpoints
- 📂 **Notes API**:
  - Create, view, and delete notes
  - Notes are user-specific (private)
- 🛡️ Protected routes to prevent unauthorized access
- 🗄️ Uses PostgreSQL or SQLite for storage
- 🚀 Ready for production deployment

### **Frontend (React)**
- 🎨 Clean and responsive UI
- 🔑 Login & Register pages
- 📝 Notes dashboard:
  - Add new notes
  - View your notes
  - Delete notes
- 🔄 Axios for API requests with JWT token in headers
- 🌐 Client-side routing with protected pages

---

## 🛠️ Tech Stack

**Backend:**
- [Django](https://www.djangoproject.com/)
- [Django REST Framework](https://www.django-rest-framework.org/)
- [djangorestframework-simplejwt](https://django-rest-framework-simplejwt.readthedocs.io/en/latest/)

**Frontend:**
- [React](https://reactjs.org/)
- [Axios](https://axios-http.com/)
- [React Router](https://reactrouter.com/)

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/Bilal11123/notes-app.git
cd notes-app
```
---
## ⚙️ Run Code

### Open a cmd for backend
```bash
cd backend
pip install -r requirements.txt
python manage.py runserver
```

### Open another cmd for frontend
```bash
cd frontend
npm run dev
```
