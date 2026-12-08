# V5.1 — Set up accounts, household sharing and phone access

## 1. Firebase project
- Create a project at https://console.firebase.google.com/ and add a Web app. Enable Authentication > Sign-in method > Email/Password; enable Google if desired. Set the required authorized domains for your development and hosted URLs (Google popup sign-in needs an authorized domain). Password recovery uses Firebase's reset email.
- Create a Cloud Firestore database. Do not use open/test rules for real data. Copy your Web app configuration into `website/firebase-config.js`, replacing `null` with the web configuration object. This is the public client config, not an admin credential. The local sign-in page also accepts JSON in Firebase setup; hosted configuration takes precedence.
- Install the Firebase CLI as described in https://firebase.google.com/docs/cli. From the extracted project root run `firebase login`, then select your project with `firebase use --add` (or use `--project YOUR_PROJECT_ID` on deploy). Check the project ID carefully. Deploy `firestore.rules` using `firebase deploy --only firestore:rules --project YOUR_PROJECT_ID`. For a new project, use this application's rules; if the project serves other apps, merge and review rules rather than overwriting them.
- Create a Hosting site in the Firebase console if the project has no default site. Deploy `firebase deploy --only hosting --project YOUR_PROJECT_ID` after checking the project and site configuration. The included `firebase.json` publishes only `website/`, not the source documentation or Node server. If prompted to choose a site, follow Firebase's site selection instructions.
- Open the actual HTTPS URL printed by Firebase CLI. Sign in/create account from the new landing page. In the account screen, a fresh online account starts empty; local demo is separate. If you want to copy your local demo, use the explicit Import local demo into empty account option on the same origin. It will not overwrite a nonempty account. For moving V5 data from another browser origin, copy the backup deliberately; no cross-origin auto-migration.

## 2. Connect two roommates
1. Each person registers a separate email account and opens Account & sync to see their own account UID.
2. The owner chooses a private household, adds the intended ledger member names, and publishes it using Publish selected household. A separate shared copy is created; the original local/private household is retained. Use the new shared copy for collaboration to avoid double entry.
3. Owner selects the cloud household, enters the other person's UID, clicks Invite account and shares the room code. To remove an account, enter its UID and click Remove access. Owner cannot remove their own access.
4. Invited member signs in on their phone and uses Join invited household with that code (invited groups also appear in the household selector). Code alone does not grant access. All invited accounts can view and edit that group's shared ledger, tasks, shopping list, recurring bills, budget and repayments. Ledger names are manually managed labels, not verified legal identities.
5. Choose the shared household and open Wallet Chat > Household chat. Messages are sent to its Firestore room. Personal transactions, goals and profile are separate in `wallets51/{uid}`. Shared household data is in `rooms51/{room}`, and its messages in `rooms51/{room}/messages/{id}`. The V5 collections are read-only under the new rules; existing cloud backups/chat are not automatically migrated.
6. Cloud writes use revision-checked Firestore transactions. If another device edits the same document, the stale write is rejected and the latest data is pulled; retry the edit. The prototype syncs whole ledger documents, not individual records. Account mode needs internet and does not support offline conflict merging; keep guest mode for offline use. The owner/invited members can modify all household ledger records; this is not a tamper-proof accounting system. Firebase rules limit access by account UID; they do not enforce every financial invariant in the JSON payload. Test adversarial access before real use.

## 3. Install on phone
- Android Chrome: open the hosted HTTPS URL, open the menu, choose Install app or Add to Home screen if shown.
- iPhone Safari: open the HTTPS URL, Share > Add to Home Screen. Browser version and device settings affect availability.
- The included manifest, icons and versioned service worker cache the application shell. They do not cache private Firebase account data for offline use. Installation, service worker caching, and cross-device behavior require real-device testing. Guest app may be used over local Wi-Fi with Live Server; a LAN HTTP address generally does not qualify as a secure PWA context.

## 4. Real AI, receipt OCR, voice and privacy
- The existing offline assistant works locally. Real AI needs `OPENAI_API_KEY` set in the terminal running `node server.mjs`; never put the secret in client JS. The server is loopback-only and not deployed by Firebase Hosting. A separately authenticated, rate-limited HTTPS API is required for hosted AI; not provided or deployed. Static hosting users should leave online AI disabled.
- Receipt OCR uses external engine assets and needs network for first load. Verify extracted amounts manually. Speech recognition needs browser support and consent. The in-app notifications are not background push notifications. The three-language interface still has some untranslated legacy text. Profile avatar is resized on the client.
- Do not use real private financial data before access-control tests pass. Local demo data is browser storage, not encrypted. Sign out on shared devices. Firebase/Auth state may persist across browser restarts; cloud wallet records are fetched after authentication. Revoked users can retain copies of previously viewed information. No bank integrations, real transfers or guarantees of financial accuracy.

## 5. Required acceptance tests after configuration
| Test | Expected outcome |
|---|---|
| New account A and B | A and B start with separate empty personal wallets |
| A adds income | B cannot read A's private document; A sees it on phone after login |
| A signs out / B signs in on same browser | No A records or assistant history visible |
| Invite and join | B accesses only the room to which the owner added B's UID |
| Nonmember C tries room code and direct document reads/writes | Firestore denies read/write |
| B edits shared expense/task/list | A sees the update after listener sync |
| A and B edit concurrently | Stale revision rejected; no silent overwrite |
| Owner removes B | Subsequent B read/write denied; B's current UI updates |
| A and B send messages | Both see messages in the correct room; no cross-room messages |
| Profile name/language/theme/avatar | Saved per account, restored on another device |
| Phone install and offline guest launch | PWA installation and offline shell work on supported device |

Useful official references: https://firebase.google.com/docs/auth/web/start ; https://firebase.google.com/docs/auth/web/google-signin ; https://firebase.google.com/docs/auth/web/manage-users ; https://firebase.google.com/docs/firestore/manage-data/transactions ; https://firebase.google.com/docs/hosting/quickstart ; https://firebase.google.com/docs/rules/manage-deploy .
