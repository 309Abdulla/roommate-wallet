# RoomMate Wallet V5.1 — Design iteration and verification

## Baseline and issue tracker
V5 manual user testing stopped after 29 tests: 27 passed, test 16 partially passed (full suggested repayment exists, custom repayment unavailable), and test 29 failed (profile changes disappear after refreshing). Test 30 and later tests were not completed by the user. Prior manual results are user-reported, not independently verified. No changes were made to the user's actual browser or Firebase project.

| ID | Finding / proposed improvement | V5.1 implementation | Verification |
|---|---|---|---|
| BUG-01 | Partial repayment missing | Editable payment form, partial or full | Local browser check passed |
| IMP-01 | Custom repayment amounts | Amount with remaining balance preview | Local passed |
| IMP-02 | Overpayment | Positive amount and max outstanding validation | Local passed |
| IMP-03 | Date/method/notes | Date, cash/bank/other method, optional notes | Local form and method check passed |
| IMP-04 | History and undo | History metadata, reverse confirmation, local Undo | Local passed |
| IMP-05 | Work to Afford defaults | Saved 0, rate 100 illustrative | Local passed |
| IMP-06 | Savings-rate explanation | Plain-language explanation and example | Implemented |
| IMP-07 | Required field indication | Native validation plus highlighted invalid field | Local passed |
| BUG-02 | Profile changes vanish | Explicit profile save, per-profile theme, retain existing storage key | Isolated storage restoration passed; real browser reload needs retest |
| IMP-08 | Login landing | Login/register, Google, password recovery, demo mode | Login UI rendered; online auth unverified |
| IMP-09 | Private accounts | UID-private document, new blank account, separate demo | Code and rules supplied; live security tests pending |
| IMP-10 | Cloud sync | Revision-checked transactions and listeners | Integration unverified |
| IMP-11 | Group invitation | Owner invites by UID, joins via room code, remove access | Integration unverified |
| IMP-12 | Shared household | Expenses, repayments, tasks, shopping, budget and bills in shared doc | Integration unverified |
| IMP-13 | Google and password recovery | Firebase Auth calls | Provider configuration and live tests pending |
| IMP-14 | Profile picture | Local resize to JPEG, saved per profile, remove option | Local browser check passed |
| IMP-15 | Mobile install / hosting | Login mobile layout, manifest, updated cache, Hosting config and guide | Mobile layout passed; deployment and PWA install pending |

## New/updated use cases
UC42 — Partial repayment. Goal: record a payment smaller than the outstanding debt. Precondition: household selected, positive outstanding debt. Flow: select suggested repayment, enter amount/date/method/note, review remaining debt, save. Alternate: amount zero/over debt or future date is rejected. Postcondition: sender and receiver balances change by exactly the amount, total expenses unchanged.

UC43 — Reverse repayment. Goal: correct an accidental record. Flow: open repayment history, select Reverse and confirm. Postcondition: repayment is removed, balances recalculate. No bank operation occurs.

UC44 — Private sign-in. Goal: access personal wallet from a device. Flow: configure Firebase, register or sign in (email or Google), retrieve own account data, sign out. Alternate: authentication/network failure gives feedback; local demo remains accessible. User data is not mixed with guest data. Live testing required.

UC45 — Household invitation and sharing. Goal: allow another account to access a household ledger. Flow: owner publishes a local household, invites UID, shares room code; invitee joins. Alternate: unauthorized UID denied; owner removes access. Personal wallet stays private. Live testing required.

UC46 — Synchronize records. Goal: see changes on another device. Flow: authenticated member edits record; revision-checked transaction commits; listeners pull server state. Alternate: concurrent modification rejects stale edit, user retries. Network required.

UC47 — Edit profile and picture. Goal: personalize and persist preferences. Flow: name, language, theme, optional photo; save; revisit. Alternate: invalid name/file rejected. Photo resized locally. Retest real browser reload.

UC48 — Mobile installation. Goal: launch from home screen. Flow: deploy website to HTTPS, browser installation menu, open installed app. Alternate: unsupported browser gives help. Live device testing required.

## Design rationale and constraints
The partial payment form supports Nielsen's user control and freedom, error prevention and visibility of system status. Remaining debt updates immediately, and full payment remains one click. Profile save is explicit; required field highlighting supports recovery and reduced memory load. The login gate distinguishes demo and authenticated workflows. A two-layer data model separates private records from shared household records. Existing 26 navigation pages and V5 features are retained; not every old feature has been regression-tested after this change.

Cloud sync is a student prototype with whole-document revision checks, not a production accounting backend. Account permissions, authentication, deployment, PWA installation, image OCR, voice input, live AI and full cross-device integration still need testing. User's browser data was not accessible; V5.1 retains the original local storage key and can read old local data at the same origin. Profile persistence was checked using an isolated storage fixture reconstructed in a fresh document because browser policy blocked actual localhost navigation. The Firebase rules were authored but have not been tested in an emulator or live project. See FIREBASE_SETUP_V51.md for setup and acceptance tests. The original academic reports and competitor log are retained. The competitor direct cognitive walkthrough and team details are still pending.
