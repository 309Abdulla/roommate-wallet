# V4 chat additions

UC23 — Ask finance assistant: open Wallet Chat, choose a quick question or type a supported query, receive a read-only answer based on current wallet data. Open a relevant page using the answer shortcut. Unsupported queries receive a clear fallback.

UC24 — Household messages: switch to Household chat, choose a demo sender, type a message and send. Messages are stored with the selected household using existing local storage logic; there is no remote delivery or authentication.

UC25 — Clear conversation: assistant history clears immediately; household message deletion requires confirmation.

Design rationale: visible system status (offline labels), recognition over recall (quick questions), user control (close, clear and page shortcuts), responsive layout. Assistant rules are deterministic; no generative AI. Chat reads the current calendar month. Assistant session history is temporary. Direct competitor testing remains pending. Earlier report files are retained and this note supplements them.

Testing: Chromium loaded HTML with set_content after direct file navigation was blocked. Balance, repayment suggestions, message creation and reopening, navigation shortcut, and mobile width tested. Actual browser reload persistence not verified.
