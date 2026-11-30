# Description

FitCheck lets a signed-in user upload an outfit photo (from their device or from **Google Photos**), record or upload a voice note about it, and choose the outfit's name, occasion and style. The backend sends the photo and audio to **Google Gemini**, which returns scores for color harmony, style matching, balance and layering, and accessories, plus feedback and the best occasion for the look. Results are stored in **Firestore**.

_Click a section to expand it. Click any screenshot to open it full size._

<details>
<summary><b>How the App Works</b></summary>

A signed-in user can:

- upload an outfit and get Gemini's scores and feedback,
- see their average scores and weekly **Style Journey** graph on the Home dashboard,
- browse all their outfits in **My Fits** and save favorites,
- read personalized **Style Tips** for each outfit, and
- edit their **Profile** (name, style goal, favorite aesthetics, photo).

#### Flow

```
Sign in (email or Google)
   → Upload outfit: photo → voice note → details
   → Backend: Gemini analysis + ADK agents → stored in Firestore
   → Style Analysis page (scores and feedback)
   → Home dashboard, My Fits, Favorites, Style Tips, Profile
```

</details>
<details>
<summary><b>Commit History</b> (frontend and backend)</summary>

#### Frontend commits

In the order they were taken.

| | |
|---|---|
| <a href="https://github.com/user-attachments/assets/b83caa80-d77a-4ee6-b33c-ee9d3938b04c"><img src="https://github.com/user-attachments/assets/b83caa80-d77a-4ee6-b33c-ee9d3938b04c" alt="FE_Commits1" width="420"></a><br>**Frontend 1** | <a href="https://github.com/user-attachments/assets/02236a16-6b18-4208-82bf-d9b702bfa2f2"><img src="https://github.com/user-attachments/assets/02236a16-6b18-4208-82bf-d9b702bfa2f2" alt="FE_Commits2" width="420"></a><br>**Frontend 2** |
| <a href="https://github.com/user-attachments/assets/8f30c8cf-f225-4e07-ab02-56c468ce96fc"><img src="https://github.com/user-attachments/assets/8f30c8cf-f225-4e07-ab02-56c468ce96fc" alt="FE_Commits3" width="420"></a><br>**Frontend 3** | <a href="https://github.com/user-attachments/assets/fd9cad50-c085-47ca-bee3-cad3c7ad4082"><img src="https://github.com/user-attachments/assets/fd9cad50-c085-47ca-bee3-cad3c7ad4082" alt="FE_Commits4" width="420"></a><br>**Frontend 4** |
| <a href="https://github.com/user-attachments/assets/e9b5a585-c530-4da2-9eff-f0cffdefa5aa"><img src="https://github.com/user-attachments/assets/e9b5a585-c530-4da2-9eff-f0cffdefa5aa" alt="FE_Commits5" width="420"></a><br>**Frontend 5** | <a href="https://github.com/user-attachments/assets/945b34e4-be9c-4419-bd80-0bd9390527ba"><img src="https://github.com/user-attachments/assets/945b34e4-be9c-4419-bd80-0bd9390527ba" alt="FE_Commits6" width="420"></a><br>**Frontend 6** |

#### Backend commits

In the order they were taken.

| | |
|---|---|
| <a href="https://github.com/user-attachments/assets/d791a65b-aa9d-4ab3-91d7-6d412e162ac5"><img src="https://github.com/user-attachments/assets/d791a65b-aa9d-4ab3-91d7-6d412e162ac5" alt="BE_Commits1" width="420"></a><br>**Backend 1** | <a href="https://github.com/user-attachments/assets/b319d0fb-9da1-42d6-a69c-074912d7e978"><img src="https://github.com/user-attachments/assets/b319d0fb-9da1-42d6-a69c-074912d7e978" alt="BE_Commits2" width="420"></a><br>**Backend 2** |
| <a href="https://github.com/user-attachments/assets/39bea1f5-ab0b-47e7-9a3f-ddd8095e3fe8"><img src="https://github.com/user-attachments/assets/39bea1f5-ab0b-47e7-9a3f-ddd8095e3fe8" alt="BE_Commits3" width="420"></a><br>**Backend 3** | <a href="https://github.com/user-attachments/assets/46110318-caed-4e07-b6cf-fb2ff958fbe8"><img src="https://github.com/user-attachments/assets/46110318-caed-4e07-b6cf-fb2ff958fbe8" alt="BE_Commits4" width="420"></a><br>**Backend 4** |

</details>
<details>
<summary><b>Issue Board</b> (5 screenshots over time)</summary>

The project board at 5 points during the project, oldest first.

