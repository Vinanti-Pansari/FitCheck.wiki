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

**Code:** `frontend/src/services/logger.js`

<br>
</details>

<details name="analytics">
<summary><b>Backend</b></summary>

### 📄 Report

| Report | Link |
|---|---|
| **Analytics&Logging – Backend** (PDF) | TODO (backend team) |

### 📊 Server-side Analytics

TODO (backend team)

### 📝 Google Cloud Logging (backend)

TODO (backend team)

<br>
</details>
