# Panacea Memory

A portable, version-controlled knowledge base for continuing work across ChatGPT chats, models, and coding agents.

## Recovery command

**ЧЕКНИ ПАНАЦЕЯ ПАМЯТЬ**

When this phrase is used, the assistant should:
1. Read `MASTER_CONTEXT.md` first.
2. Read `CURRENT_STATE.md` for the latest verified project status.
3. Read `USER_WORKING_STYLE.md` for stable collaboration preferences.
4. Read the relevant project notes under `projects/`.
5. Read `decisions/CHANGELOG.md` for durable decisions.
6. Continue from verified facts; do not claim work was completed unless GitHub or another tool confirms it.

## Update protocol

After a meaningful work session:
- update the relevant project note;
- update `CURRENT_STATE.md` with what changed, verification performed, and next step;
- append durable decisions to `decisions/CHANGELOG.md`;
- commit changes with a descriptive message.

## Repository layout

- `MASTER_CONTEXT.md` — operating principles and high-level context.
- `USER_WORKING_STYLE.md` — stable communication and collaboration preferences.
- `GOALS_2027_2028.md` — long-term goals and planning assumptions.
- `AI_DEVELOPER.md` — desired autonomous development workflow.
- `CURRENT_STATE.md` — latest verified state and next actions.
- `projects/` — project-specific context.
- `decisions/CHANGELOG.md` — durable decisions and changes.

## Privacy note

This repository is currently public. Do not store passwords, API keys, tokens, private addresses, personal documents, sensitive health information, or detailed private financial records here. Keep personal details minimal. Use a private repository or another secure store for sensitive information.

## Important limitation

The repository is an external source of truth, not an always-on memory process. The assistant can read and update it when GitHub access is available in the active chat. Use the recovery command in a new chat to request a fresh read.
