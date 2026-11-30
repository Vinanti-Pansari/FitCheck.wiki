
<details name="description">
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
<details name="description">
<summary><b>Issue Board</b> (5 screenshots over time)</summary>

The project board at 5 points during the project, oldest first.

| | |
|---|---|
| <a href="https://github.com/user-attachments/assets/9c3eb247-6ed7-4bc9-8d3c-b7f9fda285cf"><img src="https://github.com/user-attachments/assets/9c3eb247-6ed7-4bc9-8d3c-b7f9fda285cf" alt="issue_board1" width="420"></a><br>**1. TODO: date** | <a href="https://github.com/user-attachments/assets/17aa69e9-0987-454f-aaca-2e1740c5d24c"><img src="https://github.com/user-attachments/assets/17aa69e9-0987-454f-aaca-2e1740c5d24c" alt="issue_board3" width="420"></a><br>**2. TODO: date** |
| <a href="https://github.com/user-attachments/assets/48b6d67a-6a4c-4a13-94f1-96d7d92f2f6f"><img src="https://github.com/user-attachments/assets/48b6d67a-6a4c-4a13-94f1-96d7d92f2f6f" alt="issue_board5" width="420"></a><br>**3. TODO: date** | <a href="https://github.com/user-attachments/assets/80b5b422-d860-4db3-9e70-08fd93c8948f"><img src="https://github.com/user-attachments/assets/80b5b422-d860-4db3-9e70-08fd93c8948f" alt="issue_board7" width="420"></a><br>**4. TODO: date** |
| <a href="https://github.com/user-attachments/assets/413f3372-df9b-48eb-8fe3-b4196666f1ca"><img src="https://github.com/user-attachments/assets/413f3372-df9b-48eb-8fe3-b4196666f1ca" alt="issue_board8" width="420"></a><br>**5. TODO: date** |   |

</details>
<details name="description">
<summary><b>Frontend Code Files</b></summary>

All paths are under `frontend/src/`.

#### App setup

| File | What it does |
|---|---|
| `index.js` | Starts React, Google Analytics, click tracking and error logging, and logs `app_loaded`. |
| `App.jsx` | Sets up the routes, public and signed-in-only pages, the toast system, and page-view tracking. |
| `context/AuthContext.jsx` | Keeps the signed-in Firebase user, signs out, and signs the user out after 2 hours of inactivity. |
| `redux/store.js`, `redux/slices/` | Redux store: `appSlice` (session user), `formSlice` (form state), `themeSlice` (light and dark theme). |
| `redux/reduxHooks.js` | Short hooks for reading and updating the Redux state from components. |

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

#### Page helpers

| File | What it does |
|---|---|
| `pages/UploadOutfit/components/StepBar.jsx` | The 1-2-3 progress bar at the top of Upload Outfit. |
| `pages/UploadOutfit/components/PhotoStep.jsx` | Step 1: choose a photo from the device or Google Photos, preview, zoom, replace or remove it. |
| `pages/UploadOutfit/components/VoiceStep.jsx` | Step 2: record a voice note or upload an audio file, play it back, replace or clear it. |
| `pages/UploadOutfit/components/VoiceRecorder.jsx` | The in-browser recorder (microphone, up to 2 minutes). |
| `pages/UploadOutfit/components/DetailsStep.jsx` | Step 3: outfit name, occasion and style. |
| `pages/SignIn/hooks/useGoogleSignIn.js` | Google sign-in popup, then creates the backend session (`POST /auth/session`). |
| `pages/WeeklyTips/useTipsOutfit.js` | Loads the outfit photo for the Tips page; the tips still show if the photo fails. |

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
| `outfitStorage.js` | Uploads the outfit photo and voice note to Firebase Storage. |
| `googlePhotos.js` | Google Photos Picker: lets the user choose a photo from their Google Photos account. |
| `imageUpload.js` | Prepares a photo before upload: shrinks large photos and converts iPhone HEIC photos to JPEG. |
| `contactApi.js` | Sends the Contact form message to the backend (`POST /sendMessage`). |
| `contactValidation.js` | Checks the Contact form fields and returns an error message for each one. |
| `apiError.js` | Turns any failed request into a clear message for the user. |
| `analytics.js` | Google Analytics 4: page views and events. |
| `logger.js` | Sends frontend logs to the backend, which writes them to Google Cloud Logging. |

