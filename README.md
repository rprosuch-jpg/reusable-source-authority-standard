# Reusable Source Authority Standard

A single-file, plug-and-play, system-agnostic architecture guide for **file-backed, tiered AI agent networks**.

If you are starting a new agent workspace from scratch—or struggling with an existing setup that has begun to drift—you can adopt the standard wholesale or point your agent at it to scour for targeted improvements to your standing systems.

**Read the full standard:** [`REUSABLE_SOURCE_AUTHORITY_STANDARD.md`](REUSABLE_SOURCE_AUTHORITY_STANDARD.md)

---

## Why This Exists

File-backed agent networks rarely fail on day one. They decay around iteration fifteen through **governance rot**:

- **Mirrored rules drift** when workflows are copied across charters, maps, skills, and protocols and an edit misses one copy.
- **Boot-weight bloat** burns tens of thousands of tokens preloading duplicated rules and untriggered guides before reading a task file.
- **Stacked history hides truth** when amendments and changelogs accumulate inside live files until agents obey retired clauses.
- **Prose mimics schemas** instead of letting deterministic code and JSON Schema enforce closed enums and allowlists for zero tokens.
- **Register bleed** leaks compressed agent shorthand into human chat—or echoes protocol metaphors verbatim in generated outputs.
- **Premature bureaucracy** buries small solo workflows under an eight-file stack before real friction justifies it.
- **Silent improvisation** fills every undefined term, owner, or next step with guesswork from a cold session.

This standard packages battle-tested guardrails, authoring laws, scaling tiers, and copy-ready templates into one self-contained **"architect in a box."** Your architect agent reads it once; the generated workspace never cites or depends on it at runtime.

---

## How to Use It

### 1. Greenfield Setup (Adopt Fully)
Drop [`REUSABLE_SOURCE_AUTHORITY_STANDARD.md`](REUSABLE_SOURCE_AUTHORITY_STANDARD.md) into a fresh workspace (or upload it to a new chat) and prompt your agent:

> Read `REUSABLE_SOURCE_AUTHORITY_STANDARD.md` in full and execute **§2 Architect Intake Sequence**. Ask your Step 1 discovery questions in one batch with recommended defaults, classify the lowest tier that fits my workload, and stop at Step 2 for my sign-off before creating any folders or files.

### 2. Retrofit or Selective Adoption (Improve an Existing System)
Point an agent in your existing workspace at [`REUSABLE_SOURCE_AUTHORITY_STANDARD.md`](REUSABLE_SOURCE_AUTHORITY_STANDARD.md):

> Read `REUSABLE_SOURCE_AUTHORITY_STANDARD.md` and audit my current workspace against it. Follow **§11 Phase A** (or propose the highest-leverage guardrails, single-home consolidations, and boot-weight cuts worth adopting) and stop for my sign-off before modifying any files.

---

## Three Scaling Tiers

Every extra governing file must be unlocked by a concrete pain point (§3):

| Tier | Best For | Core Control Plane |
| :--- | :--- | :--- |
| **Tier 1 — Solo** | 1 role, 1 domain, human-driven | Host Entrypoint Hook + single combined `Charter & Ops` file (lazy `Provenance/` & `_RECYCLE_BIN/`) |
| **Tier 2 — Team** | 2–5 roles, human-in-the-loop | Adds `Canonical Registry`, `System Charter`, `Navigation Map`, `File Mutation Standard`, per-role Charters, thin `SKILL.md` entrypoints, and `Inboxes/` |
| **Tier 3 — Pipeline** | Multi-phase unattended runs, strict firewalls | Adds `Transport Standard`, `Checkpoints/`, `Tooling/` (JSON Schemas, default-deny context extractor, governance linter), and isolated `.runtime/` |

---

## What's Inside [`REUSABLE_SOURCE_AUTHORITY_STANDARD.md`](REUSABLE_SOURCE_AUTHORITY_STANDARD.md)

1. **The Pain Point This Solves** — the seven failure modes of governance rot
2. **Architect Intake Sequence** — 6-step cold-start build procedure with hard sign-off gate and 4-point smoke test
3. **Three Scaling Tiers, Workspace Layout & Architecture Matrix** — Tier 1–3 layouts, graduation sequence, and single-home commit-routing constitution
4. **Universal Authoring & Mutation Laws** — live-state-only editing, universal rules without examples/open lists, atomic write gate, cloud-session discipline, single-read ceiling, and lifecycle naming
5. **Three-Register Separation** — human-facing, agent-facing, and worker/generator-facing registers
6. **Operational Guardrails** — lowest-layer diagnosis, three-state deliverable status, mechanical firewalls, fail-closed holds, idempotent retries, and handoff gates
7. **Boot-Weight, Role Selection, Subagent Fast-Path & Phase Relays** — 1–2 turn batched boots and zero-summary fresh-context relays
8. **Proven Code & Retrieval Tooling Stack** — trigger-based adoption of JSON Schema, SQLite/FTS5, local hybrid RAG, and deterministic CLI control planes
9. **Optional Module: Living Knowledge Mobility Tags** — `[LOCKED]`, `[ESTABLISHED]`, `[OPEN]`, `[REJECTED]`
10. **Release Checks & Custodian Hygiene** — deterministic release validation and periodic hygiene sweeps
11. **Zero-Rule-Loss Retrofit Playbook** — 5-phase cleanup for existing agent networks
12. **Starter Kit ("In a Box" Templates & Blueprints)** — ready-to-fill templates for every tier, thin skills, async handoffs, checkpoint control blocks, default-deny extractor, and declarative linter spec

---

## License

Released under the [MIT License](LICENSE).
