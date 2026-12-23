# SecureGate – Web Application Security Assessment

A locally developed web application designed to demonstrate basic web application security concepts and security testing practices.

## Project Overview

SecureGate is built using Python Flask and SQLite. It provides a simple environment for exploring authentication, input validation, session management, access control and database security.

## Technologies Used

- Python
- Flask
- SQLite
- HTML
- CSS
- Werkzeug

## Features

- User registration and login
- Password hashing and verification
- Input validation
- Session-based authentication
- Protected dashboard
- User-specific private notes
- Parameterized SQL queries
- Basic HTTP security response headers

## Security Assessment

The project includes manual testing and source-code review covering:

1. Authentication and registration.
2. Input validation.
3. Dashboard access control.
4. Session and logout behavior.
5. HTTP security headers.
6. Password storage implementation.
7. SQL query construction.

Potential improvements identified include CSRF protection, login rate limiting, secure secret-key management and production cookie configuration.

## Installation and Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/sugunaharini3/SecureGate-Web-Security-Assessment.git
   ```

2. Navigate to the application folder:

   ```bash
   cd SecureGate_Security_Assessment/SecureGate_Security_Assessment
   ```

3. Create a virtual environment:

   ```bash
   python -m venv .venv
   ```

4. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

5. Start the application:

   ```bash
   python app.py
   ```

6. Open the application in your browser:

   `http://127.0.0.1:5000`

## Project Scope

This project was developed and tested in a controlled local environment for educational purposes. It is not intended for production deployment.

## Author

**K.S. Harini**

GitHub: [@sugunaharini3](https://github.com/sugunaharini3)
