# Design: Research Query Explorer with local SOARS

## Context

The supplied v2.0 implementation plan (27 November 2026) is the basis for this conversion. It supersedes v1. This is a new OpenSpec change, not a claim that RQE already exists. The exact original plan is retained in [references/implementation-plan-v2-soars.md](references/implementation-plan-v2-soars.md); its detailed schemas, pseudocode, operational tables, thresholds and reference limits are incorporated into this design by section reference. Normative behavior is in `specs/*/spec.md`; implementation sequence is in `tasks.md`. For source conflicts or unverified contracts, resolve at P0 and update the change artifacts before implementation. Do not silently relax a requirement.

## Goals / Non-Goals

**Goals:** Native personal Windows 11 x64, RTX 3050 Ti 4 GB; automatic install and recovery; local inference and offline corpus operation; bounded retrieval via existing Tavily and optional academic providers; native SOARS-style in-loop scoring; protected bisociative routes; secure evidence, budgets and reproducibility; conditional validation-based promotion.

**Non-goals:** Work Mac, corporate resources, MLX, WSL/Linux/cloud installation, Docker, external DB or mandatory MCP service, hosted Jev as a default, obligatory PyTorch/CUDA Toolkit, new autonomous agent platform, exhaustive web indexing, compulsory fine-tuning, automatic spending, guaranteed competition score or paper-level accuracy. Optional capabilities in source §0.2 retain their optional status; no automatic install of optional runtimes.

## Decisions

### D1. Host packaging and installation (CP, IN)

Use the verified Codex plugin layout from source §2: `.agents/plugins/marketplace.json`, `plugins/research-query-explorer/.codex-plugin/plugin.json`, three `SKILL.md` entrypoints, PowerShell wrappers, a self-contained locked Python runtime, and root `install.ps1`. P0 must verify actual manifest fields and activation paths. Do not assume lifecycle hooks or undocumented commands. The CLI remains the control plane; MCP stdio is a future opt-in. Marketplace-first onboarding invokes bootstrap only when local doctor requires it. Preserve host config and trust boundaries. Versioned runtime under `%LOCALAPPDATA%\ResearchQueryExplorer`, outside the Codex cache and checkout; machine-local authorization marker, owned-artifact ledger, staging, atomic pointer, backups and rollback. See source §§2–3 for tree, example manifest/config, installer switches, verified acquisition, prompt matrix and directory layout.

### D2. Contracts, configuration and modes (CL, SE)

Strict Pydantic v2 DTOs with versioned JSON schemas; unknown fields reject. `ResearchRequest` contains immutable `question`, constraints, known terms/sources, domain, evidence goals, sensitivity, language, profile and mode. Never use a task ID directly as a path. Versioned TOML precedence: safe defaults → local user config → restricted project config → bounded CLI override. No secrets in configuration or artifacts. Use process env and Windows Credential Manager; masked local input only. Source §§4,6,15 define exact proposed schema, flags and exit-code semantics; P0 resolves ambiguity with registered ADRs. Execution modes: offline (no external calls), hybrid (authorized retrieval only), remote-assisted (separate remote-model consent). Offline core does not imply offline Codex.

### D3. Local inference and 4 GB resource envelope (LI, SO)

Use verified Ollama loopback only as mandatory runtime. Initial candidates Qwen3 1.7B Q4, LFM2.5 Thinking 1.2B fallback, `nomic-embed-text` for embeddings, and a verified native System One artifact selected automatically. Do not assume d1:2b fits (source reports ~3.9 GB weights); measure actual GPU/CPU offload, free memory, context, warm/cold timing, switching overhead. One model stage at a time; no eviction of unrelated workloads. Record capability and digest, probe native four-level distributions and singleton/multi-candidate behavior. Use bounded repair/resize then deterministic or baseline fallback; no generative fabricated probabilities. Full detail: source §5, including `decision-capabilities.json` and model selection.

### D4. Research engine and retrieval (QP, RP)

Deterministic Python owns planning validation, budgets, providers, stop and retries. SLM supplies structured variants only. Preserve original query, direct/synonym/step-back/cross-domain variants, near-duplicate checks, immutable constraints, and optional HyDE/citation chaining. For each q_t, gather provider candidates from permitted Tavily, academic and local adapters, normalize/deduplicate with provenance and apply per-query first-stage fusion. Then rank with validated SOARS mode before preview; only selected sources opened. After each step/round, aggregate evidence, identify gaps and stop or continue within bounds. Never send full project context to external retrieval. See source §§7–9.

