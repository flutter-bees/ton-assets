# Repository Agent Instructions

This file is the entry point for AI coding agents and contributors. Read [docs/ENGINEERING-STANDARD.md](docs/ENGINEERING-STANDARD.md) before non-trivial changes.

## Mandatory preflight
- Verify repository identity, current branch, working-tree state, and applicable project instructions before editing.
- Read the relevant README, architecture/ADR, API/schema, security, and contribution documents.
- Define the requested scope and observable acceptance criteria; inspect the affected dependency chain.
- Ask only when consequential ambiguity cannot be resolved from repository evidence.

## Implementation and verification
- Prefer the simplest complete solution and make surgical, task-scoped changes.
- Preserve existing architecture, public contracts, data semantics, security boundaries, and project-specific conventions.
- Do not add speculative features, unrelated refactors, or unnecessary dependencies.
- Reproduce bugs where practical; run relevant tests, lint, type checks, builds, and regression checks.
- Inspect the final diff and report exact commands, exit codes, commit SHA, verification results, and blockers. Never claim unrun checks passed.

## Branch, CI, and release safety
- Follow the repository's documented branch and PR strategy; do not commit directly to a production branch.
- Do not merge PRs, deploy, publish releases, enable automatic Vercel deployments, or mutate production systems/configuration without explicit authorization.
- Keep CI milestone-driven and respect the shared US$12 CI spend ceiling; avoid redundant runs.
- Prefer free/local/open-source tools; obtain approval before introducing paid services.
- Verify database/environment targets before any destructive or irreversible operation. Preserve active validation and incident work.

Repository-specific instructions and architecture decisions remain authoritative. This shared standard supplements them; it does not override them.
