FitCheck uses **Google Cloud Firestore** (Native mode), in Firebase project `fitcheck-685be`. Photos and voice notes are stored in **Firebase Storage**, and Firestore keeps only their links.

_Click a section to expand it._

<details name="database">
<summary><b>Part 1: Setup and structure</b></summary>

#### Setup

1. Created Firebase project `fitcheck-685be` and enabled **Firestore** (Native mode) and **Storage**.
2. Enabled **Firebase Authentication** (email/password and Google).
3. Added security rules (`firestore.rules`, `storage.rules`) so that each user can only read and write their own data.
4. The frontend connects with the Firebase web keys in `.env` (`REACT_APP_FIREBASE_*`). The backend connects with the Firebase Admin SDK on Cloud Run.

> **TODO (backend team):** region of the database, and how the backend authenticates (service account).

#### Collections

Each collection says which part of the app writes to it: the **frontend** (React, straight to Firestore) or the **backend** (Express API).

##### `outfits`: one document per uploaded outfit

**Written by:** frontend (`services/outfitStorage.js`). **Read by:** backend APIs.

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

##### Backend collections

**Written by:** backend.

> **TODO (backend team):** add each backend collection the same way (name, "Written by", and a field table): users/profile, analysis results (scores, feedback, best occasion), favorites, style tips.

#### Firebase Storage folders

**Written by:** frontend (photos and voice notes upload straight from the browser).

| Path | Holds |
|---|---|
| `outfits/{userId}/{draftId}/photo.{ext}` | outfit photo (image, under 10 MB) |
| `outfits/{userId}/{draftId}/voice.{ext}` | voice note (audio, under 10 MB) |
| `profile/{userId}.jpg` | profile photo |

#### Security rules

`firestore.rules`: a signed-in user can read only outfits where `userId` is their uid, and can create one only with those 8 fields. Outfits can't be edited or deleted from the app.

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

> **TODO (screenshot):** Firestore console with the collections, and one document opened.

</details>
<details name="database">
<summary><b>Part 2: How data is added, updated and removed</b></summary>

**Done by:** **Frontend** means the React app writes straight to Firestore or Storage. **Backend API** means the app calls the API, and the backend runs the query.

| Action in the app | Done by | What changes | Query |
|---|---|---|---|
| Upload an outfit: photo step | Frontend | **Add** file to Storage | `uploadBytes(ref(storage, "outfits/{uid}/{draftId}/photo.jpg"))` |
| Upload an outfit: voice step | Frontend | **Add** file to Storage | `uploadBytes(ref(storage, "outfits/{uid}/{draftId}/voice.webm"))` |
| Analysis finishes | Frontend | **Add** an `outfits` document | `addDoc(collection(db, "outfits"), { userId, outfitName, … })` |
| Analysis | Backend API | **Add** the analysis result | TODO (backend): e.g. `db.collection(...).doc(outfitId).set(...)` |
| Open My Fits | Backend API | **Read** the user's outfits, newest first, 1 page at a time | `GET /api/getMyFitList?page=N` → TODO (backend query, e.g. `where("userId","==",uid).orderBy("createdAt","desc")`) |
| Open Favorites, pick a style | Backend API | **Read** favorites in that category | `GET /api/getFavouriteList?page=N&category=Casual` → TODO (backend query) |
| Tap the heart on a fit | Backend API | **Update** the favorite flag | `PUT /api/saveFavourites` with `{ outfitId, favourite: true }` |
| Untap the heart | Backend API | **Update** (remove from favorites) | `PUT /api/saveFavourites` with `{ outfitId, favourite: false }` |
| Save the profile | Backend API | **Update** name, style goal, aesthetics | `PATCH /api/profile` |
| Change the profile photo | Frontend + Backend API | **Add / replace** the file and **update** `photoURL` | `uploadBytes(ref(storage, "profile/{uid}.jpg"))`, then `PATCH /api/profile { photoURL }` |
| Home dashboard | Backend API | **Read** averages and weekly scores | `GET /api/getAverageAnalysis`, `GET /api/getStyleJourney` |
| Remove a photo before saving | Frontend | No database change: the draft is discarded | none |

> **TODO (screenshots, before and after):** for one add (new outfit), one update (favorite on and off) and one remove, show the Firestore document before and after.

</details>
