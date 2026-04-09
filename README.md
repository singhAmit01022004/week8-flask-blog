# 📝 Week 8: Modular Flask Blog

A professional, scalable blog application built with Python and the Flask web framework. This project utilizes the **Application Factory Pattern** and **Blueprints** to ensure the codebase remains maintainable and organized as features grow.

## 🚀 Features

* **User Authentication**: Secure registration and login system using `Flask-Login` and `Bcrypt` password hashing.
* **CRUD Functionality**: Logged-in users can Create, Read, Update, and Delete their own blog posts.
* **Database Management**: Structured SQLite database using `Flask-SQLAlchemy` with relationships between Users, Posts, and Comments.
* **Responsive UI**: Clean, mobile-friendly frontend styled with **Bootstrap 5**.
* **Form Validation**: Robust client and server-side validation powered by `Flask-WTF`.
* **Pagination**: Optimized home feed to handle large volumes of posts efficiently.

## 📂 Project Structure

```text
week8-flask-blog/
├── app/
│   ├── auth/          # Login, Register, Logout logic
│   ├── main/          # General site routes (Home, About)
│   ├── posts/         # Blog entry management
│   ├── comments/      # Interactive feedback system
│   ├── models.py      # Database Schemas
│   └── static/        # CSS, JS, and Images
├── templates/         # Jinja2 HTML templates
├── config.py          # Environment & App configurations
├── run.py             # Application entry point
└── requirements.txt   # Project dependencies
