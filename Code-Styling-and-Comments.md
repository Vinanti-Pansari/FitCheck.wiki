Both the frontend and the backend use consistent **camelCase** naming and are commented throughout.

_Click a section to expand it._

<details name="styling">
<summary><b>Frontend (React)</b></summary>

<dl><dd>
<br>

<details name="styling-fe">
<summary><b>Naming (camelCase)</b></summary>

| What | Style | Examples |
|---|---|---|
| Variables and functions | camelCase | `selectedRange`, `journeyPoints`, `handleAvatarChange`, `getStyleJourney` |
| React components and their files | PascalCase | `UploadOutfit.jsx`, `JourneyGraph`, `FitCard` |
| Hooks | camelCase starting with `use` | `useFits`, `useStyleJourney`, `usePhotoUpload` |
| Constants | UPPER_SNAKE_CASE | `SESSION_TIMEOUT_MS`, `TIMEOUT_MS`, `AESTHETICS` |
| Service files | camelCase | `fitsApi.js`, `profileApi.js`, `outfitStorage.js` |
| CSS classes | kebab-case | `hd-empty`, `look-hero`, `filter-btn` |
| Logged event names | snake_case, as GA4 requires | `photo_selected`, `outfit_saved` |

</details>
<details name="styling-fe">
<summary><b>Comments</b></summary>

Comments have been added throughout the code: a header on each file saying what it does, and comments on functions, hooks and non-obvious blocks explaining what they do and why. Here are a few examples.

**File header** (`services/logger.js`):

```js
// Frontend logging for Google Cloud Logging.
// React can't write to Cloud Logging directly (that would put Google Cloud credentials in the browser),
// so each entry is sent to the backend route POST /api/log-frontend, which writes it to Cloud Logging.
// Entry shape: { level, event, details, url, timestamp }
```

**Function** (`services/analysisApi.js`):

```js
/**
 * Runs the analysis and resolves with the outfitId the API returns.
 * The voice note is optional and is left out of the request when there is none.
 * The API requires the signed-in user's Firebase ID token, sent as a Bearer token.
 */
export const analyzeOutfit = async ({ imageUrl, audioUrl, outfitName, occasion, category }) => {
```

**Why, not just what** (`context/AuthContext.jsx`):

```js
// Signed-in users are signed out after 2 hours without activity
const SESSION_TIMEOUT_MS = 2 * 60 * 60 * 1000;
...
// Storage can be blocked (private windows), so every access is wrapped
```

**Inside a page** (`pages/Home/Home.jsx`):

```js
// One graph point per week, labelled with the API's week number; a week with no score has no point
const journeyPoints = rangeWeeks.map((week) => ({
  score: week.averageOutfitScore,
  label: `W${week.week}`,
}));
```

</details>
<details name="styling-fe">
<summary><b>Other conventions</b></summary>

- Function components and hooks only, no class components.
- Every API call has a timeout, and every error is turned into a plain message for the user by `services/apiError.js`.
- No personal data is sent to Google Analytics or Cloud Logging: no passwords, tokens, typed text or full URLs.
- ESLint with the `react-app` rules (from Create React App).

</details>

</dd></dl>

</details>
<details name="styling">
<summary><b>Backend (Express / Node)</b></summary>

<dl><dd>
<br>

<details name="styling-be">
<summary><b>Naming (camelCase)</b></summary>

| What | Style | Examples |
|---|---|---|
| Variables and functions | camelCase | `outfitId`, `getUserFitList`, `requireAuthentication`, `createDependencies` |
| Controller factory functions | `create` + PascalCase + `Controller` | `createAnalyzeController`, `createSaveFavouritesController` |
| Files | camelCase | `analyzeController.js`, `outfits.js`, `firebaseAdmin.js` |
| Route files | camelCase + `Routes` | `fitcheckRoutes.js`, `authRoutes.js` |
| HTTP route paths | camelCase (legacy FitCheck API) | `/api/analyze`, `/api/getMyFitList`, `/api/saveFavourites` |
| Nested REST-style paths | kebab-case segments | `/api/outfits/:outfitId/style-tips`, `/api/outfits/:outfitId/photo` |
| Constants | UPPER_SNAKE_CASE | `COLLECTIONS`, `FIT_LIST_PAGE_SIZE`, `REQUEST_ID_HEADER`, `GA4_CLIENT_ID_HEADER` |
| Custom error classes | PascalCase + `Error` | `OutfitNotFoundError`, `ProfileNotFoundError` |
| Firestore collection names | lowercase snake_case with prefix | `fitcheck_outfit_details`, `fitcheck_outfit_analysis_scores` |
| Cloud Logging `logType` / GA4 event names | snake_case | `http_request`, `service_call`, `outfit_upload_attempt`, `outfit_upload_success`, `outfit_analyzed`, `gemini_api_call`, `api_error`, `user_session_created`, `profile_saved`, `favorite_toggled` |
| Environment variables | UPPER_SNAKE_CASE | `GOOGLE_CLOUD_PROJECT`, `GEMINI_API_KEY`, `GA4_MEASUREMENT_ID`, `GA4_API_SECRET` |

