# Russia Exposure Reporter — Fix Kit

This kit includes the full optimized app and pins Python to 3.11 for smoother Streamlit Cloud deploys.

## Files
- `app.py` — full optimized Streamlit app (Fast startup mode ON by default)
- `requirements.txt` — lean dependencies for quick build
- `runtime.txt` — pins **Python 3.11**
- `README.md` — these instructions

## Deploy (copy/paste)
1. Create a new GitHub repo (e.g., `russia-exposure-app`).
2. Upload all four files to the repo root:
   - `app.py`
   - `requirements.txt`
   - `runtime.txt`
   - `README.md`
3. On Streamlit Cloud → **New app** → select your repo.
   - **Main file path:** `app.py`
   - Branch: `main`
4. Click **Deploy**.
5. Keep **Fast startup mode** checked in the sidebar.
6. Type a company → click **Generate report**.

If you hit issues:
- App page → **… → Clear cache** → **Rerun**
- Try a private/incognito window
- **… → View logs** and share the first red error lines

_Last updated: 2025-08-15T13:27:59.777392Z_
