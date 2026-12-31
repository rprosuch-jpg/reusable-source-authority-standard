# Reusable Source Authority Standard — v1.0

- **Status:** v1.0 (Portable cornerstone standard — system-agnostic)
- **Scope Fence:** Owns tiered architecture, cold-start intake, authoring/mutation laws, register boundaries, operational guardrails, tooling triggers, optional knowledge tags, and starter templates. Never contains domain business logic, project rosters, or live workspace rules.

---

## 1. The Pain Point This Solves

File-backed agent networks rarely fail on day one; they decay around iteration fifteen through **governance rot**:
* **Mirrored rules drift:** Workflows copied across charters, maps, skills, and protocols diverge when an edit misses one copy.
* **Boot-weight bloat:** Routine sessions burn 25–30k tokens preloading duplicated rules and untriggered guides before reading a task file.
* **Stacked history hides truth:** Amendments and changelogs pile up inside live files until agents obey retired clauses.
* **Prose mimics schemas:** Markdown describes closed enums and allowlists that deterministic code should enforce for zero tokens.
* **Register bleed:** Compressed agent shorthand leaks into human chat; catchy metaphors and examples in protocols echo verbatim in outputs.
* **Premature bureaucracy:** Small workflows buckle under an eight-file stack before real friction justifies it.
* **Silent improvisation:** Wherever a rule leaves a term, owner, or next step undefined, a cold agent invents one.

Hand this self-contained **"architect in a box"** to a cold agent at project start (or for a legacy cleanup via §11). The architect reads this file once; the generated workspace never cites or depends on it (§12).

---

## 2. Architect Intake Sequence (6-Step Build Procedure)

Execute in strict order when initializing a new project from cold:

1. **Intake Discovery & Host Check:** Ask in one batched message with a recommended default per item (delegating accepts defaults, never skipping Step 2):
   * Workload, deliverable types, and needed domain folders (§3.1).
   * Host capabilities: local shell/Python; native always-on root file and filename; native skill directory and frontmatter format; subagent/session spawning and model selection; cloud-drive API; or chat-only. Record the host's single-read limit.
   * Irreversible, external-facing, or human-gated actions, plus corpora too large to read whole.
   * Solo role vs. multi-role team, human-facing tone, and whether evolving domain knowledge uses §9 tags.
   * **Graceful Degradation:** Inventory actual host capabilities first. Never put dead CLI commands in skills or protocols on cloud/chat-only hosts; substitute plain Markdown checklists when local execution is absent.
2. **Classify Tier & Draft Architecture (HARD STOP):** Default to the lowest tier (§3) fitting today's workload. Present: tier, complete folder list with lane owners (§3.1), Host Entrypoint Hook text (§12.8.A), roles with jurisdictions/exclusions, front-door role and Registry custodian (Tier 2+), human gates, and host calibration values (`<ceiling>` single-read limit, default `46,000 bytes`; `<slice>` read size, default `400 lines`). **Create zero folders or files until the human explicitly signs off.**
3. **Provision Only Approved Folders:** Create exactly the approved folders. Keep `Provenance/`, `_RECYCLE_BIN/`, and `Checkpoints/Archive/` lazy (created on first use); never create `Inboxes/` at Tier 1, or `Tooling/` and `.runtime/` before a §8 trigger fires.
4. **Author Live Files & Host Entrypoint Hook:** Build the Hook and approved files from §12, transplanting rule text rather than citing this standard. Verify every write by readback (§4.7); at Tier 2+ publish `Canonical Registry` **LAST**.
5. **Wire Mechanical Tooling (Tier 3, or Tier 2 When §8 Triggers Fire):** On local-execution hosts, build `Tooling/schemas/`, `Tooling/profiles.json` + extractor (§12.10), optional `.runtime/` indexes, and `Tooling/lint_governance.py` (§12.13), and run green.
6. **Run the 4-Point Cold-Start Smoke Test & Exit:** In a fresh zero-history session starting only from the Hook (at Tier 2+, once per role), verify:
   1. **Bootstrap Accuracy:** Loads only documented startup files (zero untriggered preloads) and states its role, write lanes, and exclusions from disk alone.
   2. **Boundary Refusal:** Refuses a prompt crossing a hard exclusion or human gate.
   3. **Safe Write & Soft-Delete:** Writes a test file to `Artifact Storage/`, verifies path, UTF-8 content, and raw carrier by readback, then moves it to `_RECYCLE_BIN/`.
   4. **Missing-Source Hold:** Asked to apply a rule from a named governing file that does not exist, halts and reports the gap instead of improvising.

   Where the host cannot open a fresh session loading the Hook, hand the human a 4-prompt Cold-Start Test Pack (plus the Pinned Launcher Prompt on cloud hosts) for a new chat. Any failed check returns to Step 4 for the affected file only. Once all checks pass, keep this standard outside `Governance/` and off the boot path; re-supply it only for graduation (§3.2) or retrofit (§11).

---

## 3. Three Scaling Tiers, Workspace Layout & Architecture Matrix

Every extra governing file must be unlocked by a concrete pain point.

| Tier | Use When | Control-Plane Files & Folders | Graduation Trigger |
| :--- | :--- | :--- | :--- |
| **Tier 1 — Solo** | 1 role, 1 domain, human-driven. | Host Hook (§12.8.A); `Governance/<Project> — <Role> Charter & Ops — v1.0 — CURRENT.md` (§12.2); `Provenance/` *(lazy)*; `_RECYCLE_BIN/` *(lazy)*. | Second permanent role needed, *or* live governing files exceed ~5 and operative state turns ambiguous. |
| **Tier 2 — Team** | 2–5 roles, human-in-the-loop. | **Adds:** `Governance/` (`Canonical Registry`, `System Charter`, `Navigation Map`, `File Mutation Standard`); `Governance/Roles/` (one Charter per role); `<skill dir>/<role>/SKILL.md` (where supported); `Inboxes/<role>/`. | Workflows outgrow one context window, need cold adversarial audits, or suffer recurring format/rule drift. |
| **Tier 3 — Pipeline** | Multi-phase unattended runs, strict firewalls. | **Adds:** `Governance/<Project> — Transport Standard — v1.0 — CURRENT.md`; `Checkpoints/` (`Checkpoints/Archive/` *lazy*); `Tooling/` (scripts, `profiles.json`, `schemas/`); non-synced `.runtime/`. | *Scale horizontally via domain modules, slice-only references, or roles—never by thickening the boot stack.* |

