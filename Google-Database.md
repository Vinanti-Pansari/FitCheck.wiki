FitCheck uses **Google Cloud Firestore** (Native mode), in Firebase project `fitcheck-685be`. Photos and voice notes are stored in **Firebase Storage**, and Firestore keeps only their links. The **frontend** (React) reads and writes some data directly, and the **backend** (Express API) handles the rest.

_Click a section to expand it. Click any screenshot to open it full size._

<details name="database">
<summary><b>Part 1: Setup and structure</b></summary>

<dl><dd>

<details name="setup">
<summary><b>Shared setup</b></summary>

1. Created Firebase project `fitcheck-685be` and enabled **Firestore** (Native mode) and **Storage**.
2. Enabled **Firebase Authentication** (email/password and Google).
3. Added security rules (`storage.rules`) so that each user can only read and write their own files from the browser.

</details>
<details name="setup">
<summary><b>Frontend</b></summary>

#### How the frontend connects

The React app uses the **Firebase web SDK**, started in `services/firebase.js` with the keys in `.env` (`REACT_APP_FIREBASE_*`), to upload files to Firebase Storage. Every upload is made as the signed-in user, so the security rules below apply to it. All other data is read and written by the backend.

#### Firebase Storage folders

Uploaded straight from the browser.

| Path | Holds |
|---|---|
| `outfits/{userId}/{draftId}/photo.{ext}` | outfit photo (image, under 10 MB) |
| `outfits/{userId}/{draftId}/voice.{ext}` | voice note (audio, under 10 MB) |
| `profile/{userId}.jpg` | profile photo |

#### Security rules

These rules apply to the frontend, which uploads to Storage directly from the browser. The backend uses the Firebase Admin SDK, which is not limited by these rules.

`storage.rules`: only the signed-in owner can read, upload or delete files in `outfits/{userId}/`, and uploads must be images or audio under 10 MB.

</details>
<details name="setup">
<summary><b>Backend</b></summary>

<dl><dd>
<br>

<details name="setup-be">
<summary><b>How the backend connects</b></summary>

The Express API uses the **Firebase Admin SDK**, started in `backend/services/config.js` (main outfit APIs) and `backend/config/firebaseAdmin.js` (auth and profile routes). On **Cloud Run**, credentials come from the attached service account via `applicationDefault()` — not from a downloaded key file.

Every protected route runs `requireAuthentication` (`backend/middleware/auth.js`), which reads `Authorization: Bearer <Firebase ID token>`, calls `auth.verifyIdToken(token, true)`, and sets `req.user`. The Admin SDK bypasses Firestore and Storage security rules, but the API still enforces ownership on every read and write.

| Setting | Value |
|---|---|
| **GCP / Firebase project** | `fitcheck-685be` |
| **Cloud Run service** | `fitcheck-api` |
| **Region** | `us-central1` |
| **Service account** | `fitcheck-api@fitcheck-685be.iam.gserviceaccount.com` |
| **Storage bucket** | `fitcheck-685be.firebasestorage.app` |
| **Live URL** | `https://fitcheck-api-35306326556.us-central1.run.app` |

**Deployed on Cloud Run**

[![FitCheck backend on Cloud Run — image, resources, and environment variables](images/cloud-run-backend-deployed.png)](images/cloud-run-backend-deployed.png)

[![fitcheck-api service URL and observability metrics in us-central1](images/cloud-run-fitcheck-api-observability.png)](images/cloud-run-fitcheck-api-observability.png)

[![gcloud deploy verification and /api/health check](images/cloud-run-deploy-health-check.png)](images/cloud-run-deploy-health-check.png)

**ADK validates Gemini output before it is saved**

[![ADK InMemoryRunner calling FeedbackTransformAgent on Gemini output](images/adk-feedback-transform-runner.png)](images/adk-feedback-transform-runner.png)

[![FeedbackTransformAgent class and ADK validation tests](images/adk-feedback-transform-agent.png)](images/adk-feedback-transform-agent.png)

</details>
<details name="setup-be">
<summary><b>Backend collections</b></summary>

The backend writes these Firestore collections (defined in `backend/services/outfits.js` as `COLLECTIONS`):

| Collection | Purpose |
|---|---|
| `users` | Profile and account (`uid`, `email`, `name`, `photoURL`, `styleGoal`, `aesthetics`) |
| `fitcheck_outfit_details` | Outfit metadata and **favorites** (`favourite` boolean) |
| `fitcheck_outfit_media` | Photo/audio Storage paths and URLs |
| `fitcheck_outfit_analysis` | Gemini feedback (summary, scores, strengths, etc.) |
| `fitcheck_outfit_analysis_scores` | Sub-scores (color harmony, style matching, etc.) |

