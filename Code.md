All the code, HTML, images, media and supporting files for the frontend and the backend are in one repository: [https://github.com/Vinanti-Pansari/FitCheck](https://github.com/Vinanti-Pansari/FitCheck)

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

> **TODO (backend team):** the folder tree of `backend/` with a short note on each folder.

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

> **TODO (backend team):** commands to run the backend locally, the port, and the required environment values.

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

> **TODO (backend team):** the Cloud Run deploy command for the backend (with `YOUR_PROJECT_ID` in place of the project), the region, and the service URL.

</details>

</dd></dl>

</details>