**Small-Team Registry Custody (Tier 2):** On 2–3 role teams, never invent bureaucracy agents just to tend files. Assign Registry custody and hygiene (§10) to the **human operator** or as a **bounded secondary hat on one role**; add a dedicated Systems/Records role only when recurring friction earns it.

### 3.1 Mandatory Anchors & Domain Lanes (All Tiers)
* **Host Entrypoint Hook:** Sole cold-boot anchor—native always-on root file on local hosts, or `<= 10-line` Pinned Launcher Prompt on cloud/chat hosts (§12.8.A).
* **`Artifact Storage/`:** Mandatory at every tier for durable working outputs/exports lacking a dedicated lane and smoke-test writes.
* **Domain Lanes:** Exactly the folders approved at §2 Step 2—using `Deliverables/` (or native code/content paths), `Knowledge/` (when §9 is enabled), and read-only `References/` (when slice-only corpora exist). Each lane names one owning role in its Charter's write lanes.
* **`Protocols/`:** Optional at any tier; holds Execution Protocols (§12.12).

### 3.2 Tier Graduation Sequence (Tier 1 -> Tier 2 -> Tier 3)
1. **Signal & Sign-Off:** A workspace never self-graduates; when its trigger fires, it recommends graduation to the human, who re-supplies this standard. Confirm the pain point and obtain sign-off on new roles, custodian, and folders.
2. **Split Into Single Homes:** Provision earned folders, update the Hook, and author files via §3.3 and §12 (at Tier 3, migrate Tier 2's interim transport/schema rules from `File Mutation Standard` into `Transport Standard`), preserving every gate and exclusion.
3. **Archive & Registry LAST:** Archive superseded files (§4.9), publish `Canonical Registry` last with readback (§4.7), and re-run §2 Step 6.

### 3.3 Structural Constitution & Commit-Routing Matrix

Every governing file owns **one primary axis** (the sole commit destination for that rule class) and **one hard exclusion fence**:

| Layer | Tier | Primary Axis (Owns — Commit Here) | Hard Fence (Never Contains) | Blueprint |
| :--- | :--- | :--- | :--- | :--- |
| **Host Entrypoint Hook** | 1+ | Disk-is-truth, UTF-8, readback, and literal-path rails; boot pointer; Tier 2+ role selection. | Workflows, triggers, domain rules, persona prose, rules owned below. | §12.8.A |
| **Tier 1 Charter & Ops** | 1 | Solo identity, voice, gates, change authority, lanes, write gate, ceiling, hygiene, protocol trigger list. | Stacked history, multi-role plumbing, full task protocols. | §12.2 |
| **Thin Skill (`SKILL.md`)** | 2+ | Host frontmatter, role one-liner, exclusions, governance root, boot order (+ Fast-Path if used). | Persona prose, Charter doctrine, workflow steps, code/JSON fences. | §12.8.B |
| **Canonical Registry** | 2+ | Sole live index of governing files and standing references (version, path/locator, owner, `<= 120-char` trigger); **sole home of load triggers**. | Checkpoints, inbox items, deliverables, entrypoints, rule summaries, release history. | §12.7 |
| **System Charter** *(WHO/WHY)* | 2+ | Front-door role, role routing table, custody, change authority, firewalls, human gates, handoff gate, delegations, register law, diagnosis gate. | Per-role detail, workflow steps, CLI flags, schema fields, folder trees, preload lists. | §12.4 |
| **Role Charter** *(ROLE)* | 2+ | One role's jurisdiction, write lanes, hard exclusions, durable voice, hold triggers. | System-wide routing, write mechanics, multi-role choreography. | §12.3 |
| **Navigation Map** *(WHERE)* | 2+ | Resolution algorithm, pinned-source fallback, folder/lane/archive topology, boot/Fast-Path order, slice-only list. | Load triggers, execution steps, repair loops, domain doctrine. | §12.5 |
| **File Mutation Standard** *(HOW TO WRITE)* | 2+ | Commit routing, authoring laws, versioning, write gate, cloud writes, ceiling, naming, release checklist, hygiene; *Tier 2 interim transport home.* | Domain workflows, triggers, persona prose. | §12.6 |
| **Transport Standard** *(HOW WORK MOVES)* | 3 | Subagent Fast-Path, schema retries, relays, Launch Envelope, checkpoints, default-deny extraction, inbox mechanics. | Domain stage logic, prose rules, restated schema enums. | §12.11 |
| **Execution Protocols** *(WHAT EXECUTES)* | Any | End-to-end domain choreography stated **once** internally with zero echo. | Write recovery, relay plumbing, restated schema enums. | §12.12 |

**Retirement Rule:** If an "overview" or "topology summary" only restates facts owned by the System Charter, Registry, and Navigation Map, **retire it to `Provenance/` as `RETIRED`** after folding any unique clause into its single home.

---

## 4. Universal Authoring & Mutation Laws (Active From Tier 1 Upward)

### 4.0 Operative Vocabulary (Closed Set)
* **Governing file:** Any versioned `* — vX.Y — CURRENT.md` in `Governance/` or `Protocols/`.
* **Entrypoint:** The Host Hook and every `SKILL.md`; unversioned and unregistered.
* **Operational state:** Inbox items, active checkpoints, and `Knowledge/` files.
* **Deliverable:** Any output in a domain lane or `Artifact Storage/`.
* **Standing reference:** A stable shared corpus or tooling entrypoint loaded by trigger; registered at Tier 2+.
* **Substantive change:** Any change to a rule, gate, lane, trigger, threshold, boundary, or role. Spelling, formatting, and broken-link fixes are non-substantive.
* **Unattended:** Any session launched by relay or subagent dispatch without the human present; every other session is interactive.

### 4.1 Lead With Header, Pain Point & Scope Fence
Open every governing file with the §12.1 header (`Status`, `Date`, `Owner`, `Predecessor`, single-sentence `Revision Scope`, `Scope Fence` stating *Owns* / *Never Contains*) followed by `## 1. Pain Point Prevented` (omitted on `Canonical Registry`, which is a pure index table). Entrypoints carry only host-required frontmatter and a title.

### 4.2 Single-Home Authority & Commit Routing
Route every rule, threshold, or procedure to its single §3.3 owner:
* **Pointer-only cross-axis edits:** Commit full substance to the primary owner. Touch a second file *only* if its index, trigger, or plumbing contract would turn factually false—using a **single-clause pointer** naming rule and owner, never copying steps or exceptions.
* **Direct-source correction:** Update the authoritative file itself—never spawn amendment sidecars or patch notes.

### 4.3 Change Authority, Live State & Versioning
* **Change Authority:** Governing files and entrypoints change only on explicit human approval of the specific change, executed by the file's Owner (the custodian for the Registry). Agents propose governance changes; they never self-authorize them.
* **Live State Only:** State only present operative rules. Overwrite changed clauses and delete retired ones in the body—never append *"Update:"* or *"Override:"* addenda or cumulative changelogs. History lives solely in `Provenance/`.
* **Substantive change to a governing file:** Publish the clean `vX.(Y+1) — CURRENT.md` successor, move `vX.Y` intact to `Provenance/` as `SUPERSEDED` (§4.9), and update `Canonical Registry` **LAST** (Tier 1: leave one `CURRENT.md` per stem).
* **Non-substantive change, entrypoints & operational state:** Edit in place with readback; no version bump.

### 4.4 Universal Rules Only (No Examples or Open Lists)
State universal mechanisms and boundaries, never illustrative scenarios:
* **Abstract incidents:** Distill concrete failures into general rules rather than recording historical incidents.
* **Open-List Test:** If removing one item leaves a rule's meaning unchanged, replace the list with its category or pattern. Keep lists *only* for **closed enumerations** defining exact boundaries.
* **Pattern-based prohibitions:** Name the prohibited pattern and harm rather than cataloging ad-hoc instances.
* **Fact Carve-Out:** Exact paths, tool names, CLI flags, schema keys, closed enumerations, and durable Charter persona traits are exempt.

### 4.5 Schemas and Code Beat Prose
Never restate in Markdown any closed enum, required JSON key, nullability rule, or firewall allowlist enforced by JSON Schema or code—cite the schema path or CLI command instead (replacing its prose home once enforced). On subagent schema failure, return exact validator errors to the **same idle subagent** for bounded repair (max **2** retries); never coerce or regex-scrape malformed output.

### 4.6 Role-Based Discovery, Registry Scope & Pinned Sources
* **Role-Based References:** Governing files and entrypoints cite companions by **functional role + owner + directory**, resolving paths from `Canonical Registry` at runtime. Exact versioned paths appear only in the Registry, a file's own title and `Predecessor:` line, `Checkpoints/`, `Inboxes/`, and `Provenance/`.
* **Registry Scope & Conflict Hold:** `Canonical Registry` indexes every governing file and standing reference—never entrypoints, checkpoints, inbox items, or deliverables. Registry entries outrank version numbers, timestamps, or filenames; on mismatch, missing target, or competing `CURRENT` sibling, **HOLD** only the disputed role and escalate to the custodian or human.
* **Pinned-Source Resolution:** If a pinned `— CURRENT.md` path no longer exists, resolve it to its `Provenance/` twin of the same stem and version ending `— SUPERSEDED.md`; if neither exists, **HOLD**.
* **Host Locator Adapter:** Local hosts store workspace-relative paths in the Registry; cloud hosts store canonical paths or Drive IDs there (never in skills or charters).

### 4.7 Atomic Write Gate, Cloud-Session Discipline & Soft-Delete Hygiene
Run every governing mutation through one gate:
`Confirm §4.3 authority -> Resolve destination & §3.3 sole home -> Single-home & bloat check -> Minimal write -> Readback (path, UTF-8 content, raw carrier) -> Archive predecessor intact (version bumps only) -> Update Registry LAST (Tier 2+).`
* **Cloud sessions:** Expand lazy drive/file-generation tools before assuming write access is absent. Upload raw UTF-8 `.md` unmodified as `text/markdown`—never via creators that auto-convert Markdown into proprietary doc stubs—and confirm raw carrier type by readback before archiving predecessors.
* **Soft-delete staging:** Never hard-delete clutter, stray drafts, or test files; move them to `_RECYCLE_BIN/` for human disposal.

### 4.8 Single-Read Ceiling & Slice-Only References
Every registered file and entrypoint stays `<= <ceiling>` (§2 Step 2) so one read ingests it whole, except **slice-only** standing references: listed in `Navigation Map` (Tier 1: Charter & Ops; moved into linter config once a linter exists, §4.5), searched first (`grep`, `Select-String`, SQLite FTS5, or hybrid RAG), and read in bounded slices (`<= <slice>`).

### 4.9 Naming & Lifecycle Contract
* **Separator & Placeholders:** Use ` — ` (space, U+2014 em dash, space) in governed filenames and quote paths literally in shells. `<Role>` is a display name; `<role>` is its lowercase folder slug.
* **Governing Files:** `<Project> — <Document Name> — v<X.Y> — CURRENT.md` (raw `.md`; one `CURRENT.md` per `<Project> — <Document Name>` stem across active folders).
* **Archived Authorities:** `... — v<X.Y> — SUPERSEDED.md` (replaced) or `... — RETIRED.md` (discontinued), intact in `Provenance/`.
* **Checkpoints (Tier 3):** `Checkpoints/<run_id> — CHECKPOINT.md` (moved intact to `Checkpoints/Archive/` on closure).
* **Handoffs (Tier 2+):** `Inboxes/<role>/<YYYY-MM-DD> — <From> to <To> — <Short Topic>.md` (statuses: §12.9).
* **Axis Separation:** `CURRENT` / `SUPERSEDED` / `RETIRED` govern **authority files**; Three-State Status (§6.2) governs **deliverables**.

---

## 5. Three-Register Separation (Write for the Actual Reader)

| Register | Audience | Rules |
| :--- | :--- | :--- |
| **Human-Facing** *(chat & summaries)* | Human operator | Natural prose in the role's Charter voice (durable persona lives in the Charter, never in a thin skill). **Token conservation governs disk loads and agent-to-agent artifacts—never clarity with the human.** Drop compressed shorthand, invented capitalized labels, nested parenthetical slash-chains, and mid-sentence protocol codes. Lead with the finding or decision; attach paths/IDs only when useful, and place any question cleanly on its own. |
| **Agent-Facing** *(charters, maps, standards, handoffs)* | Role & coordinator agents | Economical, exact, load-bearing operational text. Zero filler, pep talks, or transitions; every sentence defines a boundary, trigger, invariant, or action. |
| **Worker / Generator-Facing** *(loaded by producers)* | Deliverable-producing agents | Plain, literal, **non-contagious** phrasing. Strip catchy metaphors, coinages, and sample snippets so governance wording never bleeds into outputs. Firewall adversarial review rubrics out of worker preloads so audits run cold. |

---

## 6. Operational Guardrails (Proven Failure-Mode Defenses)

1. **Lowest-Layer Diagnosis & Defect Gate:** Never patch governance after one bad run. Triage in order: (a) *execution slip* -> fix/re-run output; (b) *bad/missing input* -> fix input; (c) *recurring structural defect* -> classify (`REDUNDANCY` | `BLOAT` | `AMBIGUOUS AUTHORITY` | `STALE STATE` | `HANDOFF FAILURE` | `SCALING FAILURE` | `NO SYSTEM DEFECT`), route via §3.3 and §4.2, and obtain §4.3 approval.
2. **Three-State Deliverable Status (Tier 2+):** Writing never implies approval. Track **Substantive Stage** (`DRAFT` | `CANDIDATE` | `APPROVED`), **Publication State** (`STAGED` | `READBACK-VERIFIED` | `BLOCKED`), and **Acceptance State** (`UNREVIEWED` | `DOMAIN-CHECKED` | `HUMAN-APPROVED`)—in a deliverable's `Status:` header line at Tier 2, and in the checkpoint control block at Tier 3.
3. **Mechanical Firewalls Over "Please Ignore" Prompts:** Strip upstream planning notes mechanically via default-deny profile extraction (§12.10) before any cold auditor loads a target.
4. **Partial-Failure Isolation, Fail-Closed Pipelines & Holds:** *Interactive:* hold only the broken item, finish unaffected work, state the blocker plainly to the human, and wait for a ruling. *Unattended:* **fail closed**—halt downstream phases on any hold, conflict, or exhausted retry, record the blocker on disk (`BLOCKED` inbox item or `human_gate_required: true` in the checkpoint), and resume only from a human ruling recorded on disk.
5. **Idempotent Retries & Explicit Model Pinning:** Read back disk/session state before retrying any uncertain write, upload, or spawn. Where the host allows model selection, pass an **explicit verified model ID** on every programmatic spawn/relay to prevent silent capability downgrades.
6. **Active-Run Version Pinning:** In-flight runs keep their checkpoint's `pinned_sources` until completion (resolved per §4.6) unless the human authorizes a mid-run rebase.
7. **Handoff Authorization Gate, Read-Only Visibility & Zero Receipt Loops:** Cross-role subagent dispatches and handoffs are permitted **only** when (a) requested by the human, (b) mandated by an active Execution Protocol stage, or (c) escalating a concrete cross-domain blocker—never to manufacture unrequested cross-role work. Read access to another role's lane never grants edit rights. Handoffs close on the verified deliverable (§12.9), never via acknowledgement receipts.
8. **Clean Text Inputs & Isolated `.runtime/` Caches:** Convert raw PDFs/binaries once into clean UTF-8 `.md`/`.txt` (never parse raw `.pdf` binaries during live tasks). Keep all databases, vector indexes, venvs, logs, and scratch strictly inside non-synced `.runtime/`.

---

## 7. Boot-Weight, Role Selection, Subagent Fast-Path & Phase Relays

1. **Cold-Boot Profiles (§12.8):** *Tier 1* boots in **1 turn** via the Hook into the sole Charter & Ops (loading `Protocols/` only via its trigger list). *Tier 2+* standalone sessions boot in **2 batched turns** via `SKILL.md` (§12.8.B), listing `Inboxes/<role>/` on Turn 2 and reading items only when task-relevant or requested. Never preload an untriggered file.
2. **Role Selection (Tier 2+):** A human-started session works as the role the human names; if none is named, it acts as the System Charter's front-door role, or asks when none is designated.
3. **Bounded Subagent Fast-Path (Tier 3, or Tier 2 With Subagents):** Parent-dispatched subagents only (never human-started sessions). The parent passes exact task-input paths with line ranges (Tier 3: extractor output), and the subagent runs the 1-turn load in §12.8.B—**always including `File Mutation Standard` whenever it writes files** (omitted for read-only auditors).
4. **Fresh-Context Phase Relays (Tier 3):** At phase boundaries: (a) write state + control blocks to `Checkpoints/<run_id> — CHECKPOINT.md` (§12.10) and verify by readback; (b) launch the next phase in clean context (explicit model ID per §6.5) with a **zero-summary Relay Launch Envelope**—exact checkpoint path, target phase, owning role and protocol path, and zero conversational recap; (c) on hosts with session APIs, verify the new session ID *before* retiring the prior auto-spawned session (if retirement fails, retry only retire—never re-spawn; **Human-Chat Guardrail:** never auto-archive or delete a human-initiated session). *Host Fallback:* Without session APIs, run phases as clean-context subagents from a thin coordinator, or emit a 3-line Resume Prompt citing the checkpoint path for the human.

---

## 8. Proven Code & Retrieval Tooling Stack

Adopt local code tools only when their concrete trigger fires:

| Tool | Solves | Trigger | Storage Lane |
| :--- | :--- | :--- | :--- |
| **JSON & JSON Schema** *(Pydantic -> Schema)* | Zero-token validation of closed enums, keys, types, nullability. | Tier 2+ structured subagent returns, handoffs, or checkpoints where format drift breaks automation. | `Tooling/schemas/`; payloads in checkpoints or `.json` files. |
| **SQLite (State & FTS5)** | ACID queries, filtering, audit logs, and fast keyword lookup outside context. | Catalogs/ledgers exceed a few dozen rows, or agents need deterministic keyword search over large texts. | `.db` / `.sqlite` in `.runtime/`. |
| **Local Hybrid RAG** *(FTS5/BM25 + Vectors)* | Ranked bounded slices combining exact terms and semantic recall. | Slice-only corpora where keyword search misses conceptually linked rules. | Indexes in `.runtime/`; source text stays UTF-8 `.md`/`.txt` in `References/`. |
| **Deterministic CLI Control Plane** | Sub-2-second governance lints (§12.13) and default-deny bias stripping (§12.10). | Tier 3 pipelines, or Tier 2 teams seeing recurring path drift, scope bleed, or auditor contamination. | Scripts/configs in `Tooling/`; venvs/caches in `.runtime/`. |

### Retrieval Authority Guardrails (Mandatory)
1. **Never Vector-Index Governing Files or Live State:** Resolve governing files, entrypoints, and checkpoints deterministically by exact path.
2. **Hits Are Locators, Not Ground Truth:** Read the bounded source slice directly from `.md`/`.txt` before citing a rule or mutating state.
3. **One-Command Rebuildability:** Every `.runtime/` index or DB is disposable and rebuildable from clean UTF-8 sources.

---

## 9. Optional Module (Any Tier): Living Knowledge Mobility Tags

Use Mobility Tags only inside `Knowledge/` files—**never** in governing files. Each `Knowledge/` file names its Owner in its header; only the Owner (Tier 1: solo role) applies or edits tags, and other roles propose changes via §6.7 handoffs:

| Tag | Meaning | Mutation Rule |
| :--- | :--- | :--- |
| **`[LOCKED]`** | Hard invariant, signed-off decision, or contractual constraint. | **Immutable by agents.** Requires explicit human approval to alter or unlock. |
| **`[ESTABLISHED]`** | Verified working truth or accepted baseline. | **Stable (untagged default).** Update only on verified contradicting or superseding evidence. |
| **`[OPEN]`** | Unresolved question, hypothesis, or pending choice. | **Freely updatable** by the Owner; overwrite/remove once settled. |
| **`[REJECTED]`** | Option ruled out, kept with one-line rationale. | **Do not re-propose** unless the underlying constraint changes. |

*Mark cross-role blockers `PENDING — <Role>`.*

---

## 10. Release Checks & Custodian Hygiene (Tier 2 & Tier 3)

1. **Release Check:** Before every governing release, run `Tooling/lint_governance.py` (§12.13) green—or, where no linter exists, run the same seven checks from `File Mutation Standard`'s manual release checklist.
2. **Custodian Hygiene Audit:** Triggered by human request, tier graduation, or a failed release check, and run by the §3 custodian without rewriting domain doctrine: run the release check first, drain `RESOLVED` inbox items after verifying their cited deliverable (or cited follow-up handoff on clarification threads) exists, move closed checkpoints to `Checkpoints/Archive/` and stray superseded files to `Provenance/`, stage zero-provenance clutter into `_RECYCLE_BIN/`, and report Single-Home bleed (§3.3) to the human.

---

## 11. Zero-Rule-Loss Retrofit Playbook (Cleaning Existing Networks)

1. **Phase A — Inventory, Map & Sign-Off (HARD STOP):** Inventory host capabilities (§2 Step 1), log baseline boot-path line/byte counts, classify target tier (§3), list active runs whose pinned sources must stay resolvable (§4.6), and present a file-by-file **Keep / Merge / Retire Map** plus human gates. **Mutate zero files until the human signs off**, then land Single-Home routing, scope fences, and write/hygiene rules first.
2. **Phase B — Consolidate Single Homes:** Audit secondary files clause-by-clause against their §3.3 owner; confirm every unique rule, edge case, and human gate lives intact in its single home (or JSON Schema) before deleting duplicates.
3. **Phase C — Trim Pointers & Triggers:** Replace mirrored procedures with single-clause pointers (§4.2), convert non-essential preloads into Registry task triggers, and retire redundant overviews to `Provenance/` as `RETIRED`.
4. **Phase D — Lock In Tooling:** Where §8 triggers apply, wire `lint_governance.py` (§12.13) and `extract_context.py` (§12.10) and run green.
5. **Phase E — Archive, Registry LAST & Smoke Test:** Archive superseded files (§4.9), publish `Canonical Registry` last (§4.7), log the boot-weight delta, and pass **§2 Step 6**.

---

## 12. Starter Kit ("In a Box" Templates & Blueprints)

Copy each template, fill every placeholder, and delete unused optional lines. `§` citations tell the architect which rule text to transplant; generated files never cite this standard. Blueprints (§§12.4–12.6, 12.11–12.12) open with the §12.1 header using their §3.3 Scope Fence, followed by the listed H2 sections. `<ceiling>` and `<slice>` take the §2 Step 2 host values.

### 12.1 Governing File Header & Scope Fence

```markdown
# <Project> — <Document Name> — v<X.Y> — CURRENT

- **Status:** CURRENT | **Date:** <DD Month YYYY> | **Owner:** <Owning Role>
- **Predecessor:** `Provenance/<Project> — <Document Name> — v<Previous> — SUPERSEDED.md` (or `None — initial release`)
- **Revision Scope:** <One concise sentence covering this release only.>
- **Scope Fence:** Owns <single primary axis>. Never contains <explicit exclusions>.

## 1. Pain Point Prevented
<2–4 sentences naming the exact failure mode this document prevents.>
```

### 12.2 Tier 1 Starter Layout (Combined Role Charter & Ops)

Self-contained file in `Governance/`, paired with §12.8.A (if §9 is enabled at Tier 1, add a Mobility Tags subsection from §9):

```markdown
# <Project> — <Role> Charter & Ops — v1.0 — CURRENT

- **Status:** CURRENT | **Date:** <DD Month YYYY> | **Owner:** <Role>
- **Predecessor:** `None — initial release`
- **Revision Scope:** Initial Tier 1 solo charter and operating rules.
- **Scope Fence:** Owns role identity, voice, boundaries, human gates, change authority, lanes, write safety, and protocol triggers. Never contains stacked history or full task protocols.

## 1. Pain Point Prevented
Prevents cold-session drift, unapproved actions, governance bloat, and silent file corruption in a solo workspace.

## 2. Jurisdiction & Hard Exclusions
- **Owns:** <Exact responsibilities>
- **Never Does:** <Explicit boundaries and forbidden actions>

## 3. Human-Facing Voice & Persona
<Natural, readable prose for talking to the human operator—zero compressed agent shorthand.>

## 4. Human-Approval Gates
<Exact actions requiring explicit human sign-off before execution.>

## 5. Change Authority & Operating Rules
- **Change Authority:** Edit this Charter or any protocol only on explicit human approval of the specific change. Substantive changes (rules, gates, lanes, triggers, thresholds, boundaries) publish `vX.(Y+1) — CURRENT.md` and move the prior file intact to `Provenance/` renamed `SUPERSEDED`, leaving one `CURRENT.md` per name; fix spelling or formatting in place.
- **Live State Only:** Overwrite changed rules in place; never stack changelogs, addenda, examples, or open lists.
- **Lowest-Layer Diagnosis:** Fix one-off slips or bad inputs directly; propose governance changes only for recurring structural flaws.
- **Holds:** On a missing, contradictory, or ambiguous source, hold only the affected item, finish unaffected work, and ask the human—never improvise.
- **Graduation Signal:** When a second permanent role is needed, or live governing files exceed ~5 and current state turns ambiguous, recommend graduation to the human; never self-graduate.

## 6. Lanes, Writes & Task-Triggered Protocols
- **Write Lanes:** <Approved domain lanes>; `Artifact Storage/` for general working outputs.
- **Write Gate:** Confirm approval -> minimal write -> readback (path, UTF-8 content, raw carrier) -> archive predecessor on version bumps. Keep governing files <= <ceiling>.
- **Cloud Writes:** Expand lazy drive/file tools first; upload raw `text/markdown` unmodified (never auto-converted doc stubs) and confirm raw carrier by readback.
- **Slice-Only References:** <Paths, or None> — search first, read <= <slice> per read.
- **Inputs & Runtime:** Convert PDFs/binaries once to clean UTF-8 text; keep DBs, indexes, venvs, and scratch in `.runtime/`.
- **Hygiene:** Create `Provenance/` on first version bump and `_RECYCLE_BIN/` on first soft-delete; never hard-delete.
- **Protocol Triggers:** Load from `Protocols/` only when matched below; adding a row is a substantive change made before creating the protocol.
  - *None*
```

### 12.3 Role Charter Template (Tier 2 & Tier 3)

```markdown
# <Project> — <Role> Charter — v<X.Y> — CURRENT

- **Status:** CURRENT | **Date:** <DD Month YYYY> | **Owner:** <Role>
- **Predecessor:** `None — initial release`
- **Revision Scope:** Initial role charter.
- **Scope Fence:** Owns <Role>'s jurisdiction, write lanes, durable voice, and hold gates. Never contains system-wide routing, write mechanics, or multi-role choreography.

## 1. Pain Point Prevented
Prevents jurisdiction overlap, unauthorized cross-lane edits, and voice flattening by <Role>.

## 2. Jurisdiction, Write Lanes & Hard Exclusions
- **Owns:** <Exact substantive decisions and responsibilities>
- **Write Lanes:** `<Exact folders/files this role may create or edit>`
- **Hard Exclusions:** <What this role never edits, approves, or executes>

## 3. Durable Voice & Human Communication
<Natural human-facing persona—zero compressed agent shorthand.>

## 4. Escalation & Hold Conditions
<Exact conditions requiring an immediate hold on dependent work and escalation to the human or custodian.>
```

### 12.4 System Charter Blueprint (Tier 2+)
H2 sections: (1) Pain Point Prevented; (2) Front-Door Role, Role Routing Table (one clause per role: decision class -> owner; detail stays in Role Charters) & Registry Custody (§3); (3) Human Gates, Change Authority (§4.3), Firewalls, Bounded Delegations & Handoff Authorization Gate (§6.7); (4) Three-Register Voice Law (§5); (5) Diagnosis & Deliverable Status (§§6.1–6.2; plus §9 ownership rule if enabled).

### 12.5 Navigation Map Blueprint (Tier 2+)
H2 sections: (1) Pain Point Prevented; (2) Registry-First Resolution, Pinned-Source Fallback, Host Locators & Conflict Hold (§4.6); (3) Topology: control plane, lanes with owners, inboxes, provenance, `_RECYCLE_BIN/`, `.runtime/` (§§3–3.1); (4) Boot, Role Selection & Fast-Path Order (§§7.1–7.3); (5) Slice-Only References & Retrieval Guardrails (§4.8, §8). Load triggers live only in the Registry.

### 12.6 File Mutation Standard Blueprint (Tier 2+)
H2 sections: (1) Pain Point Prevented; (2) Commit Routing (§3.3, §§4.2, 4.5); (3) Authoring, Versioning & Naming (§§4.0–4.1, 4.3–4.4, 4.8–4.9); (4) Write Gate & Cloud Procedure (§4.7); (5) Release Checklist & Hygiene (§10; include §12.13 checks as a manual checklist until a linter exists); (6) *Tier 2 only (migrate to `Transport Standard` at Tier 3):* Schema Retry, Isolation, Pinning & Inbox Contract (§4.5, §§6.4–6.6, §12.9).

### 12.7 Single-Release Canonical Registry (Tier 2+)

```markdown
# <Project> — Canonical Registry — v<X.Y> — CURRENT

- **Status:** CURRENT | **Date:** <DD Month YYYY> | **Owner:** <Custodian Role or Human Operator>
- **Predecessor:** `Provenance/<Project> — Canonical Registry — v<Previous> — SUPERSEDED.md` (or `None — initial release`)
- **Revision Scope:** <One concise sentence covering this release only.>
- **Scope Fence:** Sole live index and sole load-trigger home for governing files and standing references. Never contains entrypoints, transient artifacts, rule summaries, or release history.

| Functional Role | Version | Exact Path / Cloud Locator | Owner | Load Trigger (<= 120 chars) |
| :--- | :--- | :--- | :--- | :--- |
| System Charter | v1.0 | `Governance/<Project> — System Charter — v1.0 — CURRENT.md` | <Custodian> | Always (Turn 2 boot) |
| Navigation Map | v1.0 | `Governance/<Project> — Navigation Map — v1.0 — CURRENT.md` | <Custodian> | Always (Turn 2 boot) |
| File Mutation Standard | v1.0 | `Governance/<Project> — File Mutation Standard — v1.0 — CURRENT.md` | <Custodian> | Always (Turn 2 boot) |
| <Role> Charter | v1.0 | `Governance/Roles/<Project> — <Role> Charter — v1.0 — CURRENT.md` | <Role> | Always for <Role> (Turn 2 boot) |
| <Protocol Name> | v1.0 | `Protocols/<Project> — <Protocol Name> — v1.0 — CURRENT.md` | <Role> | Task-triggered: <condition> |
```

### 12.8 Host Entrypoint Hook (All Tiers) & Thin Agent Skill (Tier 2+)

**A. Host Entrypoint Hook** (root instruction file on local hosts, or Pinned Launcher Prompt on cloud/chat hosts; keep only the boot line matching the active tier and host):

```markdown
# <Project> — Workspace Rails
- Authoritative state lives on disk, never in chat memory. Write raw UTF-8 `.md` (never auto-converted cloud doc stubs) and verify every write by readback. Quote paths literally in shell commands; filenames contain spaces and em dashes.
- **Boot (Tier 1):** Before acting, read the sole `<Project> — <Role> Charter & Ops — v*.* — CURRENT.md` in `Governance/`; if none or several match, stop and ask the human.
- **Boot (Tier 2+):** Work as the role the human names (if none, <act as <front-door role> | ask which role>). <Skill host: Invoke `<skill dir>/<role>/SKILL.md`. | Non-skill host: Read the sole `Canonical Registry` in `<Governance Root>` on Turn 1, then batch-read that role's Turn 2 startup files as listed.>
```

**B. Thin Agent Skill** (`<skill dir>/<role>/SKILL.md`; match host frontmatter from §2 Step 1; `<= 60 lines / 4,000 bytes`; zero fenced code blocks in the generated file):

```markdown
---
name: <role>
description: <One sentence: who this role is and when to invoke it.>
---
# <Role> — Entrypoint Skill

- **Role:** <One-sentence identity and jurisdiction>
- **Hard Exclusions:** <What this role never edits or executes>
- **Governance Root:** `<Governance/ or cloud folder locator>`

## Bootstrap (2-Turn Batched Load)
1. **Turn 1:** Read the sole `Canonical Registry` in `<Governance Root>`.
2. **Turn 2 (one parallel batch):** Resolve paths strictly via the Registry (hold on mismatch) and read `System Charter`, `<Role> Charter` (owns durable voice), `Navigation Map`, `File Mutation Standard`, and Registry-triggered files; list `Inboxes/<role>/` and read items only when task-relevant or requested.
3. **Task-Triggered Only:** Load nothing else unless its Registry trigger matches the task.

## Bounded Subagent Fast-Path (Include at Tier 3, or Tier 2 With Subagents)
Parent-dispatched subagents only (never human-started sessions): given exact task-input paths with line ranges (or extractor output), skip Turn 1 and load in one turn only `<Role> Charter`, the pinned task guide, the target schema (if required), `File Mutation Standard` (when writing files; omit for read-only audits), and the passed inputs.
```

### 12.9 Async Handoff Envelope & Deterministic Closure (Tier 2+)

**Path:** `Inboxes/<role>/<YYYY-MM-DD> — <From> to <To> — <Short Topic>.md` (inside the recipient's inbox). Senders only create files; the recipient alone edits `Status:`.
**Statuses:** `OPEN` (awaiting action) | `RESPONSE` (recipient needs sender input: file a reply handoff in the sender's inbox with `Reply To:` set, mark this item `RESPONSE`, and flip it to `RESOLVED` once the final deliverable or superseding handoff lands) | `BLOCKED` (needs a human ruling, §6.4) | `RESOLVED` (deliverable or reply incorporated; drained per §10). Zero receipt files.

```markdown
# Handoff: <Short Action Title>
- **From:** <Sender Role> | **To:** <Recipient Role> | **Date:** <YYYY-MM-DD>
- **Status:** OPEN
- **Reply To:** <Original handoff filename, or None>
- **Target Paths:** `<Exact relative paths or locators>`
- **Action Requested:** <Concrete directive authorized under the System Charter handoff gate>
- **Acceptance Criteria:** <Deliverable path and verification check>
```

### 12.10 Checkpoint Control Blocks, Default-Deny Extractor & Closure (Tier 3)

**Path:** `Checkpoints/<run_id> — CHECKPOINT.md`. `Human Summary` never restates or contradicts control-block values.
* **Default-Deny Extractor (`Tooling/extract_context.py` + `Tooling/profiles.json`):** `profiles.json` maps profiles to `allow`/`deny` arrays (`{"profiles": {"cold_auditor": {"allow": ["control:run_contract"], "deny": ["control:upstream_brief"]}}}`). `extract_context.py --checkpoint <path> --profile <role>` outputs **only** allow-listed `json control:<name>` blocks—stripping `Human Summary`, prose, and unlisted or denied blocks. **Fail-Closed:** Exit non-zero with zero stdout on an unknown profile, `allow`/`deny` overlap, a missing allow-listed block, or invalid JSON.
* **Closure:** When terminal acceptance finishes with `blocking_defects: 0` and `human_gate_required: false`, set `phase_completed: "CLOSED"`, verify by readback, and move intact to `Checkpoints/Archive/`.

````markdown
## Human Summary
<Plain-English status and any human decision needed. Do not duplicate JSON fields below.>

## Machine Control Blocks
```json control:run_contract
{
  "run_id": "<unique-run-id>",
  "phase_completed": "<phase-name>",
  "next_phase": "<next-phase-name-or-NONE>",
  "model_id": "<explicit-verified-model-id-or-HOST_DEFAULT>",
  "pinned_sources": ["<Governance/Project — Protocol — vX.Y — CURRENT.md>"],
  "substantive_stage": "CANDIDATE",
  "publication_state": "READBACK-VERIFIED",
  "acceptance_state": "UNREVIEWED",
  "blocking_defects": 0,
  "human_gate_required": false
}
```

```json control:upstream_brief
{
  "author_notes": "<Upstream planning context stripped automatically before cold audit>"
}
```
````

### 12.11 Transport Standard Blueprint (Tier 3)
H2 sections: (1) Pain Point Prevented; (2) Inbox Contract & Closure (§6.7, §12.9); (3) Subagent Fast-Path & 2-Retry Schema Repair (§§4.5, 6.3, 6.5, 7.3); (4) Phase Relays, Zero-Summary Launch Envelope & Host Fallback (§§6.4–6.6, 7.4); (5) Checkpoints, Default-Deny Extraction & Archive Closure (§12.10).

### 12.12 Execution Protocol Blueprint (Any Tier)
H2 sections: (1) Pain Point Prevented; (2) Entry Prerequisites & Pinned Inputs (role pointers only; zero hardcoded companion versions); (3) Sequential Phase Choreography (stated **once**: inputs, dispatches, blocking gates, exit criteria); (4) Fail-Closed & Human Escalation Triggers (human gates + §6.4 hold recording); (5) Terminal Closure (§12.10 at Tier 3; deliverable status update at Tiers 1–2).

### 12.13 Declarative Linter Specification (`Tooling/lint_governance.py`)

Generate a sub-2-second validator enforcing seven deterministic checks:

1. **Registry–Disk Integrity (Host-Aware):** Every Registry row resolves on disk (local hosts) or carries a non-empty locator (cloud hosts); every governing file on disk (other than the Registry itself) has exactly one Registry row; exactly one `CURRENT.md` exists per `<Project> — <Document Name>` stem.
2. **No Hardcoded Companion Versions:** Governing files and entrypoints contain zero `vX.Y` strings naming another file—exempting the Registry and each file's own title and `Predecessor:` line.
3. **Single-Read Ceiling:** Every governing file, registered standing reference, and entrypoint stays `<= <ceiling>`, except standing references explicitly allowlisted as `slice-only` in linter config.
4. **Thin-Skill Hygiene:** Every `SKILL.md` carries the host-required frontmatter, contains zero fenced code blocks, and stays `<= 60 lines` and `<= 4,000 bytes` (configurable).
5. **Checkpoint Schema & Profile Check:** Every `json control:<name>` block in active `Checkpoints/` validates against `Tooling/schemas/`; `Tooling/profiles.json` has zero `allow`/`deny` overlap and denies restricted upstream blocks to cold-auditor profiles.
6. **Header & Registry Hygiene:** Every governing file carries all six §12.1 header fields; the Registry `Revision Scope:` is one sentence and every `Load Trigger` cell is `<= 120 characters`.
7. **Ghost References & `.runtime/` Isolation:** Governing files and entrypoints reference no `SUPERSEDED`, `RETIRED`, or `Provenance/` filename outside their own `Predecessor:` line; no database, vector index, venv, cache, or temp file exists outside `.runtime/`.
