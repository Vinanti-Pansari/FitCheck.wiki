FitCheck uses **Google Cloud Firestore** (Native mode), in Firebase project `fitcheck-685be`. Photos and voice notes are stored in **Firebase Storage**, and Firestore keeps only their links. The **frontend** (React) reads and writes some data directly, and the **backend** (Express API) handles the rest.

_Click a section to expand it._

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

#### How the backend connects

The Express API uses the **Firebase Admin SDK**, started in `TODO: file` with a service account on Cloud Run. It is not limited by the security rules, so every API call first checks the user's **Firebase ID token** (sent by the app as `Authorization: Bearer <token>`).

> **TODO (backend team):** the file that starts the Admin SDK, the service account used on Cloud Run, the database region, and the middleware that checks the token.

#### Backend collections

> **TODO (backend team):** each collection with a field table (field, type, example): users/profile, analysis results (scores, feedback, best occasion), favorites, style tips.

#### Backend Storage

> **TODO (backend team):** where the backend saves its own copy of each photo (for example `outfits/{outfitId}/photos/front.jpg`).

</details>

</dd></dl>

**Screenshots:** Firestore console with the collections, and one document opened.

⬇️ DROP: Firestore collections

⬇️ DROP: one document opened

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

The app calls these APIs; the backend runs the Firestore query.

| Action in the app | What changes | API call | Firestore query |
|---|---|---|---|
| Upload an outfit: analysis | **Add** the analysis result | `POST /api/analyze` | TODO (backend) |
| Open My Fits | **Read** the user's outfits, newest first, one page at a time | `GET /api/getMyFitList?page=N` | TODO (backend) |
| Open Favorites, pick a style | **Read** favorites in that category | `GET /api/getFavouriteList?page=N&category=Casual` | TODO (backend) |
| Tap the heart on a fit | **Update**: add to favorites | `PUT /api/saveFavourites` with `{ outfitId, favourite: true }` | TODO (backend) |
| Untap the heart | **Update**: remove from favorites | `PUT /api/saveFavourites` with `{ outfitId, favourite: false }` | TODO (backend) |
| Save the profile | **Update** name, style goal, aesthetics | `PATCH /api/profile` | TODO (backend) |
| Change the profile photo | **Update** `photoURL` on the profile | `PATCH /api/profile` with `{ photoURL }` | TODO (backend) |
| Home dashboard | **Read** averages and weekly scores | `GET /api/getAverageAnalysis`, `GET /api/getStyleJourney` | TODO (backend) |

> **TODO (backend team):** replace each "TODO (backend)" above with the real Firestore query from the backend code, and add a screenshot of that code. Format example only, not the real names:
> `db.collection("outfits").where("userId", "==", uid).orderBy("createdAt", "desc").limit(10)`

**How data is removed:** untapping the heart removes an outfit from the user's favorites (`PUT /api/saveFavourites` with `favourite: false`). TODO (backend team): add any other delete the backend does.

</details>

</dd></dl>

### Before and after

Screenshots from the **Firebase console** (Firestore and Storage), taken before and after each action in the app, so the change in the data is visible.

> **TODO (backend team):** take these screenshots in the collections the backend writes to, and name the collection and field under each screenshot. Use the same document for before and after, and make the changed field visible.

| Action in the app | Database | Before | After |
|---|---|---|---|
| **Add** a new outfit | Firestore: TODO (backend) collection of analysis results; Storage: `outfits/` folder | ⬇️ DROP: collection before the upload | ⬇️ DROP: the new document, opened |
| **Update** a favorite (heart on) | Firestore: TODO (backend) collection and favorite field | ⬇️ DROP: the document with the field `false` | ⬇️ DROP: the same document with the field `true` |
| **Remove** a favorite (heart off) | Firestore: TODO (backend) collection and favorite field | ⬇️ DROP: the document with the field `true` | ⬇️ DROP: the same document with the field `false` |

</details>
