Each screenshot shows the live app at [https://fitcheck-frontend-35306326656.us-west1.run.app](https://fitcheck-frontend-35306326656.us-west1.run.app).

_Click a section to expand it. Click any screenshot to open it full size._

<details name="demo">
<summary><b>1. Results for each team member</b></summary>

Each team member signed in with their own account and uploaded their own outfits. Each user sees only their own outfits, scores and Style Journey.

**Vinanti Pansari: Home dashboard**

⬇️ DROP SCREENSHOT HERE: Vinanti's Home page

**Vinanti Pansari: Style Analysis result**

⬇️ DROP SCREENSHOT HERE: one of Vinanti's Style Analysis pages

**Prachee Patil: Home dashboard**

⬇️ DROP SCREENSHOT HERE: Prachee's Home page

**Prachee Patil: Style Analysis result**

⬇️ DROP SCREENSHOT HERE: one of Prachee's Style Analysis pages

**Varsha Vinod: Home dashboard**

⬇️ DROP SCREENSHOT HERE: Varsha's Home page

**Varsha Vinod: Style Analysis result**

⬇️ DROP SCREENSHOT HERE: one of Varsha's Style Analysis pages

</details>
<details name="demo">
<summary><b>2. Adding a new image to Google Photos changes the output</b></summary>

FitCheck reads photos from the user's **Google Photos** account through the Google Photos Picker. Adding a new photo there and analyzing it in FitCheck updates the user's results.

**Step 1: Before.** The Home dashboard before the new outfit (number of outfits, average score and Style Journey).

⬇️ DROP SCREENSHOT HERE: Home before

**Step 2: Add the photo to Google Photos.** A new outfit photo uploaded to the user's Google Photos account.

⬇️ DROP SCREENSHOT HERE: the new photo in Google Photos

**Step 3: Pick it in FitCheck.** Upload Outfit → Choose photo → **From Google Photos**, then the new photo is selected in the picker.

⬇️ DROP SCREENSHOT HERE: the Google Photos Picker with the photo selected

**Step 4: The new result.** Gemini's scores and feedback for the new outfit.

⬇️ DROP SCREENSHOT HERE: Style Analysis for the new outfit

**Step 5: After.** The Home dashboard now counts one more outfit, and the average score and Style Journey include it.

⬇️ DROP SCREENSHOT HERE: Home after

</details>
<details name="demo">
<summary><b>3. How audio is gathered, and how it changes the output</b></summary>

On step 2 of Upload Outfit, the user either **records a voice note** in the browser (up to 2 minutes, using the microphone) or **uploads an audio file** (MP3, WAV or M4A, up to 25 MB). The audio is saved to Firebase Storage, and its link is sent with the photo for analysis, so Gemini can use what the user says in its feedback.

**Gathering audio: recording a voice note**

⬇️ DROP SCREENSHOT HERE: the voice step while recording or after recording

**Same photo, without a voice note.** The result uses the photo only.

⬇️ DROP SCREENSHOT HERE: Style Analysis without a voice note

**Same photo, with a voice note** (for example: "I'm wearing this to a job interview and feel a bit overdressed"). The feedback now reflects what the user said.

⬇️ DROP SCREENSHOT HERE: Style Analysis with a voice note

</details>
<details name="demo">
<summary><b>4. Data stored in the "Google Database"</b></summary>

Outfits and their results are stored in **Firestore**. The photo and voice files are stored in **Firebase Storage**, and Firestore keeps their links. See the ["Google Database"](Google-Database) page for the full structure.

**Firestore: collections** (see [Google Database](Google-Database) for field tables — `fitcheck_outfit_details`, `fitcheck_outfit_media`, `fitcheck_outfit_analysis`, `fitcheck_outfit_analysis_scores`, `users`)

[![Full analysis API response — fields stored across Firestore collections](images/api-analyze-and-get-outfit-analysis.png)](images/api-analyze-and-get-outfit-analysis.png)

**Firestore: one outfit document** (fields returned by `GET /api/getOutfitAnalysis`)

[![Gemini raw JSON before ADK saves to Firestore](images/gemini-json-before-adk.png)](images/gemini-json-before-adk.png)

**Backend Storage: photo and voice paths** (`outfits/{outfitId}/photos/front.*` and `outfits/{outfitId}/audio/voice-note.*`)

[![Photo and voice note in the backend Gemini payload](images/gemini-payload-photo-voice.png)](images/gemini-payload-photo-voice.png)

</details>
<details name="demo">
<summary><b>5. How the app uses the Google Gemini API (photo and audio)</b></summary>

The frontend never calls Gemini directly. It uploads the photo and voice note to Firebase Storage, then asks the backend to analyze them. The backend sends **both the photo and the audio** to Gemini, saves the result in Firestore, and returns an `outfitId`.

**Call 1: the app asks for an analysis.** `POST /api/analyze` with the photo link, the voice note link and the outfit details.

```json
{
  "image": "https://firebasestorage.googleapis.com/.../photo.jpg",
  "audio": "https://firebasestorage.googleapis.com/.../voice.webm",
  "outfitName": "Interview look",
  "occasion": "Work",
  "category": "Formal"
}
```

The backend answers with the id of the saved result:

```json
{ "status": "success", "outfitId": "ed676136-32b4-4d0b-8488-10065ce8c318" }
```

**Gemini's raw JSON (before ADK validation)**

[![Gemini outfit analysis JSON returned from generateContent](images/gemini-json-before-adk.png)](images/gemini-json-before-adk.png)

**What the client gets back from the API**

[![POST /api/analyze immediate response and GET /api/getOutfitAnalysis full analysis](images/api-analyze-and-get-outfit-analysis.png)](images/api-analyze-and-get-outfit-analysis.png)

**Call 2: the app loads the result.** `GET /api/getOutfitAnalysis?userId=…&outfitId=…` returns Gemini's scores (color harmony, style matching, balance and layering, accessories), the overall score and the feedback.

**Call 3: style tips.** `GET /api/outfits/{outfitId}/style-tips` returns the best occasion and the style tips shown on the Tips page.

[![GET /api/outfits/:id/style-tips — Gemini style tips response](images/api-style-tips-response.png)](images/api-style-tips-response.png)

**Backend code that calls Gemini with the photo and audio**

[![Gemini generateContent — SDK call and how the photo is sent as inline base64](images/gemini-api-calls.png)](images/gemini-api-calls.png)

[![Gemini request payload with photo and voice note](images/gemini-payload-photo-voice.png)](images/gemini-payload-photo-voice.png)

</details>
<details name="demo">
<summary><b>6. ADK use and deployment of the agents</b></summary>

FitCheck uses two Google ADK agents:

- **AestheticAnalyzer** analyzes each outfit when it is uploaded.
- **StyleMentor** writes the style tips and recommendations.

**Agent code**

The **FeedbackTransformAgent** runs on Gemini's raw output to validate and normalize the JSON before it is saved.

[![ADK InMemoryRunner calling FeedbackTransformAgent on Gemini output](images/adk-feedback-transform-runner.png)](images/adk-feedback-transform-runner.png)

[![FeedbackTransformAgent class and passing ADK validation tests](images/adk-feedback-transform-agent.png)](images/adk-feedback-transform-agent.png)

**Deployed on Google Cloud Run**

The FitCheck backend runs on **Cloud Run** in `us-central1`, with Gemini, Firebase, and CORS settings wired through environment variables.

[![FitCheck backend deployed on Cloud Run — image, resources, and environment variables](images/cloud-run-backend-deployed.png)](images/cloud-run-backend-deployed.png)

[![fitcheck-api live on Cloud Run — service URL and observability metrics](images/cloud-run-fitcheck-api-observability.png)](images/cloud-run-fitcheck-api-observability.png)

[![gcloud deploy verification and /api/health check](images/cloud-run-deploy-health-check.png)](images/cloud-run-deploy-health-check.png)

</details>
