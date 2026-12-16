# MediCare HMS — Project Summary

**Hospital Management Dashboard for Patient and Healthcare Administration**

A full-stack, server-rendered hospital management system with AI/NLP features powered by the Anthropic Claude API. Built as an academic project (M.Tech AIDS).

---

## 1. Tech Stack

| Layer | Technology |
|---|---|
| Runtime | Node.js |
| Server | Express.js 4 |
| Database | MongoDB + Mongoose 8 |
| Templating | EJS + express-ejs-layouts |
| Styling | Bootstrap 5.3 (CDN) + custom CSS |
| Auth | express-session + connect-mongo + bcryptjs |
| AI/NLP | Anthropic Claude API (`/v1/messages`) |
| Utilities | connect-flash, method-override, dotenv |

---

## 2. Architecture

Split into `backend/` (all server logic) and `frontend/` (everything the browser sees). Express still renders the pages — EJS templates simply live in the frontend folder, and `server.js` points at them.

```
hms/
├── package.json              # scripts point into backend/
├── .env                       # config (not committed)
│
├── backend/                   # ── SERVER SIDE ──
│   ├── server.js              # entry point, middleware, route mounting
│   ├── config/db.js           # MongoDB connection
│   ├── models/                # 7 Mongoose schemas
│   ├── middleware/auth.js     # isAuthenticated / hasRole guards
│   ├── routes/                # 7 route modules
│   ├── services/              # 4 service modules (3 AI + 1 token)
│   └── scripts/               # seed.js, seed-medicines.js, create-user.js
│
└── frontend/                  # ── CLIENT SIDE ──
    ├── views/                 # 17 EJS templates
    └── public/                # css/style.css, js/main.js
```

**The boundary:** `backend/server.js` sets the view directory to `../frontend/views` and serves static files from `../frontend/public`. Nothing else crosses over — routes only ever name a template (`res.render('patients/index')`) and pass it data.

---

## 3. Data Models (7)

| Model | Purpose |
|---|---|
| `User` | Login accounts; roles: admin / doctor / receptionist. Password hashed via bcrypt pre-save hook. |
| `Doctor` | Doctor profile: specialization, department, availability, fee. Optionally linked to a `User` login. |
| `Patient` | Demographics, medical history, status (active/discharged). Caches `aiSummary`. |
| `Appointment` | Links patient ↔ doctor. Holds AI triage fields and OPD token fields. |
| `Medicine` | Master catalog: brand name + generic name, category, form, common dosage. |
| `Prescription` | Per-patient medicine history — powers the "best past list" autocomplete. |
| `Counter` | Atomic sequence generator for daily token numbers. |

---

## 4. Role-Based Permissions

| Action | Admin | Receptionist | Doctor |
|---|:---:|:---:|:---:|
| View dashboard / lists | ✅ | ✅ | ✅ (own appointments) |
| Add / edit patients | ✅ | ✅ | ❌ |
| Delete patients | ✅ | ❌ | ❌ |
| Add / edit / delete doctors | ✅ | ❌ | ❌ |
| Schedule / edit appointments | ✅ | ✅ | ❌ |
| Add prescriptions | ✅ | ❌ | ✅ |
| Generate AI patient summary | ✅ | ❌ | ✅ |
| Call next / skip / recall token | ✅ | ❌ | ✅ (own queue) |

---

## 5. Core Features

