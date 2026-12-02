# Panacea Leads

Status: **Existing project; live implementation requires re-audit.**

## Known repository and local setup

- GitHub repository: `danilkoshmarov/panacea-leads`.
- A local working folder was previously reported at `C:\Users\ARDOR\Desktop\Visual\Коды\panacea-leads`; verify before relying on this path.
- User's previously reported development environment: Windows 10, 32 GB RAM, VS Code, Node/npm and Git. Re-check actual versions and PATH if environment errors occur.

## Product direction

Initially a personal lead-finding tool, not a SaaS. Potential paid SaaS pricing was only an idea for a later stage, after proving usefulness and checking legal, operational, and age-related requirements.

Longer-term product direction discussed: evolve from lead aggregation into a more useful workflow for finding prospects and managing outreach. This is a vision, not a completed capability.

## Previously requested behavior

- Find free/public opportunities, including Telegram and FL.ru.
- Search Saint Petersburg and broader Russia.
- Prefer direct public contact methods such as Telegram or phone when available.
- Summarize the request, suggest what to ask the client, and rank leads by relevance.
- Avoid making paid registration pages the only route to a lead.
- Do not fabricate opportunities, contact details, budgets, or activity. Clearly label sample/demo data.
- Deduplicate repeated listings and make source/refresh timestamps understandable.
- Previously discussed interface sections: Overview, All orders, CRM, Favorites, Sources, Analytics, Settings. An earlier prototype used Dashboard, Leads, Filters, CRM, Favorites, Sources, Analytics, Settings; verify current UI before changing names.
- A demo once showed four Telegram leads and an intended refresh interval around 15 minutes; this is historical and must be verified.

## Historical implementation notes

- An early local prototype was planned around a lightweight HTML/CSS/JavaScript structure, local data/CRM storage, dark premium UI, and source integrations added incrementally.
- A roughly three-hour focused first sprint was discussed as a preferred way to build a coherent first working version rather than spreading setup across many fragmented sessions.
- Previous assistant notes described version 0.2.1 as published, but current GitHub state must be checked before treating that as current.

## Next action

Audit current sources, deduplication, refresh behavior, lead quality, direct-contact handling, UI, local persistence, and tests. Update this note only with verified current behavior.
