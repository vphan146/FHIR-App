# CareBridge

A patient-facing SMART on FHIR app for the family member who takes an older relative to appointments.

CareBridge brings one person's current medications, allergies, health conditions, immunizations and recent laboratory results into a single summary that can be shared with a clinic by QR code, and keeps recent visit notes private to the person doing the caring.

## Highlights

- One screen that answers "what is going on with my parent's health right now"
- Shareable summary through a QR code and SMART Health Link, built as an International Patient Summary bundle
- Private visit notes that are never included in the shared summary and never printed
- Plain language and large touch targets, so the older relative can read the summary without help
- Laboratory results only, so questionnaire answers and vital signs do not clutter the list

## Launch instructions

**First URL to open**

```
https://vphan146.github.io/CareBridge/
```

This is the app itself and it is the friendliest starting point. It shows a Sign in card with a Sign in button and an App status button. Click Sign in to begin.

You can also open `https://vphan146.github.io/CareBridge/launch.html` directly, which starts the same authorization without the extra click. Do not type `index.html` into a browser and expect a record on its own, because the app needs an authorization before it can read anything.

**Sandbox and launch mode**

- Sandbox: SMART Health IT R4 sandbox at `https://launch.smarthealthit.org`
- Launch mode: patient standalone. The launch page builds the sandbox address with launch type `3`, which makes the sandbox show a patient login.
- No separate launcher is needed. `launch.html` starts the flow itself.

**Configuration values**

There is nothing to enter by hand. The settings are already in the code and are public values only.

| Setting | Value |
| --- | --- |
| Client ID | `my_web_app` |
| Client secret | None. This is a public client and the sandbox does not require a secret. |
| Redirect URI | `https://vphan146.github.io/CareBridge/index.html`, set in the code as `index.html` |
| Scopes | `launch/patient openid fhirUser patient/Patient.read patient/AllergyIntolerance.read patient/Condition.read patient/MedicationRequest.read patient/Immunization.read patient/Observation.read patient/DocumentReference.read patient/Binary.read` |

All three files, `launch.html`, `index.html` and `health.html`, must sit in the same folder, because the redirect URI is relative.

**Steps, in order**

1. Open `https://vphan146.github.io/CareBridge/` in a current version of Chrome, Edge, Firefox or Safari.
2. Click `Sign in` on the card that reads "Sign in to build a summary".
3. The page reads "Starting patient sign-in" and then redirects to the SMART Launcher Patient Login page.
4. In the Patient dropdown, choose `Mr. Abdul Koepp`. The page states that any password is accepted, so no real credential is needed. If the password box is filled in for you, leave it as it is.
5. Click `Login`.
6. The Authorize App Launch page lists the read permissions the app is asking for, including Patient, AllergyIntolerance, Condition, MedicationRequest, Immunization, Observation, DocumentReference and Binary. Click `Approve`, not `Deny`.
7. You land back in CareBridge on the question "Whose record are you opening?".

**What a successful launch shows**

After step 7 the app shows two choices, `Myself` with the signed in patient's name, and `Family members`, marked 2 people you help.

Choose `Myself` and the summary should show the heading "Abdul Koepp's summary", the line "Records from launch.smarthealthit.org" with today's date, and these counts: Health conditions 1, Immunizations 11, Results 20. Medications shows 0, because both medication records for this patient are stopped and `Active only` is on.

At the time of writing the sandbox data for this patient is older than three months, so the Changed recently panel says "Nothing new recorded in this period", and the Visit notes tab says no notes were found because the sandbox does not share any. Both messages are correct behaviour, not a failure.

If a patient you choose shows zeros in every section, that patient has no data in the sandbox. Start again from the first URL and pick a different patient.

Choose `Family members` and then `Mary Smith` to see a sample record, which is built into the app rather than read from the sandbox and is labelled as sample data on screen.

Optional: on the sign-in card, click `App status` to confirm the files are being served. It shows a Running status and reads no health information, and its Back to CareBridge link returns you to the app. The same page is at `https://vphan146.github.io/CareBridge/health.html` if you prefer to go straight to it.

## Requirement 1: Working app and clear purpose

