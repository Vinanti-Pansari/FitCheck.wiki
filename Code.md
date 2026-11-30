**Repository:** [https://github.com/Vinanti-Pansari/FitCheck](https://github.com/Vinanti-Pansari/FitCheck)

It holds all the code, HTML, images, media and supporting files for both the frontend and the backend.

_Click a section to expand it._

<details name="code">
<summary><b>Structure</b></summary>

```
FitCheck/
├── frontend/                React SPA
│   ├── public/              index.html, favicon
│   ├── src/
│   │   ├── assets/          images, illustrations, SVG icons
│   │   ├── components/      reusable UI (Navbar, Sidebar, FitCard, JourneyGraph, Modal, Toast, ...)
│   │   ├── context/         AuthContext (sign-in state, session timeout)
│   │   ├── data/            shared lists (styles, date ranges)
│   │   ├── hooks/           reusable logic (useFits, useStyleJourney, usePhotoUpload, ...)
│   │   ├── pages/           one folder per screen (Home, UploadOutfit, MyFits, Favorites, ...)
│   │   ├── redux/           store and slices
│   │   ├── services/        API, Firebase, Google Photos, Analytics and logging
│   │   ├── styles/          global CSS
│   │   ├── App.jsx          routes
│   │   └── index.js         entry point
│   ├── Dockerfile           build and serve with nginx on Cloud Run
│   ├── nginx.conf
│   ├── firestore.rules
│   ├── storage.rules
│   └── package.json
│
├── backend/                 Express / Node
│   ├── routes/
│   ├── controllers/
│   ├── middleware/
│   ├── services/
│   ├── models/
│   ├── app.js
│   └── package.json
│
├── README.md
└── documentation/           Presentation.pdf, Analytics&Logging report
```


</details>
<details name="code">
<summary><b>Frontend (React)</b></summary>

<dl><dd>
<br>

<details name="code-fe">
<summary><b>Run locally</b></summary>

```bash
cd frontend
cp .env.example .env      # add the Firebase, API and Google Analytics values
npm install
npm start                 # opens http://localhost:3000
```

</details>
<details name="code-fe">
<summary><b>Deploy to Cloud Run</b></summary>

The frontend is built into a Docker image (`frontend/Dockerfile`: React build, served by nginx) and deployed to **Google Cloud Run** in `us-west1`.

```bash
cd frontend
gcloud run deploy fitcheck-frontend --source . --region us-west1 --project YOUR_PROJECT_ID
```

- `--source .` builds the image from `frontend/Dockerfile` with Cloud Build.
- Replace `YOUR_PROJECT_ID` with the Google Cloud project ID.
- When it finishes, the command prints the service URL: [https://fitcheck-frontend-35306326656.us-west1.run.app](https://fitcheck-frontend-35306326656.us-west1.run.app).

</details>

</dd></dl>

</details>
<details name="code">
<summary><b>Backend (Express / Node)</b></summary>

<dl><dd>
<br>

<details name="code-be">
<summary><b>Run locally</b></summary>

> **TODO (backend team):** commands to run the backend locally, the port, and the required environment values.

</details>
<details name="code-be">
<summary><b>Deploy to Cloud Run</b></summary>

> **TODO (backend team):** the Cloud Run deploy command for the backend (with `YOUR_PROJECT_ID` in place of the project), the region, and the service URL.

</details>

</dd></dl>

</details>
