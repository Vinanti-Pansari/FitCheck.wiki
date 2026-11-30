FitCheck uses **Google Cloud Firestore** (Native mode), in Firebase project `fitcheck-685be`. Photos and voice notes are stored in **Firebase Storage**, and Firestore keeps only their links. The **frontend** (React) reads and writes some data directly, and the **backend** (Express API) handles the rest.

_Click a section to expand it._

<details name="database">
<summary><b>Part 1: Setup and structure</b></summary>

### Shared setup

1. Created Firebase project `fitcheck-685be` and enabled **Firestore** (Native mode) and **Storage**.
2. Enabled **Firebase Authentication** (email/password and Google).
3. Added security rules (`firestore.rules`, `storage.rules`) so that each user can only read and write their own data from the browser.

### Frontend

#### How the frontend connects

The React app uses the **Firebase web SDK**, started in `services/firebase.js` with the keys in `.env` (`REACT_APP_FIREBASE_*`). Every request is made as the signed-in user, so the security rules below apply to it.

#### `outfits` collection: one document per uploaded outfit

Written by the frontend in `services/outfitStorage.js`.

| Field | Type | Example |
|---|---|---|
| `userId` | string | Firebase uid of the owner |
| `outfitName` | string (1 to 100 characters) | `"Interview look"` |
| `occasion` | string | `"Work"` |
| `aesthetic` | string or null | `"Formal"` |
| `photoUrl` | string | Firebase Storage link |
| `voiceUrl` | string or null | Firebase Storage link |
| `analysisId` | string | the `outfitId` returned by the analysis |
| `createdAt` | timestamp | server time |

#### Firebase Storage folders

Uploaded straight from the browser.

| Path | Holds |
|---|---|
| `outfits/{userId}/{draftId}/photo.{ext}` | outfit photo (image, under 10 MB) |
| `outfits/{userId}/{draftId}/voice.{ext}` | voice note (audio, under 10 MB) |
| `profile/{userId}.jpg` | profile photo |

#### Security rules

These rules apply to the frontend, which talks to Firestore and Storage directly from the browser. The backend uses the Firebase Admin SDK, which is not limited by these rules.

`firestore.rules`: a signed-in user can read only outfits where `userId` is their uid, and can create one only with these 8 fields. Outfits can't be edited or deleted from the app.

```
match /outfits/{outfitId} {
  allow read: if request.auth != null && resource.data.userId == request.auth.uid;
  allow create: if request.auth != null
    && request.resource.data.userId == request.auth.uid
    && request.resource.data.keys().hasOnly([
      'userId', 'outfitName', 'occasion', 'aesthetic',
      'photoUrl', 'voiceUrl', 'analysisId', 'createdAt'
    ]);
  allow update, delete: if false;
}
```

`storage.rules`: only the signed-in owner can read, upload or delete files in `outfits/{userId}/`, and uploads must be images or audio under 10 MB.

### Backend

> **TODO (backend team):**
> - How the backend connects: Firebase Admin SDK on Cloud Run, the service account, and the database region.
> - How each API call checks the user (Firebase ID token).
> - Each backend collection with a field table, the same way as `outfits` above: users/profile, analysis results (scores, feedback, best occasion), favorites, style tips.

**Screenshots:** Firestore console with the collections, and one document opened.

⬇️ DROP: Firestore collections

⬇️ DROP: one document opened

</details>
<details name="database">
<summary><b>Part 2: How data is added, updated and removed</b></summary>

### Frontend: written directly to Firestore and Storage

| Action in the app | What changes | Query |
|---|---|---|
| Upload an outfit: photo step | **Add** the photo file to Storage | `uploadBytes(ref(storage, "outfits/{uid}/{draftId}/photo.jpg"))` |
| Upload an outfit: voice step | **Add** the voice file to Storage | `uploadBytes(ref(storage, "outfits/{uid}/{draftId}/voice.webm"))` |
| Analysis finishes | **Add** an `outfits` document | `addDoc(collection(db, "outfits"), { userId, outfitName, … })` |
| Change the profile photo | **Add / replace** the profile photo file | `uploadBytes(ref(storage, "profile/{uid}.jpg"))` |
| Remove a photo before saving | No database change: the draft is discarded | none |

### Backend: through the API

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

### Before and after

| | Before | After |
|---|---|---|
| **Add** a new outfit | ⬇️ DROP | ⬇️ DROP |
| **Update** a favorite (heart on) | ⬇️ DROP | ⬇️ DROP |
| **Remove** a favorite (heart off) | ⬇️ DROP | ⬇️ DROP |

</details>
