# Decision Log

Durable decisions only. Add newest entries at the top.

## 2026-12-02 — Smoky Notes catalog filter requirement clarified
**Status:** Confirmed requirement; implementation not confirmed  
The mg filter must derive available options from the current product data, not from a manually maintained list. Removing the last product with a value must remove that value from the filter; adding a new value must make it available automatically. The existing repository and `index.html` were inspected in the conversation, but no code change was confirmed. Verify the live implementation before claiming completion. This catalog is age-restricted-product-related; do not use this note to facilitate restricted sales for a minor.

## 2026-12-02 — First curated memory enrichment
**Status:** Completed and read-back verified  
Retrieved durable context from prior conversations and updated `MASTER_CONTEXT.md`, `AI_DEVELOPER.md`, `CURRENT_STATE.md`, `projects/PANACEA_LEADS.md`, and `projects/PANACEA_SKIN.md`. Added `USER_WORKING_STYLE.md` for stable collaboration preferences. This is a selective summary, not a full transcript archive. Historical implementation details remain labelled as historical or requiring verification.

## 2026-12-02 — Establish Panacea Memory repository
**Status:** Confirmed  
Create a dedicated GitHub repository as a portable source of project and collaboration context, so a new chat or model can recover prior decisions by reading it.

## 2026-12-02 — Recovery phrase
**Status:** Confirmed  
Phrase: **ЧЕКНИ ПАНАЦЕЯ ПАМЯТЬ**. When used, the assistant should read the repository's master context, current state, relevant project note, and decision log before continuing, if GitHub access is available.

## 2026-12-02 — Repository update protocol
**Status:** Confirmed  
After substantial work sessions, update relevant project notes, current state, and durable decisions. Do not claim automatic background synchronization unless a real automation has been configured.

## 2026-12-02 — Public repository privacy
**Status:** Verified  
The repository visibility is public. Do not store secrets, credentials, private addresses, personal documents, sensitive health details, or detailed private financial records here. Keep the public memory limited to useful, non-sensitive working context.