**`users` (profile)**

| Field | Type | Example |
|---|---|---|
| `uid` | string | `firebase-user-uid` |
| `email` | string | `user@example.com` |
| `name` | string | `Alex` |
| `photoURL` | string | `https://firebasestorage.googleapis.com/...` |
| `styleGoal` | string | `Look more polished at work` |
| `aesthetics` | array | `["Casual", "Minimalist"]` |
| `createdAt` | timestamp | server timestamp |
| `lastLoginAt` | timestamp | server timestamp |

**`fitcheck_outfit_details` (includes favorites — no separate collection)**

| Field | Type | Example |
|---|---|---|
| `outfitId` | string | UUID |
| `userId` | string | Firebase UID |
| `outfitName` | string | `Weekend look` |
| `occasion` | string | `Brunch` |
| `category` | string | `Casual` |
| `favourite` | boolean | `true` |
| `status` | string | `pending`, `uploaded`, or `failed` |
| `createdAt` | timestamp | — |

**`fitcheck_outfit_analysis` (feedback)**

| Field | Type | Example |
|---|---|---|
| `analysis_id` | string | UUID |
| `outfit_id` | string | UUID |
| `user_id` | string | Firebase UID |
| `style_category` | string | `Casual` |
| `outfit_title` | string | `Navy Blazer & Denim` |
| `overall_score` | number | `82` |
| `summary` | string | Short feedback paragraph |
| `color_description` | string | Text about colors |
| `primary_colors` | array | `["navy", "light blue"]` |
| `strengths` | array | `["Good color balance"]` |
| `next_direction` | string | Improvement tip |
| `created_at` | timestamp | — |

**`fitcheck_outfit_analysis_scores`**

| Field | Type | Example |
|---|---|---|
| `score_id` | string | UUID |
| `analysis_id` | string | UUID |
| `color_harmony_score` | number | `85` |
| `style_matching_score` | number | `80` |
| `balance_layering_score` | number | `78` |
| `accessories_score` | number | `72` |
| `created_at` | timestamp | — |

**Style tips and best occasion** — generated on demand by `GET /api/outfits/:outfitId/style-tips` (Gemini + ADK). They are **not** saved to Firestore; the API returns `tips` (5 strings), `best_occasion`, and `occasion_reason` each time.

**Stored analysis returned by the API** (same shape as the Firestore documents above)

[![Gemini raw JSON before ADK validation](images/gemini-json-before-adk.png)](images/gemini-json-before-adk.png)

[![POST /api/analyze response and GET /api/getOutfitAnalysis full analysis](images/api-analyze-and-get-outfit-analysis.png)](images/api-analyze-and-get-outfit-analysis.png)

[![GET /api/outfits/:id/style-tips — best occasion and tips (not persisted)](images/api-style-tips-response.png)](images/api-style-tips-response.png)

**Backend sends photo and audio to Gemini**

[![Gemini generateContent — SDK call with inline base64 photo](images/gemini-api-calls.png)](images/gemini-api-calls.png)

[![Gemini request payload with photo and voice note](images/gemini-payload-photo-voice.png)](images/gemini-payload-photo-voice.png)

</details>
<details name="setup-be">
<summary><b>Firestore data shape</b></summary>

One outfit's fields as returned by `GET /api/getOutfitAnalysis` (details, media, analysis and scores merged).

[![Full stored analysis — outfit, media, analysis, and scores fields](images/api-analyze-and-get-outfit-analysis.png)](images/api-analyze-and-get-outfit-analysis.png)

</details>
<details name="setup-be">
<summary><b>Backend Storage</b></summary>

When `POST /api/analyze` runs, the backend downloads the frontend's draft URLs, saves its **own copy** in the private bucket, and stores the paths on `fitcheck_outfit_media`:

| Path | Holds |
|---|---|
| `outfits/{outfitId}/photos/front.jpg` (or `.png` / `.webp`) | outfit photo copy used for Gemini and signed URLs |
| `outfits/{outfitId}/audio/voice-note.mp3` (or `.webm`, `.wav`, `.m4a`) | voice note copy (empty path if none) |

`PhotoStoragePath` and `AudioStoragePath` on the media document point to these objects. `PhotoUrl` may be a signed URL or the relative API path `/api/outfits/{outfitId}/photo`.

</details>

</dd></dl>

</details>

</dd></dl>

</details>
<details name="database">
<summary><b>Part 2: How data is added, updated and removed</b></summary>

<dl><dd>

<details name="changes">
<summary><b>Frontend: uploaded directly to Firebase Storage</b></summary>

