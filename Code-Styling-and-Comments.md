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
<summary><b>Folder structure</b></summary>

Code is split by job: `pages/` (one folder per screen), `components/` (reusable UI), `hooks/` (reusable logic), `services/` (every call to the backend, Firebase and Google), `context/` and `redux/` (app state), `data/` (shared lists).

</details>
<details name="styling-fe">
<summary><b>Comments</b></summary>

Files start with a comment saying what they do, and functions, hooks and non-obvious blocks have comments explaining what they do and why.

> **TODO:** before submitting, check that every file has a header comment; the professor expects comments throughout.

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

> **TODO (backend team):** naming rules for variables, functions, files, routes and constants, with examples from the backend code.

</details>
<details name="styling-be">
<summary><b>Folder structure</b></summary>

> **TODO (backend team):** what goes in `routes/`, `controllers/`, `middleware/`, `services/` and `models/`.

</details>
<details name="styling-be">
<summary><b>Comments</b></summary>

> **TODO (backend team):** 2 or 3 real examples from the backend code: a file header, a function comment, and a comment explaining why.

</details>
<details name="styling-be">
<summary><b>Other conventions</b></summary>

> **TODO (backend team):** error handling, logging, linting and anything else the backend follows.

</details>

</dd></dl>

</details>
