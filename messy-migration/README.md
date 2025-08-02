# Task 1. Refactored User Management API

This repo contains a refactored version of a legacy user management API originally built with Flask and SQLite.

## ✅ Features
- Secure CRUD operations for users
- Passwords hashed with `bcrypt`
- Input validation
- Modular Flask project structure
- Unit tests included (`unittest`)

## 🚀 How to Run

```bash
# Install dependencies
pip install -r requirements.txt

# Initialise Database
python init_db.py

# Run Flask app
python app.py

# Running Tests
pytest
```