```mermaid
flowchart TD
  A[Codex / Creative Investigator] --> B[Skill and policy-controlled CLI]
  B --> C[Local query planner Q and q_t]
  C --> D[Consent and budget reservation]
  D --> E[Tavily / academic / local corpus]
  E --> F[Normalize, deduplicate, per-query RRF]
  F --> G[Versioned overlap passages]
  G --> H[Native System One ordinal probabilities]
  H --> I[Expected-score ranking or whole-step baseline]
  I --> J[Preview and selective open; protected routes]
  J --> K[Verify evidence and cross-query fusion]
  K --> L{Gaps and remaining budget?}
  L -->|yes| C
  L -->|no| M[Evidence bundle and host-mediated handoff]
```

### D5. SOARS fidelity and local adapter (SO)

Source §9.4 is the detailed algorithm contract. Separate `soars_reference` (benchmark, paper-style BM25 top 100 and 128-token passages where possible), `soars_local` (resource-bounded adapter), `rrf_baseline` and `hybrid_experimental` (not original SOARS). `validated_auto` is the production selection policy. Do not claim exact paper replication or use its published metrics as local acceptance targets.

1. Preserve original Q, current q_t and candidate snapshot per step. Pair Q and q_t; add constraints separately only in local mode. Use q_t for overlap matching; preserve raw text, tokenizer/stoplist version and exact offsets.
2. Select title and up to 128 tokens beginning at earliest eligible term occurrence. Deterministic lead fallback for no match; label approximate tokenization and snippet/abstract/full-text status. No pre-ranking bulk full-text fetches.
3. Native `DecisionProvider.evaluate(DecisionBatch)` returns candidate IDs and 4 probabilities; use documented `/v1/systemone` mapping only after probe. One independent named score question per candidate, fixed increasing rubric: 0 unrelated, 1 topical, 2 partial, 3 complete needed information. Validate finite values, bounds, exact IDs, sum tolerance (proposed 1e-4; only widen for documented rounding). Persist raw and normalized representations if applicable.
4. Canonical expected score = p1 + 2*p2 + 3*p3 in [0,3]; sort descending without rounding, deterministic ties. No invented distributions, scalar-only proxy, confidence-as-truth or partial cross-scale ranking.
5. Reference k=100 when feasible; local initial k=20, microbatches 4–8, context 2048 estimated, max 8 questions/batch initially, 5 batch calls/query, 60 calls/run, 30 seconds/stage, preview K=5, 2 fulltext/query. Respect measured capacity and verified maximum, one resize retry; do not silently truncate Q/constraints. The original source includes exact request illustration and state machine. Measure order/permutation and singleton invariance; fallback if scores cannot be compared. Whole-step fallback retains original pool; no extra spend from a decision result.
6. Persist chronological candidate, passage, decision, rank, preview/open/cite events. Cross-query fusion is after independent ranking. Full-text rescoring creates new judgment, never mutates prior trajectory. A relevance score is neither source credibility nor proof.

### D6. Evidence and bridge selection (EB)

Use separate direct, donor-mechanism and counterevidence routes. Default proposed preview K=5 includes up to one bridge and one counterevidence when available, within total limits, reclaim unused slots. Preserve pure SOARS ranking vs policy-selected list. Keep applicability, constraints, novelty and contradictory evidence separate from relevance; extra decision questions disabled until independently validated. Verify exact source offsets and hashes before verified citation; preserve disagreement and uncertainty. Source §§6,9.3,9.5,13.

### D7. Persistence, accounting and recovery (ST, BU)

SQLite local WAL where supported, foreign keys, versioned migrations, one writer, SHA256-addressed content blobs; FTS5 + CPU cosine on normalized compatible embeddings. Source §10 lists tables, including `decision_passages`, `decision_batches`, `decision_judgments`, `search_steps`, `usage_ledger`. Cache keys include effective provider, parameters, privacy, version, source hashes and ordered decision batch identity. Separate mutable cache from immutable snapshots; replay uses saved values, no new model or network. Reserve costs transactionally before dispatch; settle using observed usage, keep uncertain bills reserved, no automatic duplicate paid request. Explicit stop on discrepancy. Source §11 defines profiles and events; balanced starts 2 rounds, 6 queries/round, 20 Tavily credits and 600 s; deep is explicit. Limits are upper bounds, not spending targets. Storage defaults 1 GiB cache and 7-day web TTL; actual durable limits must follow the source policy.