### Standard CRUD
- **Patients** — register, search (name/phone/email), profile page with appointment + prescription history, edit, discharge, delete.
- **Doctors** — add profiles with optional auto-created login account; profile shows *Operations & Specialization*, *Upcoming Patients*, and *Past/Completed* appointments.
- **Appointments** — schedule, filter by status, edit; doctors can update status and consultation notes on their own appointments.
- **Dashboard** — live stats (total patients, active doctors, today's appointments), upcoming appointments, recently registered patients.

### AI / NLP Features (Claude API)

**1. Smart Symptom Triage** — `backend/services/aiTriage.js`
Receptionist types a free-text reason for visit → Claude returns `{ department, urgency, reasoning }` as JSON. The department list is pulled live from `Doctor.distinct('department')`, so suggestions are grounded in departments that actually exist. Urgency renders as a colored badge (Low / Medium / High / Emergency) and is stored on the appointment. Routing suggestion only — the prompt forbids diagnosis or medication advice.

**2. NLP Medicine Autocomplete** — `backend/routes/medicines.js` + `backend/services/aiMedicineMatch.js`
Typing a medicine name returns three ranked layers:
1. **This patient's own past prescriptions** (highest priority — the "best past list")
2. **Hospital-wide catalog** (brand + generic name match)
3. **AI fallback** — only fires when the first two return nothing. Claude corrects typos and maps brand → generic (e.g. "paracetmol" → Paracetamol, "Tylenol" → Crocin).

Selecting from patient history auto-fills the previous dosage and frequency. Submitting a new name quietly adds it to the shared catalog, so it grows organically with use.

**3. AI Patient Summary** — `backend/services/aiPatientSummary.js`
One click condenses a patient's history, visits, and prescriptions into a 3-line clinical brief (Profile / History / Pattern), capped at 120 words, grounded strictly in the record. Cached on the `Patient` document.

### OPD Token Queue — `backend/services/tokenService.js`

**Token issuing.** Every scheduled appointment gets a token number, **per doctor, per day**, resetting to 1 each morning. Issued via an atomic `findOneAndUpdate` with `$inc` and `upsert` on a `Counter` document keyed `"<doctorId>_<YYYY-MM-DD>"`.

> **Why atomic matters:** the naive approach — counting today's appointments and adding one — has a race condition. Two receptionists registering at the same instant would both read the same count and issue duplicate tokens. MongoDB's `$inc` is atomic at the database level, guaranteeing every caller gets a distinct number. *(Worth citing if concurrency comes up in the dissertation.)*

**Queue states:** `Waiting` → `In Consultation` → `Done`, plus `Skipped` (recallable if the patient turns up late).

**Screens:**
- `/queue` — board of every doctor's current token, auto-refreshing every 15s via `/queue/api`. Doubles as a waiting-room display.
- `/queue/doctor/:id` — one doctor's queue: who's in now, waiting list ordered by token with AI urgency badges, and a **Call Next Patient** button. Only that doctor or an admin can control it.

---

## 6. Responsive Design

- **Mobile (<768px):** sidebar slides in over a dark backdrop, auto-closes after navigation; tightened padding; whole table rows are tappable (not just tiny icons); page title truncates rather than pushing the avatar off-screen; tables scroll horizontally.
- **Desktop (≥1400px):** content capped at max-width and centered so it doesn't stretch awkwardly on ultrawide monitors.
- Persistent **Home** button in the top bar on every screen.

---

## 7. Setup

```bash
npm install
cp .env.example .env          # then fill in MONGO_URI, SESSION_SECRET, ANTHROPIC_API_KEY
npm run seed                   # creates first admin login
npm run seed:medicines         # loads ~30 starter medicines
npm run dev                    # http://localhost:3000
```

Create additional staff logins:
```bash
npm run create-user -- "Reception Desk" reception@hospital.com Recept@123 receptionist
```

`ANTHROPIC_API_KEY` is only needed for the three AI features — everything else runs fine without it.

---

## 8. Known Limitations / Next Steps

- No UI screen for creating receptionist logins (CLI only) — a "Manage Staff" admin page is the obvious next addition.
- No pagination on patient/appointment lists yet.
- Queue board polls every 15s; WebSockets would make it truly real-time.
- Not yet run against a live MongoDB instance — verified statically (all requires resolve, all render targets exist, all EJS templates structurally balanced).

Possible future features discussed but not built: Patient History Chatbot (natural-language MongoDB queries), No-show Risk Prediction (ML classifier), Voice Intake Assistant (Web Speech API → NLP symptom extraction).

---

# Context Prompt (paste into a new chat)

> I'm working on **MediCare HMS**, a Hospital Management Dashboard built with Express.js, MongoDB/Mongoose, EJS, and Bootstrap 5. It's server-rendered (not a React SPA) and split into `backend/` (server.js, config, models, middleware, routes, services, scripts) and `frontend/` (views, public) — `server.js` points the view engine at `../frontend/views` and static files at `../frontend/public`.
>
> **Auth:** express-session + connect-mongo + bcryptjs, with three roles — admin, doctor, receptionist — enforced by `isAuthenticated` and `hasRole(...)` middleware.
>
> **Models (7):** User, Doctor, Patient, Appointment, Medicine, Prescription, Counter.
>
> **Features:**
> - CRUD for Patients, Doctors, Appointments, plus a stats dashboard
> - **Smart Symptom Triage** — Claude reads a free-text reason for visit and returns `{department, urgency, reasoning}`; urgency shows as a badge
> - **NLP Medicine Autocomplete** — ranks suggestions as (1) this patient's past prescriptions, (2) hospital catalog, (3) Claude fallback for typos/brand→generic
> - **AI Patient Summary** — condenses a patient's record into a 3-line clinical brief, cached on the Patient doc
> - **OPD Token Queue** — per-doctor, per-day token numbers issued via an atomic MongoDB `$inc` counter (deliberately not count-based, to avoid a race condition); live auto-refreshing queue board plus a per-doctor "Call Next Patient" screen with Waiting/In Consultation/Done/Skipped states
>
> **AI calls** go to the Anthropic `/v1/messages` endpoint from `backend/services/` modules, each prompted to return strict JSON and explicitly forbidden from giving diagnoses or medication advice.
>
> Mobile-responsive: sidebar with backdrop overlay, tappable table rows, Home button in the topbar; desktop capped at 1320px max-width.
>
> Please keep this architecture and these conventions in mind for anything I ask next.