#### Hooks (`hooks/`)

| Hook | What it does |
|---|---|
| `useAccountAuth` | Email sign-up and sign-in, with friendly error messages. |
| `useFits` | Loads My Fits or Favorites one page at a time, and starts again when the filter changes. |
| `useInfiniteScroll` | Loads the next page when the user scrolls near the end of the list. |
| `useMasonry` | Masonry grid for My Fits and Favorites: each card keeps its own photo height. |
| `useLikedFits` | Remembers which fits the user liked in this browser. |
| `useAverageAnalysis` | Loads the Home dashboard averages. |
| `useStyleJourney` | Loads the weekly Style Journey scores and outfits for the Home graph. |
| `useOutfitAnalysis` | Loads one outfit's analysis and turns it into what the Style Analysis page shows. |
| `usePhotoUpload` | Holds the chosen photo and uploads it to Firebase Storage. |
| `useVoiceUpload` | Holds the voice note and uploads it to Firebase Storage. |
| `useAudioRecorder` | Records audio from the microphone in the browser. |
| `useGooglePhotosPicker` | Opens the Google Photos Picker and returns the chosen photo. |

#### Components (`components/`)

| Component | What it does |
|---|---|
| `Navbar`, `Sidebar`, `Footer` | Top navigation and profile menu, the signed-in side menu, and the footer on public pages. |
| `FitCard` | One outfit card: photo, name, score and favorite heart. |
| `JourneyGraph` | The Style Journey line graph on Home. |
| `ScoreRing`, `Progress` | The round overall score and the score bars on Home. |
| `StyleAnalysis/*` | Parts of the Style Analysis page: score ring, score bars, palette chips, tags, photo, info cards. |
| `Modal` | Pop-up window, used to choose a photo or audio source. |
| `Toast` | The success, error and info message shown at the bottom of the screen. |
| `Loader` | Loading spinner. |
| `GoogleSignInButton` | The "Sign in with Google" button. |
| `FormInput`, `FormTextarea`, `PasswordInput` | Form fields with labels and error messages; the password field has show and hide. |
| `Link`, `Image` | Styled link and image, used on the Welcome and About pages. |
| `ScrollToTop` | Scrolls to the top of the page on every page change. |

#### Shared data and assets

| Folder | What it holds |
|---|---|
| `data/aesthetics.js` | The style list (Casual, Streetwear, Formal, Vintage, Minimalist) used on Upload, Favorites and Profile. |
| `data/fitRanges.js` | The week ranges for the Home dropdown (one to six weeks). |
| `assets/` | Images, illustrations and SVG icons. |
| `styles/index.css` | Global styles. |

#### Project and deployment files (under `frontend/`)

| File | What it does |
|---|---|
| `public/index.html` | The single HTML page the React app runs in. |
| `package.json` | Dependencies and the start, build and test scripts. |
| `.env.example` | Every setting the app needs (Firebase, API address, Google Analytics), without real values. |
| `Dockerfile`, `nginx.conf` | Builds the app and serves it with nginx on Cloud Run. |
| `firestore.rules`, `storage.rules` | Who can read and write data in Firestore and Firebase Storage. |

</details>
<details name="description">
<summary><b>Backend Code Files</b></summary>

All paths are under `backend/`.

#### App setup

| File | What it does |
|---|---|
| `app.js` | Express entry point: CORS, request logging, GA4 middleware, API-error GA4 middleware, mounts routes, `POST /api/log-frontend`, global error handler, and `node app.js` startup with `dotenv`. |
| `services/config.js` | Builds injected dependencies: Firebase Admin, Firestore, Storage, Gemini/ADK analyzers, Cloud Logging, and GA4 tracker from environment variables. |
| `config/firebaseAdmin.js` | Shared Firebase Admin app for auth, profile, and message routes (reuses the app started in `config.js` when present). |

#### Routes (`routes/`)

| File | What it does |
|---|---|
| `fitcheckRoutes.js` | Main API: `POST /analyze`, `GET /getOutfitAnalysis`, fits lists, favourites, style journey, averages, outfit photo, style tips, contact message. |
| `authRoutes.js` | `POST /signin`, `/signup`, `/session` (Firebase token → user record), `/firebase-test`. |
| `profileRoutes.js` | `GET` and `PATCH /api/profile` for the signed-in user's profile. |
| `firebaseTestRoutes.js` | Dev route to confirm Firestore connectivity. |