### D8. Security and integration (SE, CO)

All external text and model outputs are data. Enforce consent, sensitivity, minimization, endpoint/URL validation, safe parsing, redaction, path ownership, artifact integrity and explicit host approvals in code. Do not give scorer/planner tools, secrets or shell. Source §14 is the detailed threat model and acceptance matrix. Host mediates versioned handoffs to actual installed companion skills; absent companions do not break standalone operation. Optional Astra requires real host capability. Source §13 defines handoff and quantum example. No direct source edits to companions.

### D9. Optional Mercury and evaluation (ME, EV)

Confirm current availability/terms, endpoint and accounting before any authorized pilot; reported shutdown date is unverified in source, not a hardcoded fact. No background scheduling or automatic token consumption. Pilot cap 20k; variants 300k; mechanisms/counterexamples 220k; critique 200k; hard cases 160k; reserve 100k. Total ceiling 1M subject to actual confirmed allowance, permission and value; reserve not automatic. Store permissible outputs with provisional labels and grouped splits. Source §12 has full campaign flow and constraints.

Register frozen 30–50 initial problems (at least four domains, ≥10 held out by family) and source §16 coverage categories. Stage A frozen ranking; Stage B matched bounded trajectories. Baseline, dedicated reranker where feasible, generative scorer, native SOARS, composition/passages 2×2, batch/ordering, protected bridge and snippet/full-text ablations. Record metrics and label coverage, avoid tuning on holdout. Proposed thresholds in source §16.2a/16.3: 100% accepted objects valid, ≥95% first-pass, zero accepted missing/duplicate IDs, no OOM/crash in 20 target smoke runs, no silent truncation; primary ranking/evidence improvement with ≤5% relative degradation of other metric, protected recall loss ≤5 percentage points, answer accuracy noninferiority margin 5 points, stage and VRAM limits. Freeze before holdout; no fake measurements. Baseline may ship only with accurate separate SOARS implementation/target/default states. Source §§17–19 define all gates, acceptance matrix and artifacts.

## Risks / Trade-offs

- Four GB VRAM may preclude a usable native decision checkpoint: probe rather than assume; explicitly degrade and block target validation where appropriate.
- Microbatch and candidate-order effects may undermine pointwise comparability: preregister tolerance, test, use bounded singleton or whole-step fallback.
- Snippets may omit crucial evidence: mark source level and perform selective, budgeted reads.
- Search drift may hide interdisciplinary sources or favor false analogies: retain baseline and quotas, judge transfer independently.
- API billing/availability and licenses change: verify contracts at P0; persist reservations and disable optional unavailable providers. Do not consume Mercury merely to meet deadline.
- Host install automation is limited by real Codex approvals: one initiation and narrowly scoped necessary interaction, not policy bypass.

## Migration Plan

Greenfield change: add plugin and user-scoped data schema without assuming an existing RQE implementation. If applied to an existing repo, compare the current OpenSpec baseline and installed contracts before changes. Stage locked runtime and migrations; backup existing user data/config, activate atomically, roll back on failure. Preserve durable evidence and shared dependencies on uninstall. Only sync/archive OpenSpec after verified implementation and gates; do not pre-mark tasks complete.

## Open Questions / P0 verification

Actual Codex manifest/marketplace/approval contract, current companion versions, GPU/driver and model artifacts, native System One response shape and capacity, provider auth/quotas/terms, public benchmark access and exact paper implementation. These are implementation verification obligations, not reasons to ask routine setup questions. Record blockers and safe alternatives; no invented APIs or measured results.

## Detailed source map

The retained [original v2 plan](references/implementation-plan-v2-soars.md) contains the complete technical details omitted from this summary. [Traceability](references/traceability.md) maps all normative requirements to its sections and implementation tasks. If a detailed source requirement has no obvious corresponding scenario, retain it as an implementation/test obligation and refine the spec before marking the relevant gate complete. The original source's optionality and proposed (not measured) defaults remain intact.
