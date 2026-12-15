# 916 — setup (about 20 minutes)

Same setup as the HFF CRM: GitHub Pages for the site, a Google Sheet + Apps Script for the database, Google sign-in for accounts.

## 1. Database (Google Sheet + Apps Script)
1. Create a new Google Sheet called **916 Database**. Use a fresh sheet: the old tab layout is replaced.
2. Extensions → Apps Script → delete everything in `Code.gs` → paste the new `Code.gs` → Save.
3. In the function dropdown pick **setupSheets** → Run → approve the permissions. Six tabs appear: Users, Workouts, Sets, Exercises, Routines, BodyWeight.

## 2. Google sign-in (Client ID)
1. console.cloud.google.com → create a project called **916** (or reuse one).
2. APIs & Services → OAuth consent screen → External → app name "916", your email → Save. Click **Publish app** so anyone can sign in (while it is in Testing, only listed test users can).
3. Credentials → Create credentials → OAuth client ID → **Web application**.
   - Authorised JavaScript origins: `https://filsdunile.github.io` (and `http://localhost:8000` if you test locally).
4. Copy the Client ID. Paste it into `CONFIG.CLIENT_ID` at the top of `Code.gs` → Save.

## 3. Deploy the backend
Deploy → New deployment → type **Web app** → Execute as: **Me** → Who has access: **Anyone** → Deploy → copy the `/exec` URL.
Open the URL in a browser: you should see `{"ok":true,"app":"916",...}`.

After any later change to `Code.gs`: Deploy → Manage deployments → pencil → Version: **New version** → Deploy. Saving alone does not update the live URL.

## 4. Frontend (GitHub Pages)
1. New repo, e.g. `filsdunile/916`. Upload `index.html` and `config.js`.
2. Edit `config.js`: paste `API_URL` (the /exec URL) and `CLIENT_ID`.
3. Settings → Pages → Deploy from branch → `main` / root. The app goes live at `https://filsdunile.github.io/916/`.

## How accounts work
- Anyone with a Google account taps **Continue with Google**. Their first sign-in creates their 916 account, then they choose a display name and kg or lb.
- The server checks the Google token on every request and only ever reads or writes that person's own rows.
- Each person can delete their account and all their data from the Account panel.

## Demo mode
If `config.js` is left empty, the app runs in demo mode with sample history and no sign-in. Data stays in that browser only.
