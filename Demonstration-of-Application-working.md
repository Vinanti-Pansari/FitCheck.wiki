Each screenshot shows the live app at [https://fitcheck-frontend-35306326556.us-west1.run.app](https://fitcheck-frontend-35306326556.us-west1.run.app).

_Click a section to expand it. Click any screenshot to open it full size._

<details name="demo">
<summary><b>1. Results for each team member</b></summary>

Each team member signed in with their own account and uploaded their own outfits. Each user sees only their own outfits, scores and Style Journey.

**Vinanti Pansari**

| Home dashboard: 28 outfits, average score 78/100, Style Journey and top looks | Style Analysis: "Trench coat white crop top", score 78 |
|---|---|
| [![Vinanti's Home dashboard](images/demo-vinanti-home.png)](images/demo-vinanti-home.png) | [![Vinanti's Style Analysis result](images/demo-vinanti-style-analysis.png)](images/demo-vinanti-style-analysis.png) |

**Prachee Patil**

| Home dashboard: 5 outfits, average score 76/100, Style Journey | Style Analysis: "Pink denim jacket striped top" (Traveling outfit), score 85 |
|---|---|
| [![Prachee's Home dashboard](images/demo-prachee-home.png)](images/demo-prachee-home.png) | [![Prachee's Style Analysis result](images/demo-prachee-style-analysis.png)](images/demo-prachee-style-analysis.png) |

**Varsha Vinod**

| Home dashboard: 1 outfit, average score 85/100, Style Journey | Style Analysis: "Navy sheer top and jeans" (Party), score 85 |
|---|---|
| [![Varsha's Home dashboard](images/demo-varsha-home.png)](images/demo-varsha-home.png) | [![Varsha's Style Analysis result](images/demo-varsha-style-analysis.png)](images/demo-varsha-style-analysis.png) |

</details>
<details name="demo">
<summary><b>2. Adding a new image to Google Photos changes the output</b></summary>

FitCheck reads photos from the user's **Google Photos** account through the Google Photos Picker. Adding a new photo there and analyzing it in FitCheck updates the user's results.

**Step 1: Before.** A new account with no outfits yet: 0 outfits, no average score and an empty Style Journey.

[![Home dashboard before any outfit](images/demo-gp-1-home-before.png)](images/demo-gp-1-home-before.png)

**Step 2: Choose Google Photos.** Upload Outfit → Choose a photo → **From Google Photos**.

[![Add a photo: From this device or From Google Photos](images/demo-gp-2-choose-google-photos.png)](images/demo-gp-2-choose-google-photos.png)

**Step 3: Pick the new photo.** The Google Photos Picker shows the photo just added to the user's Google Photos account (under "Today"), and it is selected.

[![Google Photos Picker with the new photo selected](images/demo-gp-3-google-photos-picker.png)](images/demo-gp-3-google-photos-picker.png)

**Step 4: The photo is loaded in FitCheck.**

[![The selected photo in the Upload Outfit step](images/demo-gp-4-photo-selected.png)](images/demo-gp-4-photo-selected.png)

**Step 5: The new result.** Gemini scores the new outfit ("Camel coat white shirt skirt", score 95) with strengths, next direction and detailed scores.

[![Style Analysis for the new outfit, score 95](images/demo-gp-5-analysis-result.png)](images/demo-gp-5-analysis-result.png)

**Step 6: After.** The Home dashboard has changed: 2 outfits uploaded, average score 94/100, the Average Analysis is filled in, and the new looks appear under "Your looks for six weeks".

| Before | After |
|---|---|
| [![Home before](images/demo-gp-1-home-before.png)](images/demo-gp-1-home-before.png) | [![Home after: 2 outfits, 94/100](images/demo-gp-6-home-after.png)](images/demo-gp-6-home-after.png) |

</details>
<details name="demo">
<summary><b>3. How audio is gathered, and how it changes the output</b></summary>

On step 2 of Upload Outfit, the user either **records a voice note** in the browser (up to 2 minutes, using the microphone) or **uploads an audio file** (MP3, WAV or M4A, up to 25 MB). The audio is saved to Firebase Storage, and its link is sent with the photo for analysis, so Gemini can use what the user says in its feedback.

**Gathering audio**

| Step 2 of Upload Outfit: record a voice note or upload an audio file | The voice note is recorded and ready ("Voice Note Ready"), with playback |
|---|---|
| [![Voice note step before recording](images/demo-audio-1-voice-step.png)](images/demo-audio-1-voice-step.png) | [![Voice note ready](images/demo-audio-2-voice-note-ready.png)](images/demo-audio-2-voice-note-ready.png) |

**Step 3: outfit details.** The outfit name, occasion (Work) and style (Casual) are added, then **Analyze outfit**.

[![Outfit details step](images/demo-audio-3-details.png)](images/demo-audio-3-details.png)

**How the voice note changes the output: the same photo, analyzed twice**

| Without a voice note: "Camel coat white shirt skirt", score 95 | With a voice note: "Camel Coat White Shirt Plaid Skirt", score 90 |
|---|---|
| [![Analysis without a voice note](images/demo-gp-5-analysis-result.png)](images/demo-gp-5-analysis-result.png) | [![Analysis with a voice note](images/demo-audio-4-analysis-with-voice.png)](images/demo-audio-4-analysis-with-voice.png) |

With the voice note, Gemini changes the title, the score (95 → 90) and the feedback, because it uses what the user said about the occasion as well as the photo.

</details>
<details name="demo">
<summary><b>4. Data stored in the "Google Database"</b></summary>

Outfits and their results are stored in **Firestore**. The photo and voice files are stored in **Firebase Storage**, and Firestore keeps their links. See the ["Google Database"](Google-Database) page for the full structure.

**Firestore: collections**

Backend collections in project `fitcheck-685be`: `users`, `fitcheck_outfit_details`, `fitcheck_outfit_media`, `fitcheck_outfit_analysis`, `fitcheck_outfit_analysis_scores`. The response below merges the linked documents for one outfit after analysis.

[![Collections merged — outfit, media, analysis, and scores from GET /api/getOutfitAnalysis](images/api-analyze-and-get-outfit-analysis.png)](images/api-analyze-and-get-outfit-analysis.png)

**Firestore: one outfit document**

One completed outfit spans several documents. Example: analysis feedback and sub-scores (as stored in `fitcheck_outfit_analysis` and `fitcheck_outfit_analysis_scores`) — raw JSON from Gemini before ADK validation:

[![One analysis document — fields saved to Firestore after ADK validates](images/gemini-json-before-adk.png)](images/gemini-json-before-adk.png)

**Firebase Storage: an outfit's files**

The **frontend** uploads drafts to `outfits/{userId}/{draftId}/photo.*` and `voice.*`. The **backend** copies files into `outfits/{outfitId}/photos/front.*` and `outfits/{outfitId}/audio/voice-note.*`, and stores the paths on `fitcheck_outfit_media`. Below: photo and voice URLs sent from Storage into the Gemini request.

[![Photo and voice files from Storage used in analysis](images/gemini-payload-photo-voice.png)](images/gemini-payload-photo-voice.png)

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