**Purpose.** CareBridge is mainly for the appointment. When a family member takes an older relative to a clinic, they should not have to retell the same medications, allergies, health conditions, immunizations and recent laboratory results from memory. CareBridge puts that information on one screen, so it can be shown to clinic staff, or shared by QR code, instead of being repeated.

The same summary covers the visit the helper cannot attend. The relative signs in to their own record, opens Myself, and shows the health summary when someone asks for it. The screen is built so this still works with limited English: large text, plain words, one clear control per choice, and the summary is the first thing on the page.

Recent visit notes are the private side, kept for the helper. They are somewhere to read what happened at an appointment the helper could not go to, to check something the relative reported about what the doctor said, and to keep the record of a visit in the same place as the health summary. Notes never appear in the shared summary.

**Intended user.** One main user, the family member or friend who helps with bookings, translation and getting to appointments. They are comfortable in English and with a phone, they sign in, they prepare the summary before a visit, and they read the notes after it.

The relative uses the app too, but only for one thing: showing the summary at an appointment the helper cannot attend. They are usually older and may have limited English, which is why the page uses large text, plain wording and one clear control per choice. The remaining gap is language, because the labels are in English even when the reader is more comfortable in another language.

**Changes from the starter app.** The starter was a single patient summary page titled "My summary". It read the same core resources but showed one plain line per item, for example a medication name with no status, dosage or date, and a result as a name with a value and unit. CareBridge keeps that retrieval core, adds detail and structure, and adds one thing the starter did not have at all: private visit notes.

- Adds a Visit notes tab. The starter had no visit notes. Its launch request asked only for Patient, AllergyIntolerance, Condition, MedicationRequest, Immunization and Observation, so it never received `DocumentReference` or `Binary`. CareBridge asks for both, lists the notes newest first, opens the attached document, and shows it as a PDF, a sandboxed HTML page or plain text
- Each item carries the detail a clinic asks about: medication status, dosage and prescribed date, condition status, allergy severity and reaction, result value with unit and date, and immunization date
- Every section heading shows a count, and the empty message changes with the active filter
- Results are limited to laboratory observations and sorted newest first, where the starter listed every observation it found
- Adds a chooser, so the signed in user can open their own record or a family member's record, one person at a time
- Adds an `Active only` filter, and a Changed recently panel with an on or off switch that reports what was recorded in the last three months
- Labels the shareable and the private parts of the screen, and keeps visit notes out of both the health link and printing
- Rewrites the layout for older readers, with 18px base text, 44px touch targets, visible focus rings, reduced motion support and print styles
- Renames the starter's Health check page to App status and rewrites its content

## Requirement 2: FHIR data retrieval and use

Requests are made with the fhir-client library against the signed in patient's server. Every request is scoped to the patient in the authorization, either through the patient context or an explicit `patient` search parameter.

| Resource | Request | How the app uses it |
| --- | --- | --- |
| `Patient` | `client.patient.read()`, which is `GET [base]/Patient/[id]` | Name in the page heading, plus gender, date of birth and age |
| `Condition` | `GET [base]/Condition?patient=[id]&_count=20` | Health conditions card |
| `AllergyIntolerance` | `GET [base]/AllergyIntolerance?patient=[id]&_count=20` | Allergies card, tinted so it stands out, because an allergy check comes first in a clinical review |
| `MedicationRequest` | `GET [base]/MedicationRequest?patient=[id]&_count=20` | Medications card, with dosage and prescribed date |
| `Immunization` | `GET [base]/Immunization?patient=[id]&_count=20` | Immunizations card |
| `Observation` | `GET [base]/Observation?patient=[id]&_count=20&category=laboratory` | Results card, laboratory observations only |
| `DocumentReference` | `GET [base]/DocumentReference?patient=[id]&_count=20` | Visit notes list, newest first |
| `Binary` | `GET [base]/Binary/[id]`, followed from the document reference | The note body, when the attachment is a reference rather than inline data |

**Relationships and how the data is used.**

