_Click a section to expand it._

<details name="analytics" open>
<summary><b>Frontend</b></summary>

<dl><dd>

**Report (PDF):** [Analytics&Logging – Frontend](https://github.com/Vinanti-Pansari/FitCheck/blob/main/documentation/Analytics%26Logging.pdf)

**Google Analytics 4 (frontend):** `react-ga4` records every page view, and a global listener records every button press, form submit, dropdown change and file choice. Named events include `photo_selected`, `voice_note_uploaded`, `outfit_saved`, `favorites_filter_clicked` and `profile_saved`. Code: `frontend/src/services/analytics.js`.

**Google Cloud Logging (frontend):** `frontend/src/services/logger.js` sends each entry (`level`, `event`, `details`, `url`, `timestamp`) to `POST /api/log-frontend`, which writes it to the `react-frontend-logs` log. It logs:

- every API call: `<apiName>_success` or `<apiName>_failure`, with status and time taken,
- Firebase steps: Google popup, email sign-in, Storage uploads,
- sign-out, including the 2-hour inactivity timeout,
- every Google Analytics event, and uncaught errors.

</dd></dl>
<br>
</details>

<details name="analytics">
<summary><b>Backend</b></summary>

<dl><dd>

**Report (PDF):** TODO (backend team): add the backend Analytics&Logging PDF link here.

**Server-side Analytics and Cloud Logging:** TODO (backend team).

</dd></dl>
<br>
</details>
