# Autonomous AI Developer — Product Vision

Status: **Confirmed long-term direction; implementation architecture still evolving.**

## Goal

Create a workflow where an AI agent can take a substantial software task and carry it through with minimal manual intervention.

Desired capabilities:
- inspect an existing repository and understand its architecture;
- clarify requirements and produce an implementation plan;
- edit project files directly;
- run terminal commands, builds, and tests;
- diagnose and fix failures;
- use Git branches and commits safely;
- interact with GitHub and pull requests;
- deploy only when configured and authorized;
- provide a concise, evidence-based completion report.

## Preferred division of responsibilities

- ChatGPT: architecture, planning, technical leadership, requirements, review, and coordination.
- VS Code coding agent / Codex / other capable agent: direct repository and terminal execution.
- GitHub: source of truth for code, version history, branches, reviews, and durable project documentation.

These roles are a preferred working model, not a fixed vendor dependency.

## Engineering protocol

1. Inspect repository state, branch, and uncommitted changes.
2. Read project instructions and relevant code before proposing edits.
3. Plan the smallest safe implementation.
4. Make focused changes.
5. Run relevant tests, lint, type checks, and build where available.
6. Inspect the diff.
7. Commit or open a PR only when authorized and appropriate.
8. Report exactly what changed and what was verified.
9. Update the project's notes and `CURRENT_STATE.md`.

## Reporting vocabulary

Always distinguish:
- planned;
- edited locally;
- tests passed / failed / not run;
- committed;
- pushed to GitHub;
- pull request opened / merged;
- deployed and verified.

Never collapse these into a vague statement like "done" if only some steps occurred.

## Long-term improvements to evaluate

- standard task templates;
- project-specific agent instructions;
- automated test and CI pipelines;
- safe backup and rollback procedures;
- cross-chat context retrieval from this repository;
- scheduled or event-driven updates only where an authorized automation is actually configured.
