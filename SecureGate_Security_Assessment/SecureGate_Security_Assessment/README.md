# SecureGate — Local Web Security Assessment

A small Flask + SQLite application for a controlled, local security-testing practical.

## Important scope and safety
- This application is intended for local learning and assessment only.
- It binds to `127.0.0.1` and should not be exposed to the internet.
- Do not enter real passwords or personal information.
- The app uses parameterized SQL, password hashing, authenticated routes, per-user note filtering, basic input limits, and baseline security headers.
- The development secret key and HTTP-only local cookie configuration are not production deployment settings.

## Requirements
- Python 3.10+
- pip

## Setup (Windows PowerShell)
```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py
```
Open http://127.0.0.1:5000

If PowerShell blocks activation, run:
```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe app.py
```

## Manual test checklist
1. Register a test account with a unique username and a password of at least 8 characters.
2. Try a shorter password and record the validation message.
3. Sign in with the correct credentials, then with an incorrect password.
4. Open `/dashboard` in a private browser window while signed out; it should redirect to login.
5. Add a short note and confirm it appears only in the signed-in account.
6. Inspect response headers in browser developer tools (Network → document request).
7. Sign out and confirm the dashboard is no longer accessible without signing in.

## Report discipline
Only record a vulnerability if testing demonstrates it. A passed check is not a vulnerability. Record date, test case, observed result, evidence filename, impact, risk rating, and recommended remediation. Do not claim a live deployment; this project is local-only.