| | |
|---|---|
| <a href="https://github.com/user-attachments/assets/9c3eb247-6ed7-4bc9-8d3c-b7f9fda285cf"><img src="https://github.com/user-attachments/assets/9c3eb247-6ed7-4bc9-8d3c-b7f9fda285cf" alt="issue_board1" width="420"></a><br>**1. TODO: date** | <a href="https://github.com/user-attachments/assets/17aa69e9-0987-454f-aaca-2e1740c5d24c"><img src="https://github.com/user-attachments/assets/17aa69e9-0987-454f-aaca-2e1740c5d24c" alt="issue_board3" width="420"></a><br>**2. TODO: date** |
| <a href="https://github.com/user-attachments/assets/48b6d67a-6a4c-4a13-94f1-96d7d92f2f6f"><img src="https://github.com/user-attachments/assets/48b6d67a-6a4c-4a13-94f1-96d7d92f2f6f" alt="issue_board5" width="420"></a><br>**3. TODO: date** | <a href="https://github.com/user-attachments/assets/80b5b422-d860-4db3-9e70-08fd93c8948f"><img src="https://github.com/user-attachments/assets/80b5b422-d860-4db3-9e70-08fd93c8948f" alt="issue_board7" width="420"></a><br>**4. TODO: date** |
| <a href="https://github.com/user-attachments/assets/413f3372-df9b-48eb-8fe3-b4196666f1ca"><img src="https://github.com/user-attachments/assets/413f3372-df9b-48eb-8fe3-b4196666f1ca" alt="issue_board8" width="420"></a><br>**5. TODO: date** |   |

</details>
<details>
<summary><b>Frontend Code Files</b></summary>

All paths are under `frontend/src/`.

#### App setup

| File | What it does |
|---|---|
| `index.js` | Starts React, Google Analytics, click tracking and error logging, and logs `app_loaded`. |
| `App.jsx` | Sets up the routes, public and signed-in-only pages, the toast system, and page-view tracking. |
| `context/AuthContext.jsx` | Keeps the signed-in Firebase user, signs out, and signs the user out after 2 hours of inactivity. |
| `redux/store.js`, `redux/slices/` | Redux store for the session user and app state. |

#### Pages (`pages/`)

| Page | Route | What it does |
|---|---|---|
| `Welcome` | `/` | Landing page for visitors. |
| `SignIn`, `SignUp` | `/signin`, `/signup` | Email and Google sign-in, and account creation. |
| `Home` | `/home` | Dashboard: totals, average analysis, Style Journey graph (1 to 6 weeks), and top 5 looks. |
| `UploadOutfit` | `/upload` | Three-step upload: photo (device or Google Photos), voice note (record or file), details; then sends it for analysis. |
| `StyleAnalysis` | `/analysis` | Shows the Gemini scores and feedback for one outfit. |
| `WeeklyTips` | `/tips` | Best occasion and style tips for one outfit. |
| `MyFits` | `/fits` | All the user's outfits, with infinite scroll. |
| `Favorites` | `/favorites` | Saved outfits, filtered by style category. |
| `Profile` | `/profile` | Name, style goal, aesthetics and profile photo. |
| `About`, `Contact` | `/about`, `/contact` | About the team, and a contact form. |

#### Services (`services/`): all calls to the backend and Google

| File | What it does |
|---|---|
| `config.js` | Every API address and setting, read from `.env`. |
| `firebase.js` | Starts Firebase Auth, Firestore and Storage. |
| `authApi.js` | Sign up and sign in through the backend. |
| `analysisApi.js` | Sends an outfit for analysis, and loads its photo and saved analysis. |
| `fitsApi.js` | My Fits list, Favorites list (by category) and saving favorites. |
| `averageAnalysisApi.js`, `styleJourneyApi.js` | Data for the Home dashboard and graph. |
| `tipsApi.js` | Style tips for one outfit. |
| `profileApi.js` | Reads and updates the profile, and uploads the profile photo. |
| `outfitStorage.js` | Uploads the outfit photo and voice note to Firebase Storage, and saves the outfit record in Firestore. |
| `googlePhotos.js` | Google Photos Picker: lets the user choose a photo from their Google Photos account. |
| `apiError.js` | Turns any failed request into a clear message for the user. |
| `analytics.js` | Google Analytics 4: page views and events. |
| `logger.js` | Sends frontend logs to the backend, which writes them to Google Cloud Logging. |

#### Hooks and components

| Folder | What it holds |
|---|---|
| `hooks/` | Reusable logic, such as `useFits` (paged lists), `useStyleJourney`, `usePhotoUpload`, `useVoiceUpload`, `useAudioRecorder`, `useGooglePhotosPicker`, `useInfiniteScroll`. |
| `components/` | Reusable UI, such as `Navbar`, `Sidebar`, `FitCard`, `JourneyGraph`, `Modal`, `Loader`, `Toast`, `StyleAnalysis/*`. |

</details>
<details>
<summary><b>Backend Code Files</b></summary>

All paths are under `backend/`.

> **TODO (backend team):** list the backend files the same way as [Frontend Code Files](Description-Frontend-Code-Files): routes, controllers, services (Gemini, ADK agents), middleware (auth, CORS) and models.

</details>
