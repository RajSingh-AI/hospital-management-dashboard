# Going Live — MediCare HMS

Two stages: **run it on your laptop first**, confirm everything works, then **deploy to a public URL**.

---

# STAGE 1 — Run Locally

## 1.1 Install Node.js
Download the **LTS** version from [nodejs.org](https://nodejs.org). Verify in a terminal:
```bash
node -v
npm -v
```
Both should print version numbers. If not, restart your machine so PATH updates apply.

## 1.2 Get a MongoDB database

**Use MongoDB Atlas (free, and you'll need it for deployment anyway):**

1. Sign up at [mongodb.com/cloud/atlas](https://www.mongodb.com/cloud/atlas)
2. Create a free **M0** cluster (pick a region near you)
3. **Database Access** → Add New Database User → set a username and password → *Read and write to any database*
4. **Network Access** → Add IP Address → **Allow Access from Anywhere** (`0.0.0.0/0`)
   - Needed so your deployment host can connect later
5. **Database** → Connect → Drivers → copy the connection string. It looks like:
   ```
   mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/?retryWrites=true&w=majority
   ```
6. Replace `<password>` with your actual password, and add the database name before the `?`:
   ```
   mongodb+srv://sanjo:MyPass123@cluster0.xxxxx.mongodb.net/hospital_management?retryWrites=true&w=majority
   ```

> If your password contains special characters (`@`, `#`, `/`, `:`), URL-encode them or the connection string will break. Simplest fix: use a password with only letters and numbers.

## 1.3 Set up the project
```bash
cd hms
npm install
cp .env.example .env          # Windows: copy .env.example .env
```

Open `.env` and fill it in:
```
PORT=3000
MONGO_URI=mongodb+srv://sanjo:MyPass123@cluster0.xxxxx.mongodb.net/hospital_management?retryWrites=true&w=majority
SESSION_SECRET=paste_a_long_random_string_here
ADMIN_NAME=Super Admin
ADMIN_EMAIL=admin@hospital.com
ADMIN_PASSWORD=Admin@123
ANTHROPIC_API_KEY=sk-ant-...
```

Generate a strong session secret:
```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

`ANTHROPIC_API_KEY` comes from [console.anthropic.com](https://console.anthropic.com). It's only needed for the three AI features — the rest of the app runs fine without it.

## 1.4 Seed and run
```bash
npm run seed              # creates your first admin login
npm run seed:medicines    # loads ~30 starter medicines
npm run dev
```

Open **http://localhost:3000** and log in with the `ADMIN_EMAIL` / `ADMIN_PASSWORD` from your `.env`.

## 1.5 Test the main flows
- Add a doctor (check "Create a login account")
- Register a patient
- Schedule an appointment → confirm a **token number** appears
- Open **Live Queue** → click the doctor → **Call Next Patient**
- Open a patient → try the medicine autocomplete and **Generate** AI summary

If all of that works, you're ready to deploy.

---

# STAGE 2 — Deploy to a Public URL

**Render** is the easiest free option for a Node app. (Railway, Fly.io, and Cyclic work similarly.)

## 2.1 Push to GitHub

A `.gitignore` is already included that excludes `.env` — **verify it's working before you push**, or your database password and API key end up public.

```bash
cd hms
git init
git add .
git status          # ← CONFIRM .env is NOT in this list
git commit -m "Hospital Management Dashboard"
```

If `.env` shows up in `git status`, stop and fix `.gitignore` before continuing.

Then create an empty repo on GitHub and:
```bash
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git branch -M main
git push -u origin main
```

## 2.2 Create the Render service

1. Sign up at [render.com](https://render.com) with your GitHub account
2. **New +** → **Web Service** → connect your repository
3. Configure:

| Setting | Value |
|---|---|
| Environment | `Node` |
| Build Command | `npm install` |
| Start Command | `npm start` |
| Instance Type | `Free` |

## 2.3 Add environment variables

In Render → your service → **Environment** → add each one. **Do not upload your `.env` file** — paste the values here instead:

| Key | Value |
|---|---|
| `MONGO_URI` | your Atlas connection string |
| `SESSION_SECRET` | your long random string |
| `ANTHROPIC_API_KEY` | your Anthropic key |
| `NODE_ENV` | `production` |
| `ADMIN_NAME` | Super Admin |
| `ADMIN_EMAIL` | admin@hospital.com |
| `ADMIN_PASSWORD` | a strong password (not the default) |

> Don't set `PORT` — Render assigns it automatically and the app reads `process.env.PORT`.
>
> `NODE_ENV=production` matters: it switches on `trust proxy` and secure cookies. Without it, logins will fail over HTTPS.

## 2.4 Deploy and seed

Click **Create Web Service**. Watch the logs until you see:
```
MongoDB connected: ...
Hospital Management Dashboard running on port 10000
```

Then seed the production database — Render → **Shell** tab:
```bash
npm run seed
npm run seed:medicines
```

Your site is live at `https://your-app-name.onrender.com`.

---

## Troubleshooting

**`MongoNetworkError` / connection timeout**
Atlas Network Access isn't set to `0.0.0.0/0`, or the password in your connection string is wrong or contains unencoded special characters.

**Login redirects back to the login page**
`NODE_ENV=production` is missing, so secure cookies are being set but the proxy header isn't trusted. Add it and redeploy.

**`Cannot find module '../models/User'`**
You're running a script from the wrong directory. Always run npm scripts from the project root (`hms/`), not from inside `backend/`.

**AI buttons show "unavailable right now"**
`ANTHROPIC_API_KEY` is missing or invalid. Check the Render logs for the exact API error.

**Free tier sleeps after inactivity**
Render's free tier spins down after ~15 minutes idle; the next request takes ~30 seconds to wake. Normal — upgrade to a paid instance if you need it always-on (worth it for a live demo or viva).

---

## Before showing this to anyone real

This is an academic project, not a production medical system. If it ever handled real patient data you'd need, at minimum: HTTPS enforcement, rate limiting, audit logging, encrypted backups, and compliance review (HIPAA / India's DPDP Act). Use only fictional data in demos.
