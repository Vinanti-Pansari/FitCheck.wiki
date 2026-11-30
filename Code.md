_Click a section to expand it._

<details name="code">
<summary><b>Repository</b></summary>

<dl><dd>
<br>

<details name="code-repo">
<summary><b>Frontend</b></summary>

[`frontend/`](https://github.com/Vinanti-Pansari/FitCheck/tree/main/frontend): the React single-page app.

</details>
<details name="code-repo">
<summary><b>Backend</b></summary>

[`backend/`](https://github.com/Vinanti-Pansari/FitCheck/tree/main/backend): the Express / Node API.

</details>

</dd></dl>

</details>
<details name="code">
<summary><b>Structure</b></summary>

<dl><dd>
<br>

<details name="code-structure">
<summary><b>Frontend</b></summary>

```
frontend/                    React SPA
├── public/              index.html, favicon
├── src/
│   ├── assets/          images, illustrations, SVG icons
│   ├── components/      reusable UI (Navbar, Sidebar, FitCard, JourneyGraph, Modal, Toast, ...)
│   ├── context/         AuthContext (sign-in state, session timeout)
│   ├── data/            shared lists (styles, date ranges)
│   ├── hooks/           reusable logic (useFits, useStyleJourney, usePhotoUpload, ...)
│   ├── pages/           one folder per screen (Home, UploadOutfit, MyFits, Favorites, ...)
│   ├── redux/           store and slices
│   ├── services/        API, Firebase, Google Photos, Analytics and logging
│   ├── styles/          global CSS
│   ├── App.jsx          routes
│   └── index.js         entry point
├── Dockerfile           build and serve with nginx on Cloud Run
├── nginx.conf
├── firestore.rules
├── storage.rules
└── package.json
```

</details>
<details name="code-structure">
<summary><b>Backend</b></summary>

```
backend/                     Express / Node API
├── app.js                 entry point — Express app, CORS, GA4 + API-error middleware, routes
├── package.json           dependencies and npm start / npm test scripts
├── .env.example           required and optional environment variable names
├── config/
│   └── firebaseAdmin.js   shared Firebase Admin instance (auth + profile routes)
├── controllers/           HTTP handlers — one file per feature (analyze, auth, profile, …)
├── middleware/
│   ├── auth.js            requireAuthentication — Bearer Firebase ID token
│   └── verifyFirebaseToken.js
├── models/                  reserved (empty — data shapes live in services + Zod)
├── routes/                  Express routers wired in app.js
│   ├── fitcheckRoutes.js    /api/analyze, fits, favourites, style journey
│   ├── authRoutes.js        sign-up, sign-in, session
│   ├── profileRoutes.js     GET/PATCH profile
│   └── firebaseTestRoutes.js
├── services/                business logic and external integrations
│   ├── config.js            wires Firebase, Gemini, Firestore, Storage, GA4, logging
│   ├── outfits.js           Firestore + Storage outfit store
│   ├── analyzeService.js    download media → Gemini/ADK → save analysis
│   ├── gemini.js            Gemini API + ADK agents (analysis, style tips)
│   ├── logging.js           Cloud Logging, request IDs, lifecycle logs
│   ├── ga4.js               GA4 Measurement Protocol (server-side events)
│   ├── authService.js       Firebase Auth REST helpers
│   └── profileService.js    users collection reads/writes
├── scripts/
│   └── verify-ga4.js        one-shot GA4 Measurement Protocol test
└── test/                    node --test API and service tests
```

</details>

</dd></dl>

</details>
<details name="code">
<summary><b>Run locally</b></summary>

<dl><dd>
<br>

<details name="code-run">
<summary><b>Frontend</b></summary>

```bash
cd frontend
cp .env.example .env      # add the Firebase, API and Google Analytics values
npm install
npm start                 # opens http://localhost:3000
```

</details>
<details name="code-run">
<summary><b>Backend</b></summary>

```bash
cd backend
cp .env.example .env          # fill in project, bucket, and Gemini values
npm install
gcloud auth application-default login   # Firebase Admin uses ADC locally
npm start                     # http://localhost:5001
npm test                      # optional — node --test
```

**Port:** `5001` by default (`PORT` in `.env`; Cloud Run sets `PORT=8080` automatically).

**Required environment variables** (app throws on startup if missing):

| Variable | Purpose |
|---|---|
| `GOOGLE_CLOUD_PROJECT` | Firebase / GCP project ID (see deploy section for production value) |
| `FIREBASE_STORAGE_BUCKET` | Private bucket for backend photo copies |
| `GEMINI_API_KEY` | Gemini Developer API key (not Vertex AI) |
| `GEMINI_MODEL` | Model id (e.g. `gemini-flash-latest`) |

**Also commonly set:**

| Variable | Purpose |
|---|---|
| `PORT` | Local port (default `5001`) |
| `CORS_ALLOWED_ORIGINS` | Frontend origin allowed by CORS (e.g. `http://localhost:3000`) |
| `FIREBASE_WEB_API_KEY` | Required for email/password auth routes |
| `GA4_MEASUREMENT_ID` | Optional server-side GA4 (`G-…`; alias `GA_MEASUREMENT_ID`) |
| `GA4_API_SECRET` | Optional Measurement Protocol secret (alias `GA_API_SECRET`) |

Never commit `.env` or API keys. See `backend/.env.example` for the full list.

</details>

</dd></dl>

</details>
<details name="code">
<summary><b>Deploy to Cloud Run</b></summary>

<dl><dd>
<br>

<details name="code-deploy">
<summary><b>Frontend</b></summary>

The frontend is built into a Docker image (`frontend/Dockerfile`: React build, served by nginx) and deployed to **Google Cloud Run** in `us-west1`.

```bash
cd frontend
gcloud run deploy fitcheck-frontend --source . --region us-west1 --project YOUR_PROJECT_ID
```

- `--source .` builds the image from `frontend/Dockerfile` with Cloud Build.
- Replace `YOUR_PROJECT_ID` with the Google Cloud project ID.
- When it finishes, the command prints the service URL: [https://fitcheck-frontend-35306326656.us-west1.run.app](https://fitcheck-frontend-35306326656.us-west1.run.app).

</details>
<details name="code-deploy">
<summary><b>Backend</b></summary>

The backend deploys with **Cloud Run buildpacks** from the `backend/` folder (`npm start` → `node app.js`). Env vars and secrets (`GEMINI_API_KEY`, `FIREBASE_WEB_API_KEY`, optional `GA4_*`) must already be configured on the service in the Cloud Run console or via `gcloud run services update` — do not pass secrets on the command line.

**Production GCP project:** `fitcheck-685be` (use this wherever the commands below say `YOUR_PROJECT_ID`).

```bash
cd backend
gcloud config set project YOUR_PROJECT_ID
gcloud run deploy fitcheck-api \
  --source . \
  --region us-central1 \
  --service-account fitcheck-api@YOUR_PROJECT_ID.iam.gserviceaccount.com \
  --allow-unauthenticated
```
- `--source .` builds with Google Cloud buildpacks; `.gcloudignore` excludes `.env` and `node_modules`.
- Set `CORS_ALLOWED_ORIGINS` to the live frontend URL after deploy, for example:

```bash
gcloud run services update fitcheck-api --project YOUR_PROJECT_ID \
  --region us-central1 \
  --update-env-vars 'CORS_ALLOWED_ORIGINS=https://fitcheck-frontend-35306326556.us-west1.run.app'
```

**Region:** `us-central1`

**Service URL:** [https://fitcheck-api-35306326556.us-central1.run.app](https://fitcheck-api-35306326556.us-central1.run.app)

The service is publicly invokable, but outfit and profile routes still require a valid Firebase ID token.

</details>

</dd></dl>

</details>
