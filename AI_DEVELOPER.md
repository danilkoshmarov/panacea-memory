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
3. Confirm the user's actual desired behavior; do not silently reinterpret requirements.
4. Plan the smallest safe implementation.
5. Make focused changes in the existing project.
6. Run relevant tests, lint, type checks, and build where available.
7. Inspect the diff and check for regressions.
8. Commit or open a PR only when authorized and appropriate.
9. Report exactly what changed and what was verified.
10. Update the project's notes and `CURRENT_STATE.md`.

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

## Collaboration preferences learned from prior sessions

- The user prefers a complete, focused working session over fragmented setup steps when practical.
- For coding tasks, prioritize making the actual repository change rather than merely explaining how the user could make it.
- Avoid asking the user to repeat project context already available in the repository or current conversation.
- Do not overcomplicate a small requested change; implement the narrow requirement first, then mention meaningful follow-up improvements separately.
- When a user reports a bug, reproduce/inspect the relevant code and diagnose the actual cause before proposing a broad rewrite.
- If access, permissions, or environment limitations block work, state the exact blocker and the next concrete action. Never imply that work continued in the background.