</details>
<details name="styling-be">
<summary><b>Comments</b></summary>

Every backend file starts with a one-line header. Functions and non-obvious blocks get short comments that explain **why**, not just what. Examples from the repo:

**File header** (`services/logging.js`):

```js
// Cloud Logging wrapper, request IDs, and /analyze lifecycle step numbering.
```

**File header** (`services/analyzeService.js`):

```js
// Downloads outfit media from HTTPS URLs, then runs Gemini/ADK and saves to Firestore/Storage.
```

**Why, not just what** (`middleware/auth.js`):

```js
// checkRevoked=true so revoked tokens are rejected immediately.
req.user = await auth.verifyIdToken(match[1], true);
```

**Why, not just what** (`services/analyzeService.js`):

```js
// Only public HTTPS URLs are allowed (blocks SSRF via private IPs).
```

**Inline on a route** (`routes/fitcheckRoutes.js`):

```js
router.get("/outfits/:outfitId/style-tips", getStyleTips); // Fresh AI tips, not persisted
```

</details>
<details name="styling-be">
<summary><b>Other conventions</b></summary>

**Error handling**

- Controllers return HTTP status codes with plain JSON messages (`{ error: "..." }` or `{ success: false, message: "..." }`). They do **not** return stack traces or internal details to the client.
- `app.js` has a global Express error handler: logs `http_error` to Cloud Logging and responds with `500` and `{ error: "Internal server error" }`.
- Domain errors use small custom classes (`OutfitNotFoundError`, `ProfileNotFoundError`) and map to `404` in the controller `catch` blocks.
- Auth failures in `requireAuthentication` return `401` with a fixed message; unexpected verification failures call `next(error)` for the global handler.
- Gemini/ADK and Storage failures are caught in services; pending outfits may be marked `status: "failed"` when safe.

**Logging**

- `services/logging.js` writes structured JSON to **Google Cloud Logging** (log name `fitcheck`) when `GOOGLE_CLOUD_PROJECT` is set; otherwise stdout.
- Every HTTP request gets an `X-Request-Id` and an `http_request` log on response finish (method, path, status, `durationMs`).
- External calls use `logger.logServiceCall(service, operation, fn)` — e.g. `Gemini` / `generateContent` with `durationMs` and `status: ok|error`; failures also store `errorName`, `errorCode`, and `statusCode` when available.
- The `/analyze` pipeline logs `analyze_lifecycle` steps (download, Gemini, Firestore) with a fixed step number map.
- Frontend events arrive at `POST /api/log-frontend` and land in `react-frontend-logs`.
- GA4 server events use snake_case names and never include passwords, tokens, or PII (`services/ga4.js`). The browser sends `X-GA-Client-Id` so server events can join the same GA4 user. `createApiErrorMiddleware` tracks `api_error` on 4xx/5xx API responses. `safeTrackFromRequest` ensures analytics failures never change API responses.

**Tests**

- `npm test` runs Node’s built-in test runner (`node --test`) under `backend/test/`. No Jest.
- Dependencies are injected in tests (`createApp` with fake Firestore/Storage) so routes can run without cloud credentials.

**Linting and format**

- No ESLint or Prettier config in the backend package; style matches the existing files (2-space indent, double quotes, semicolons, `require` / `module.exports`).
- **Zod** validates Gemini/ADK JSON shapes in `services/gemini.js` before data is saved.

**Security**

- All outfit and profile APIs require `Authorization: Bearer <Firebase ID token>`.
- Media download URLs are validated (HTTPS only, SSRF checks) before the backend fetches them.
- Secrets (`GEMINI_API_KEY`, `GA4_API_SECRET`) live in environment variables or Secret Manager on Cloud Run — never in source.

</details>

</dd></dl>

</details>
