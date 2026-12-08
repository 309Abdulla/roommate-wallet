# RoomMate Wallet V5 — implementation and academic addendum

Course: Interaction Design (INFOA5v), winter semester 2026/27. Fictional company: RoomMate Solutions s.r.o. V5 extends rather than replaces the earlier prototype. The 15 V3 pages and V4 floating chat remain; 11 new pages make 26. The original product statement, personas, competitor analysis, two GUI alternatives, wireframes, task flows and reports are retained. Earlier competitor findings were based on documentation, not direct app tests.

## Additional use cases (UC26–UC41)
| ID | User goal | Main scenario | Expected outcome |
|---|---|---|---|
| UC26 | Create savings goal | Goals → New goal → enter target and initial savings → Save → Add savings | Progress updates; invalid or excess contributions rejected; no cash moved |
| UC27 | Review notifications | Notifications → inspect due bills/tasks and budget warnings → Dismiss | Alert disappears; Restore alerts resets dismissals |
| UC28 | Check financial calendar | Calendar → select month → inspect scheduled entries | Relevant due dates displayed; no automatic payment |
| UC29 | Assign a household task | Tasks → New task → choose member and due date → Save → Done | Task recorded and completed in active household |
| UC30 | Manage shopping | Shopping list → Add item → enter quantity → Bought | Item marked bought; Undo toggles back |
| UC31 | Estimate loan payment | Loan calculator → enter principal, annual rate and months | Fixed rate monthly payment, interest and total; excludes fees |
| UC32 | Generate monthly PDF | PDF reports → choose month → Print / Save PDF | Browser print dialog shows separate personal/shared records |
| UC33 | Change interface language | Profile → select English/Czech/Bangla → Save profile | Navigation and key UI labels change; some detailed/legacy text remains English |
| UC34 | Update profile | Profile → edit display name → Save | Local profile updated; initial avatar changes |
| UC35 | Ask real AI | Cloud & AI → enable online mode → Wallet Chat → ask → confirm | Server forwards question; optional summary only with consent; error if unavailable |
| UC36 | Extract receipt | Receipt scanner → choose image → Scan image → review extracted text/total → confirm expense | Verified-by-user amount recorded as personal expense; manual paste fallback |
| UC37 | Register/login | Cloud & AI → connect configured Firebase → email/password → Register or Sign in | Firebase authenticates user; errors surfaced |
| UC38 | Back up data | Sign in → Save cloud backup → confirm; later Restore → confirm | Private user document saved/restored; not automatic synchronization |
| UC39 | Real-time household chat | Owner creates room and adds member UID → invited member joins room ID → send chat | Firestore listener displays latest 100 messages to members |
| UC40 | Install and dictate | Profile → Install app (if browser supports); microphone button → consent → speak | PWA installed via browser; text dictated and reviewed before submit |
| UC41 | View achievements | Achievements → inspect locked/unlocked badges | Status derived from local actions; demo entries count |

## Interaction design rationale
Visibility: alerts, receipt processing status, online/offline labels. Match with real world: calendar, familiar bill and shopping terms. Control and freedom: reversible list actions, confirmation before restore, expense recording and AI requests. Consistency: original sidebar and controls. Error prevention: positive amounts and contribution limits; validated loan duration. Recognition rather than recall: visual calendar and visible module labels. Efficiency: dashboard shortcuts and voice input. Minimalism: separate pages instead of putting every option on one screen. Error recovery: manual receipt text/amount and offline chatbot alternatives. Help: setup instructions and inline explanations. These are design intentions, not a measured heuristic compliance score.

