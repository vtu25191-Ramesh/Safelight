# Safelight + Authentication (Supabase)

Layout (same as your project):
  backend/    app.py, auth.py (new), db.py (new), requirements.txt (new), .env.example (new)
  static/     app.js (edited), style.css, auth.js (new), auth.css (new)
  templates/  index.html (edited), auth.html (new)

## Supabase setup
1. supabase.com > your project > Connect > "Session pooler" > copy the URI.
2. Copy backend/.env.example to backend/.env, paste it as DATABASE_URL (insert your DB password).
3. pip install -r backend/requirements.txt
4. cd backend && python app.py  ->  http://127.0.0.1:5000

The `users` table is created automatically on first start (view it in Table Editor).
With DATABASE_URL empty, a local SQLite file is used for dev.

## Excel copy
Every sign-up and login is also written to `storage/users.xlsx` (override with EXCEL_PATH in .env):
  - sheet "Users"  : id, name, email, signed-up time
  - sheet "Logins" : id, name, email, login time (one row per login)
Close the file in Excel before logging in, or Windows will block the write.