- All clinical resources are linked to the patient by the `patient` search parameter or by the patient context in the token.
- A `DocumentReference` links to its content through `content[].attachment`. The app reads `attachment.data` when the content is inline, and follows `attachment.url` to a `Binary` when it is not. A PDF renders in a frame, HTML renders in a sandboxed frame, and anything else is decoded and shown as text.
- The sandbox does not implement `Patient/$summary`, so the app assembles the summary sections itself from the seven requests above.
- For sharing, the app builds a FHIR `Bundle` of type `document` that contains a `Composition` for an International Patient Summary. The composition has sections for problems, allergies, medications, immunizations and results, each with LOINC codes, and each section references the resources in the same bundle. The bundle is encrypted and hosted, and the QR code carries the link to it.
- Dates already present on the resources drive the Changed recently panel, so no extra queries are sent for it. Results are sorted newest first so an older result never pushes a recent one down the list.

## Requirement 3: SMART workflow and settings

**Workflow.** The app uses the patient standalone launch. `launch.html` calls `FHIR.oauth2.authorize()` with the sandbox as the issuer and `launch/patient` in the scope. The sandbox asks the patient to sign in, then asks whether to authorize the app, then redirects back to `index.html` with an authorization code. `index.html` calls `FHIR.oauth2.ready()`, which exchanges the code for a token, and then runs the searches.

**Consent and access to a relative's record.** The app only ever shows a record that the person it belongs to has agreed to share. Consent arrives through the authorization step: the patient signs in, sees exactly which read permissions are being requested, and approves or denies them, and no data is read before that approval. The same model is what lets a family member help. Once a relative has given consent, their record is available to the person caring for them, and that is the access CareBridge is built around. In a real deployment that consent is carried as proxy access authorised by the relative, usually arranged through their clinic, and the relative can withdraw it.

In this demonstration the sandbox grants consent for the signed in patient only, so the family members in the list are sample records, marked as sample data on screen, and consent for a relative is represented rather than performed.

**Settings.**

- Client ID `my_web_app`, a public client with no secret
- Redirect URI `index.html`, which fhir-client resolves to a full URL in the same folder as the launch page
- The sandbox address is built in `launch.html` from a launch options array with launch type `3`, which is patient standalone

**Library.** The app uses fhir-client 3.0.1 from jsDelivr for authorization and for FHIR requests. The authorization used PKCE with `S256` when tested. The token is kept in `sessionStorage` by the library, and Sign out clears `sessionStorage` and returns to the start.

**Authorization failures.** If the app is opened without a completed authorization, no error is shown, because a first visit is not a failure. If the return from the sandbox contains an error or a code that cannot be exchanged, the error is displayed on the page.

## Requirement 4: Accurate and understandable information

**How information is presented.**

- The screen is split into a Shared summary tab and a Visit notes tab. The notes tab carries a PRIVATE label, and the share card sits only in the shared tab, so it is visible which information leaves the app.
- Every card shows a count next to its heading, so a reader knows whether a section is empty without scrolling.
- Items carry their date in plain form, such as "Prescribed Oct 16, 2018", rather than a raw timestamp.
- An `Active only` checkbox groups stopped medications and resolved conditions out of the default view. Unticking it shows everything, and the empty state text changes to match the current filter, for example "No active medications" against "None recorded".
- The Changed recently panel has a single on or off switch and a fixed three month window, and it states the exact cutoff date it used. The switch stays on screen when the panel is off, so turning the panel off never hides the control.
- The page states where the data came from and when it was loaded, using the server host and the load time.

**How missing data is handled.**

- Empty sections say so in words, not with a blank area or a zero alone.
- Missing patient details fall back to labels such as "Gender not recorded" or "Name not recorded" instead of printing nothing.
- If an individual search fails, that section returns empty and the rest of the summary still renders, so one unsupported query does not blank the page.
- A note that cannot be opened shows a message naming the reason instead of an empty panel.
- Sample family records are labelled twice, in the source line and in a notice on the record itself, so a demo record is never mistaken for a real one.

**Limits the app communicates or works within.**