## Setup: Firebase Authentication and cloud chat
1. Create a Firebase project (https://console.firebase.google.com/). Add a web app and copy its web configuration JSON, not a service-account key.
2. In Authentication, enable Email/Password; add localhost and your deployed domain to authorized domains as appropriate. Create Cloud Firestore in production mode. Deploy `firestore.rules` using the Firebase console Rules tab or Firebase CLI (`firebase deploy --only firestore:rules --project YOUR_PROJECT_ID`). Do not use open/test rules. Verify rules with two accounts in the emulator or your own test project before use.
3. Run `node server.mjs` and open http://localhost:8787, or deploy the website folder through Firebase Hosting (HTTPS). In Cloud & AI setup paste config JSON, Connect Firebase, then Register/Sign in. Reconnect after reload to initialize SDK. For account recovery or verification, use Firebase console/admin workflows; these are not built into this prototype.
4. Save cloud backup only after consent; Restore replaces local records. The private document is scoped to the authenticated UID. Local demo data remains on the browser regardless of account; do not share the browser with real private records. Cloud backup is manual, not a multi-user shared ledger.
5. Create room, note room ID and owner UID. Second user signs in and copies their own UID. Owner enters room ID and invited UID, selects Add member. Second user enters room ID and Join room. Both use Wallet Chat → Household chat. Messages are persisted, not end-to-end encrypted. Only invited users may read/write through supplied rules. No production security review, identity verification or abuse moderation has been performed. Display names are user supplied. Use fictional data only for demonstration.

## Setup: real AI assistant
1. Create an OpenAI API key using your own API account and enable billing if needed. A ChatGPT subscription does not automatically provide API credits. Configure a model available to your API project; default gpt-4.1-mini is configurable.
2. macOS/Linux terminal: `export OPENAI_API_KEY='YOUR_KEY'` (use a private shell; avoid committing secrets); then `node server.mjs`. PowerShell: `$env:OPENAI_API_KEY='YOUR_KEY'`; then `node server.mjs`. Optionally set OPENAI_MODEL. Never send your key in chat or put it in website source.
3. Open http://localhost:8787. Cloud & AI setup → Enable online AI mode → optionally Include summarized wallet totals → Save AI settings. Wallet Chat asks for consent before sending a question. Only the current question and optional totals are sent, not entire ledger. Disable online mode to return to the offline rule-based assistant. The included proxy is local-only, not a production deployment; any public API needs authentication, quotas, monitoring, privacy controls and server-side secret management. Firebase Hosting by itself does not host this Node proxy.

## Receipt, voice and PWA
Receipt scanner loads Tesseract.js 5.1.1 and English/Czech model files over the internet and runs recognition in the browser. Confirm every suggested amount; manual text paste and manual amount are alternatives. Voice uses the browser speech recognition API and may transmit audio to the browser provider. It requires permission and a supported browser; unsupported browsers use typing. PWA installation uses the browser's Install or Add to Home Screen menu on localhost or HTTPS. Service worker is for static app assets; AI, Firebase and initial OCR dependencies require connectivity. Installation and microphone behavior depend on device/browser.

## Test evidence and remaining work
Browser check used Chromium with HTML injected via set_content because direct local navigation was blocked. All 26 pages rendered without page errors. Tested savings goal creation and contribution (1,500/10,000 = 15%), tasks and shopping state toggles, zero/nonzero interest loan math, receipt text parsing and confirmed recording (125.50 CZK), monthly report PDF generation, Bangla/English selection, offline chat, narrow viewport overflow. HTTP server returned 503 without configured AI key. No live OpenAI, Firebase Auth/Firestore, real OCR image, speech, PWA installation, service worker offline reload or persistent local storage reload verified. Czech translation and new notifications/achievement flows need fuller interactive testing. Existing browser checks are retained, but do not imply every V5 regression was retested. Direct competitor walkthrough still pending. Test with fictional records; no real financial transactions occur.

References for technical setup: Firebase Auth https://firebase.google.com/docs/auth/web/start ; Firestore rules https://firebase.google.com/docs/firestore/security/get-started ; Tesseract.js https://github.com/naptha/tesseract.js ; OpenAI Responses API https://platform.openai.com/docs/api-reference/responses . Course references: Moodle milestones, Interaction design Lesson 2 – Usability testing and Lesson 3 – Lo-Fi/Hi-Fi prototyping, Semester work example. Retain the earlier documentation for the complete academic process.