| Action in the app | What changes | Query |
|---|---|---|
| Upload an outfit: photo step | **Add** the photo file to Storage | `uploadBytes(ref(storage, "outfits/{uid}/{draftId}/photo.jpg"))` |
| Upload an outfit: voice step | **Add** the voice file to Storage | `uploadBytes(ref(storage, "outfits/{uid}/{draftId}/voice.webm"))` |
| Change the profile photo | **Add / replace** the profile photo file | `uploadBytes(ref(storage, "profile/{uid}.jpg"))` |
| Remove a photo before saving | No database change: the draft is discarded | none |

</details>
<details name="changes">
<summary><b>Backend: through the API</b></summary>

The app calls these APIs; the backend runs the Firestore query in `backend/services/outfits.js` and `backend/services/profileService.js`.

| Action in the app | What changes | API call | Firestore query |
|---|---|---|---|
| Upload an outfit: analysis | **Add** details, media, analysis, scores | `POST /api/analyze` | `batch.create` on `fitcheck_outfit_details`, `fitcheck_outfit_media`; transaction `create` on `fitcheck_outfit_analysis`, `fitcheck_outfit_analysis_scores`; `update` details `status: "uploaded"` |
| Open My Fits | **Read** outfits, page 20 | `GET /api/getMyFitList?page=N` | `db.collection("fitcheck_outfit_details").where("userId", "==", uid).offset(...).limit(20)` + `where("outfitId", "in", ids)` on media and analysis |
| Open Favorites, pick a style | **Read** favorites in category | `GET /api/getFavouriteList?page=N&category=Casual` | `where("userId", "==", uid).where("favourite", "==", true).where("category", "==", category)` |
| Tap the heart on a fit | **Update** favorite | `PUT /api/saveFavourites` `{ outfitId, favourite: true }` | `db.collection("fitcheck_outfit_details").doc(outfitId).update({ favourite: true })` |
| Untap the heart | **Update** unfavorite | `PUT /api/saveFavourites` `{ favourite: false }` | `transaction.update(detailsRef, { favourite: false })` |
| Save the profile | **Update** profile fields | `PATCH /api/profile` | `db.collection("users").doc(uid).update({ name, styleGoal, aesthetics, updatedAt })` |
| Change the profile photo | **Update** `photoURL` | `PATCH /api/profile` `{ photoURL }` | `users` doc `.update({ photoURL })` |
| Home dashboard | **Read** averages and weekly scores | `GET /api/getAverageAnalysis`, `GET /api/getStyleJourney` | `where("userId", "==", uid)` on details + analysis + scores; style journey groups by `createdAt` week |

**Backend code that calls Gemini and persists analysis**

[![Backend Gemini generateContent call](images/gemini-api-calls.png)](images/gemini-api-calls.png)

[![ADK FeedbackTransformAgent before Firestore write](images/adk-feedback-transform-agent.png)](images/adk-feedback-transform-agent.png)

**How data is removed:** The backend does **not** delete outfit documents. Untapping the heart sets `favourite: false` on `fitcheck_outfit_details` only. Failed analyses may set `status: "failed"` on the details document.

</details>
<details name="changes">
<summary><b>Before and after</b></summary>

Screenshots showing what changes when a user uploads an outfit or toggles a favorite. Field names match `fitcheck_outfit_details` and the analysis collections above.

| Action in the app | Database | Before | After |
|---|---|---|---|
| **Add** a new outfit | Firestore: `fitcheck_outfit_details`, `fitcheck_outfit_analysis`, `fitcheck_outfit_analysis_scores`; Storage: `outfits/{outfitId}/` | No document yet | New documents + `status: "uploaded"` |
| **Update** a favorite (heart on) | `fitcheck_outfit_details.favourite` | `favourite: false` | `favourite: true` |
| **Remove** a favorite (heart off) | `fitcheck_outfit_details.favourite` | `favourite: true` | `favourite: false` |

**Favorite toggle in the app** (heart on in My Fits → the outfit appears in Favorites, because `favourite: true`)

| My Fits: heart on for "Business Outfit with voice note" | Favorites: the same outfit under "Your liked fits" |
|---|---|
| [![My Fits with the heart on](images/gdb-my-fits-heart.png)](images/gdb-my-fits-heart.png) | [![Favorites page showing the liked outfit](images/gdb-favorites-page.png)](images/gdb-favorites-page.png) |

**After a successful analyze** (`POST /api/analyze` then `GET /api/getOutfitAnalysis`)

[![Analysis and scores saved — API response showing all fields](images/api-analyze-and-get-outfit-analysis.png)](images/api-analyze-and-get-outfit-analysis.png)

**Photo and voice context sent to Gemini for that outfit**

[![Photo and voice note in the Gemini payload](images/gemini-payload-photo-voice.png)](images/gemini-payload-photo-voice.png)

</details>

</dd></dl>

</details>