- Results are limited to observations tagged with the `laboratory` category. The category filter is sent to the server and applied again in the browser, because a server may ignore it. An observation with no category at all is kept, so an untagged result is not hidden silently. This means the accuracy of the Results card depends on how the source system tags its observations.
- The Changed recently panel uses only dates already on the resources. A stopped medication carries no stop date in this data, so it cannot be placed honestly in a time window and is left out rather than guessed.
- A visit is not reliably timestamped, so the panel is a fixed three month window rather than a true "since your last visit".
- Older laboratory results are shown, not hidden, because an old value can be a baseline a clinician wants to compare against. Results are sorted so the newest appears first.
- The sandbox may share no visit notes at all. The notes tab says so when that happens, rather than implying the person has no visit history.

## Requirement 5: Responsible development

**Synthetic data.** All testing and demonstration uses the SMART Health IT R4 sandbox, which serves synthetic patients. No real patient information is stored in the repository or entered anywhere in the app. The family members in the app, Mary Smith and Robert Smith, are invented sample records built into the code, marked as sample data on screen.

**Secret protection.**

- The client is public and the client ID `my_web_app` is not a secret. No client secret, token or key is written into any file.
- Access tokens are held by fhir-client in `sessionStorage` for the session only, and Sign out clears that storage.
- The app makes no requests to analytics, advertising or tracking services. The only outside calls are the CDNs that serve fhir-client, the QR library and the encryption library, and the SMART Health Link demo API used when someone chooses to create a share link.
- The QR share encrypts the summary in the browser before upload, and the key travels in the link or QR code rather than to the hosting service.

**Implementation limitations.**

- One authorization returns one patient. A relative's record depends on that relative's consent, as described under Requirement 3, so the family members in this demonstration are sample records rather than server data.
- There is no write access and no write-back to any clinical system. The app reads and presents.
- The share link uses a public demo hosting service for SMART Health Links. It is suitable for a course demonstration, not for real patient information, which would need a service with a data agreement in place.
- Nothing is saved between sessions. Reloading or signing out clears the summary, and nothing is available offline.
- The app is a demonstration and not a medical device. It does not check doses, interactions or contraindications, and it does not replace the record held by the clinic.

## Requirement 6: Kill the Clipboard

This requirement applies, and CareBridge supports it in a limited way.

Kill the Clipboard is the CMS initiative to let people reuse health information they already have instead of writing it out again on a clipboard at each new clinic. CareBridge follows that idea from the patient side. The family member opens the summary before or during a visit, and the clinic can scan the QR code to receive an International Patient Summary bundle with the current medications, allergies, conditions, immunizations and results, rather than asking the family member to list them from memory.

The limit is worth stating plainly. The receiving side here is a public SMART Health Link viewer, not a clinic system, so the app demonstrates the handoff rather than completing an integration with an electronic health record. Visit notes are deliberately excluded from the share, because they belong to the family member's own record of what happened, not to the clinic handoff. The app also does not write anything back into the clinic's record.

## Files

| File | Purpose |
| --- | --- |
| `launch.html` | Starts patient standalone authorization against the SMART sandbox |
| `index.html` | The app: chooser, shared summary, visit notes, health link and QR |
| `health.html` | Static status page that confirms the files are being served |

## Standards used

[SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html) · [FHIR R4](https://hl7.org/fhir/R4/) · [International Patient Summary](https://hl7.org/fhir/uv/ips/) · [SMART Health Links](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html) · [CMS Kill the Clipboard guide](https://www.cms.gov/initiatives/health-technology-ecosystem/overview/health-tech-ecosystem-categories/provider-kill-clipboard-guide)

Four of these are used directly. SMART App Launch sets the sign-in and authorization flow, FHIR R4 defines the resource requests and the fields shown, the International Patient Summary defines the shape of the shared bundle, and SMART Health Links defines the QR handoff. The CMS guide is the programme behind Requirement 6. CareBridge is a course project and is not part of that programme or approved by CMS.

## Tested

The launch steps above were run end to end against the SMART Health IT R4 sandbox, including patient login, authorization approval, the redirect back to `index.html`, and rendering of live sandbox data. The same steps and the same counts were also confirmed on the public deployment at `https://vphan146.github.io/CareBridge/` with the patient named in the launch section.
