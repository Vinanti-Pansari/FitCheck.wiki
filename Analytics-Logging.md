_Click a section to expand it._

<details name="analytics" open>
<summary><b>Frontend</b></summary>

### 📄 Report

| Report | Link |
|---|---|
| **Analytics&Logging – Frontend** (PDF, 20 slides) | **[Open the PDF](https://github.com/Vinanti-Pansari/FitCheck/blob/main/documentation/Analytics-Logging.pdf)** |

### 📊 Google Analytics 4

| | |
|---|---|
| **Library** | `react-ga4` |
| **Tracks** | Every page view, button / link click, form submit, dropdown change and file choice |
| **Custom events** | `photo_selected`, `voice_note_uploaded`, `outfit_saved`, `favorites_filter_clicked`, `profile_saved` |
| **Code** | `frontend/src/services/analytics.js` |

### 📝 Google Cloud Logging

**Flow:** React app → `POST /api/log-frontend` → backend → Cloud Logging (log name `react-frontend-logs`)

| What is logged | Example event |
|---|---|
| Every API call, with status and time | `getStyleJourney_success`, `signIn_failure` |
| Firebase steps (Google popup, email sign-in, Storage upload) | `fit_upload_image_success` |
| Upload-flow failures, with the stage | `saveOutfitRecord_failure` |
| Sign-out, including the 2-hour inactivity timeout | `sign_out` |
| Every GA event and uncaught errors | `ui_click`, `unhandled_error` |

**Client linking:** `frontend/src/services/gaClientId.js` reads the `_ga` cookie; `logger.js` sends it as `X-GA-Client-Id` on backend requests so server GA4 events can match the same browser user.

**Code:** `frontend/src/services/logger.js`, `frontend/src/services/gaClientId.js`

<br>
</details>

<details name="analytics">
<summary><b>Backend</b></summary>

### 📄 Report

| Report | Link |
|---|---|
| **Analytics&Logging – Backend** (PDF, 15 slides) | **[Open the PDF](https://github.com/Vinanti-Pansari/FitCheck/blob/main/documentation/FitCheck-Backend-GA4-Analytics-Report.pdf)** |

### 📊 Server-side Analytics (GA4 Measurement Protocol)

| | |
|---|---|
| **Code** | `backend/services/ga4.js`, controllers, `backend/services/gemini.js` |
| **Env vars** | `GA4_MEASUREMENT_ID`, `GA4_API_SECRET` (aliases `GA_MEASUREMENT_ID`, `GA_API_SECRET`); leave empty to disable |
| **Verify** | `cd backend && node -r dotenv/config scripts/verify-ga4.js` |
| **Client ID** | Reads `X-GA-Client-Id` header or `_ga` cookie; otherwise uses an ephemeral server `client_id` |

**Server events (no PII):**

| Event | When |
|---|---|
| `outfit_upload_attempt` | `POST /api/analyze` (or legacy `/analyze`) starts |
| `outfit_upload_success` | Outfit analysis saved successfully (`status_code`, `response_time_ms`) |
| `outfit_analyzed` | Same request — whether a voice note was included (`has_audio`) |
| `gemini_api_call` | Each Gemini `generateContent` call (`status`, `response_time_ms`, `endpoint`) |
| `api_error` | Any API route returns 4xx/5xx (`createApiErrorMiddleware`) |
| `user_session_created` | Firebase session established |
| `profile_saved` | Profile patched |
| `favorite_toggled` | Heart toggled on an outfit |

Tracking is **non-blocking**: `safeTrackFromRequest` and async `trackEvent` mean GA4 failures never change HTTP responses.

### 📝 Google Cloud Logging (backend)

| | |
|---|---|
| **Code** | `backend/services/logging.js`, `backend/app.js` |
| **Log name** | `fitcheck` (when `GOOGLE_CLOUD_PROJECT` is set); otherwise stdout |
| **Request tracing** | Every request gets `X-Request-Id`; `http_request` log on finish (`method`, `path`, `statusCode`, `durationMs`) |

| `logType` | Purpose |
|---|---|
| `http_request` | One line per HTTP response |
| `http_error` | Unhandled errors from the global Express handler |
| `service_call` | Wrapped external calls (e.g. Gemini `generateContent`); failures include `errorName`, `errorCode`, `statusCode` |
| `analyze_lifecycle` | Step-by-step `/analyze` pipeline (download → Gemini → Firestore) |
| `style_tips_lifecycle` | On-demand style-tips flow |
| `frontend_log` | Entries from `POST /api/log-frontend` → log name `react-frontend-logs` |

**CORS** exposes `X-Request-Id` and allows `X-GA-Client-Id` so the frontend can correlate logs and analytics.

<br>
</details>