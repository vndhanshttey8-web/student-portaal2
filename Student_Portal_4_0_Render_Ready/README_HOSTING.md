# Student Portal — Render hosting package

## Important: upload the CONTENTS of this ZIP to the top level of your GitHub repository
Do not upload the enclosing folder as an extra nested directory. The repository root must show:
- app.py
- requirements.txt
- runtime.txt
- render.yaml
- templates/
- static/

## Render settings
Create a **Web Service** connected to this repository.
- Root Directory: leave EMPTY
- Build Command: `pip install -r requirements.txt`
- Start Command: `gunicorn --bind 0.0.0.0:$PORT app:app`
- Runtime: Python (runtime.txt pins Python 3.12.10)

## Persistent database (recommended before real use)
This app defaults to SQLite for local testing. For hosted persistent data, create a Render PostgreSQL database, then add its **Internal Database URL** to the web service environment variable named `DATABASE_URL`.
The app accepts Render PostgreSQL URLs and uses psycopg 3.
Also set a strong `SECRET_KEY` environment variable (Render blueprint can generate one).

## First admin login
Email: `admin@studentportal.local`
Password: `Admin@12345`

Change the default admin password after first login. Do not use real student data until you have secured the deployment and configured persistent PostgreSQL.
