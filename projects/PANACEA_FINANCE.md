# Panacea Finance

Status: **Existing project; live implementation requires re-audit.**

## Known repository

`danilkoshmarov/panacea-finance`

## Product direction

Personal finance and small-business accounting, with clear separation between personal funds and business working capital.

Important accounting concepts:
- revenue is not profit;
- record cost of goods and inventory value;
- separate personal capital from business capital;
- account for advertising, logistics, refunds, and operating costs;
- track reinvestment and withdrawals.

## Historical technical context

- A branch named `feat/panacea-personal-finance-hardening` was previously discussed.
- Pull request #1 was previously discussed.
- Local-first storage was a design direction.
- Tauri Windows packaging was considered.
- Tests, local storage integrity, backups, and readiness to merge into main were important concerns.
- A Cloudflare Pages attempt previously showed a Bun/Node environment detection issue and a `No packages` message; re-check current deployment configuration rather than assuming it remains unresolved.

## Historical financial snapshot

A November 2026 test snapshot mentioned:
- total capital: 20,465 ₽;
- personal capital: 15,715 ₽;
- business capital: 4,750 ₽;
- inventory cost: 4,750 ₽.

This is historical test data, not a current balance. Never use it as the user's current financial position without confirmation.

## Next action

Audit the current default branch, recent commits, open PRs, tests, storage implementation, and backup behavior. Record verified findings here and in `CURRENT_STATE.md`.