#### Controllers (`controllers/`)

| File | What it does |
|---|---|
| `analyzeController.js` | Outfit submit, load analysis, serve private photo, on-demand style tips; GA4 `outfit_upload_attempt`, `outfit_upload_success`, `outfit_analyzed`. |
| `authController.js` | Sign-up, sign-in, session creation, Firebase test; GA4 `user_session_created`. |
| `profileController.js` | Read and validate profile updates; GA4 `profile_saved`. |
| `saveFavouritesController.js` | Toggle `favourite` on an owned outfit; GA4 `favorite_toggled`. |
| `myFitListController.js` | Paginated list of the user's outfits with scores and signed photo URLs. |
| `favouriteListController.js` | Paginated favourites, optional category filter. |
| `averageAnalysisController.js` | Home dashboard averages (overall score, criteria, saved count). |
| `styleJourneyController.js` | Weekly score buckets for the Home Style Journey graph. |
| `messageController.js` | Validates and saves the Contact form to Firestore. |

#### Services (`services/`)

| File | What it does |
|---|---|
| `analyzeService.js` | Full `/analyze` pipeline: download photo/audio from HTTPS URLs, call Gemini, save to Firestore/Storage, lifecycle logging. |
| `outfits.js` | Firestore + Storage store: create pending outfit, complete analysis, favourites, fit lists, style journey queries. |
| `gemini.js` | **Gemini Developer API** + **Google ADK**: `createAnalyzer` (scored outfit feedback), `createStyleMentor` (5 tips + best occasion), **`FeedbackTransformAgent`** (validates and normalizes model JSON with Zod); GA4 `gemini_api_call` on each model request. |
| `authService.js` | Email/password sign-up and sign-in via Firebase Identity Toolkit REST API; creates/updates `users` documents on session. |
| `profileService.js` | Reads and updates `users` profile fields (`name`, `styleGoal`, `aesthetics`, `photoURL`). |
| `messageService.js` | Writes contact messages to `fitcheck_messages`. |
| `logging.js` | Google Cloud Logging: `http_request`, `service_call`, `analyze_lifecycle`, `X-Request-Id`, `/api/log-frontend` handler; failed service calls record `errorName`, `errorCode`, `statusCode`. |
| `ga4.js` | GA4 Measurement Protocol — server-side events without PII; reads `X-GA-Client-Id` from the browser; `createApiErrorMiddleware` emits `api_error` on failed API responses; tracking failures never break requests. |

#### Middleware (`middleware/`)

| File | What it does |
|---|---|
| `auth.js` | `requireAuthentication` — verifies `Authorization: Bearer <Firebase ID token>`, sets `req.user` (used on outfit and profile APIs). |
| `verifyFirebaseToken.js` | Lighter check for `POST /api/auth/session` — sets `req.firebaseUser`. |

**CORS** is configured in `app.js` (not a separate file): allows all origins, exposes `X-Request-Id`, and permits `Authorization`, `Content-Type`, and `X-GA-Client-Id`.

#### Models (`models/`)

No separate model classes yet — `models/` is a placeholder. Data shapes are enforced with **Zod** schemas in `services/gemini.js` and field validation in controllers.

#### Scripts and tests

| File | What it does |
|---|---|
| `scripts/verify-ga4.js` | Sends one test event to GA4's debug Measurement Protocol endpoint. |
| `test/*.test.js` | `node --test` coverage for API routes, logging, GA4, auth, and outfit flows. |

#### Project and deployment files (under `backend/`)

| File | What it does |
|---|---|
| `package.json` | Dependencies (Express, Firebase Admin, Gemini, ADK, Cloud Logging) and `npm start` / `npm test`. |
| `.env.example` | Required settings (project, bucket, Gemini) and optional GA4 Measurement Protocol vars. |
| `.gcloudignore` | Excludes `.env`, credentials, and `node_modules` from Cloud Run source deploys. |
| `README.md` | API reference, Firestore schema, and Cloud Run deploy notes. |

</details>
