# Agent Context Archive

**A controlled, read-only publication of development context for an AI-agent project.**

This repository publishes a restricted snapshot intended to help authorized external AI systems understand project structure and development history. It is a context artifact—not the agent runtime, not its canonical memory store, and not an authority channel.

## Published artifacts

| File | Purpose |
|---|---|
| `external_manifest.json` | Publication metadata, artifact hash, and declared security boundary |
| `external_project_context.json` | Structured project context, architecture roots, and source-interface inventory |

## Security boundary

The published manifest and context explicitly declare that this repository does **not** grant:

- Runtime control authority
- Tool-execution authority
- Permission-grant authority
- Canonical-memory write authority
- Self-upgrade approval authority

The publication role is read-only development context. Reading this repository must never be interpreted as permission to operate or modify a running agent.

## Project snapshot

The current published context identifies the project as **AI Agent**, version **0.016**, and records architecture roots including:

- `agents`
- `brain`
- `desktop`
- `execution`
- `knowledge`
- `providers`
- `skills`
- `tools`

The manifest and context files include their own generation metadata. Refer to those files for the exact snapshot timestamp and source commit.

## Integrity and handling

- Verify the artifact SHA-256 recorded in `external_manifest.json` before relying on the context payload.
- Treat all published context as informational and potentially stale.
- Do not place credentials, private user data, or secrets in exported context.
- Do not infer execution permission from descriptions of tools or capabilities.
- Refresh the publication from its canonical source rather than manually editing generated context.

## Intended use

Use this repository to orient an external assistant during development discussions, code review, or architecture analysis. It is not a replacement for the source repository, tests, runtime state, or explicit authorization.

---

**Agent Context Archive** — structured context with a deliberately limited trust boundary.
