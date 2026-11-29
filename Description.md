# Description

FitCheck lets a signed-in user upload an outfit photo (from their device or from **Google Photos**), record or upload a voice note about it, and choose the outfit's name, occasion and style. The backend sends the photo and audio to **Google Gemini**, which returns scores for color harmony, style matching, balance and layering, and accessories, plus feedback and the best occasion for the look. Results are stored in **Firestore**. The user can then:

- see their average scores and weekly **Style Journey** graph on the Home dashboard,
- browse all their outfits in **My Fits** and save favorites,
- read personalized **Style Tips** for each outfit, and
- edit their **Profile** (name, style goal, favorite aesthetics, photo).

## How the app works

```
Sign in (email or Google)
   → Upload outfit: photo → voice note → details
   → Backend: Gemini analysis + ADK agents → stored in Firestore
   → Style Analysis page (scores and feedback)
   → Home dashboard, My Fits, Favorites, Style Tips, Profile
```

## History of commits

Below are the screenshots for commit history

<img width="1440" height="726" alt="FE_Commits6" src="https://github.com/user-attachments/assets/945b34e4-be9c-4419-bd80-0bd9390527ba" />

<img width="1440" height="718" alt="FE_Commits5" src="https://github.com/user-attachments/assets/e9b5a585-c530-4da2-9eff-f0cffdefa5aa" />

<img width="1440" height="650" alt="FE_Commits4" src="https://github.com/user-attachments/assets/fd9cad50-c085-47ca-bee3-cad3c7ad4082" />

<img width="1438" height="653" alt="FE_Commits3" src="https://github.com/user-attachments/assets/8f30c8cf-f225-4e07-ab02-56c468ce96fc" />

<img width="1438" height="650" alt="FE_Commits2" src="https://github.com/user-attachments/assets/02236a16-6b18-4208-82bf-d9b702bfa2f2" />

<img width="1423" height="641" alt="FE_Commits1" src="https://github.com/user-attachments/assets/b83caa80-d77a-4ee6-b33c-ee9d3938b04c" />

<img width="1600" height="296" alt="BE_Commits4" src="https://github.com/user-attachments/assets/46110318-caed-4e07-b6cf-fb2ff958fbe8" />

<img width="1600" height="984" alt="BE_Commits3" src="https://github.com/user-attachments/assets/39bea1f5-ab0b-47e7-9a3f-ddd8095e3fe8" />

<img width="1600" height="1003" alt="BE_Commits2" src="https://github.com/user-attachments/assets/b319d0fb-9da1-42d6-a69c-074912d7e978" />

<img width="1600" height="1370" alt="BE_Commits1" src="https://github.com/user-attachments/assets/d791a65b-aa9d-4ab3-91d7-6d412e162ac5" />


## Issue board over time

<img width="1440" height="647" alt="issue_board1" src="https://github.com/user-attachments/assets/9c3eb247-6ed7-4bc9-8d3c-b7f9fda285cf" />

<img width="1440" height="642" alt="issue_board3" src="https://github.com/user-attachments/assets/17aa69e9-0987-454f-aaca-2e1740c5d24c" />

<img width="1440" height="729" alt="issue_board5" src="https://github.com/user-attachments/assets/48b6d67a-6a4c-4a13-94f1-96d7d92f2f6f" />

<img width="1440" height="722" alt="issue_board7" src="https://github.com/user-attachments/assets/80b5b422-d860-4db3-9e70-08fd93c8948f" />

<img width="1440" height="732" alt="issue_board8" src="https://github.com/user-attachments/assets/413f3372-df9b-48eb-8fe3-b4196666f1ca" />



## Major code files (frontend)

All paths are under `frontend/src/`.

### App setup

| File | What it does |
|---|---|
| `index.js` | Starts React, Google Analytics, click tracking and error logging, and logs `app_loaded`. |
| `App.jsx` | Sets up the routes, public and signed-in-only pages, the toast system, and page-view tracking. |
| `context/AuthContext.jsx` | Keeps the signed-in Firebase user, signs out, and signs the user out after 2 hours of inactivity. |
| `redux/store.js`, `redux/slices/` | Redux store for the session user and app state. |

### Pages (`pages/`)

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

### Services (`services/`): all calls to the backend and Google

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

### Hooks and components

| Folder | What it holds |
|---|---|
| `hooks/` | Reusable logic, such as `useFits` (paged lists), `useStyleJourney`, `usePhotoUpload`, `useVoiceUpload`, `useAudioRecorder`, `useGooglePhotosPicker`, `useInfiniteScroll`. |
| `components/` | Reusable UI, such as `Navbar`, `Sidebar`, `FitCard`, `JourneyGraph`, `Modal`, `Loader`, `Toast`, `StyleAnalysis/*`. |

## Major code files (backend)

> **TODO (backend team):** list the backend files the same way: routes, controllers, services (Gemini, ADK agents), middleware (auth, CORS) and models.
