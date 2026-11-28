# Tasks

Execute in order unless explicitly noted. All tasks are open. Check off only after evidence exists; optional unavailable features remain explicitly skipped with rationale in `IMPLEMENTATION_STATUS.md`. Gates and exact source details: [v2 plan §§16–20](references/implementation-plan-v2-soars.md). No paid calls, machine changes or repository publication without the relevant authorization.

## 1. P0 — Verify contracts and register decisions

- [ ] 1.1 Inspect authorized Windows/RTX target and actual Codex version; record compatibility matrix and deferred evidence if hardware inaccessible. [CP01, IN01, LI04]
- [ ] 1.2 Verify official manifest, marketplace, onboarding, plugin discovery and activation/approval route; record ADRs. [CP02, CP03, CP04]
- [ ] 1.3 Verify Ollama runtime and candidate model tags, digests, licenses, native System One contract, memory constraints and paper reference/local deviations. [LI01, LI02, LI03, LI04, SO02, SO03, SO04, SO06]
- [ ] 1.4 Verify Tavily and academic API auth, limits and billing, Mercury status/terms, and provider contract versions without unauthorized paid calls. [RP01, RP02, BU01, BU02, ME01]
- [ ] 1.5 Register threat model, trust boundaries, data sensitivity, install sources and privacy/budget ADRs. [SE01, SE02, SE03, SE04, SE05]
- [ ] 1.6 Register test protocol, frozen task registry/splits, rubrics, comparison arms, resource and quality promotion thresholds before holdout. [EV01, EV02, EV03, EV04]
- [ ] 1.7 Inspect actual companion versions/contracts and host-mediated Astra availability; document optional blockers. [CO01, CO02]
- [ ] 1.8 G0: collect version matrix, ADRs 0001–0005, threat model, sample request and test protocol; verify no work-machine resource and no assumed contracts. [CP01, EV05]

## 2. P1 — Package skeleton and contracts

- [ ] 2.1 Create manifest/marketplace, bundled research/setup/benchmark skills, wrappers and documented package tree; validate schema and Unicode path behavior. [CP02, CP03, CP04]
- [ ] 2.2 Implement versioned configuration, strict DTOs, CLI command/exit-code contracts, doctor JSON and typed errors; unimplemented commands must not report success. [CL01, CL02, CL03, CL04]
- [ ] 2.3 Define DecisionProvider, DecisionBatch, DecisionJudgment, capabilities and SearchStep contracts; add schema fixtures and mocked native provider. [LI04, SO04, SO06, SO10]
- [ ] 2.4 Create Python 3.12 pyproject, reviewed uv.lock, reproducible test environment and package checks; add initial README/security policy. [SE05]
- [ ] 2.5 G1: validate discoverability or record host-deferred status, CLI start, schemas, safe defaults and no unrelated config changes. [CP02, CL03, EV05]

## 3. P2 — Installer, recovery and credentials

- [ ] 3.1 Build PowerShell preflight, machine marker, verified dependency/model resolver, locked runtime staging and smoke-test hooks. [IN01, IN02, IN03]
- [ ] 3.2 Implement owned-resource ledger, atomic activation, backups, rollback, repair and safe uninstall. [IN04]
- [ ] 3.3 Implement noninteractive/offline/WhatIf flows, exact necessary prompts, credential manager and masked local entry; no secret in transcript. [IN05, IN06, SE02]
- [ ] 3.4 Integrate supported host registration/onboarding and exact approval action; preserve existing config. [CP03, CP04]
- [ ] 3.5 Exercise installer tests for clean/reuse/interrupted/failed/repair/uninstall, dry run and offline cache; check no global security changes. [IN01, IN02, IN03, IN04, IN05, IN06, SE05]
- [ ] 3.6 G2: collect mock installer evidence and real Windows evidence if available; defer target-only gate explicitly to G9. [EV05]

## 4. P3 — Local inference and decision provider

- [ ] 4.1 Implement Ollama chat/embed/ps contracts, prompt versioning, schema repair, deterministic fallback, embedding dimension/finite validation. [LI01, LI03]
- [ ] 4.2 Implement shared GPU lock, serialized stages, safe model lifecycle, bounded OOM/timeout, hardware diagnostics and resource telemetry. [LI02]
- [ ] 4.3 Implement native ordinal adapter, exact documented response mapping, probabilities and expected-score canonical calculation; reject malformed and fabricated distributions. [LI04, SO04, SO05]
- [ ] 4.4 Implement deterministic batch packing, singleton/permutation probes, bounded resize, complete-pool fallback and no remote fallback. [SO06, SO07, SO08]
- [ ] 4.5 Wire automatic model selection/probe, measured offload and capability records into bootstrap; invalidate stale approval. [IN03, LI04]
- [ ] 4.6 G3: run target smoke and capability checks or mark hardware blocked; persist actual measurements, pass contract fixtures and prove no external requests in local mode. [EV05, LI02, SO04]

## 5. P4 — SQLite and local retrieval

- [ ] 5.1 Implement versioned migrations, content-addressed blobs, safe write ordering, backup/restore and orphan recovery. [ST01]
- [ ] 5.2 Implement FTS5, versioned embeddings, CPU cosine, safe import and lexical fallback; seed public fixture corpus. [RP03, LI03]
- [ ] 5.3 Implement cache keys, immutable snapshots, checkpoint/resume/replay and separate durable evidence retention. [ST02, ST03]
- [ ] 5.4 Implement versioned passage/decision/search-step tables, candidate identities and raw/fused rank provenance. [SO03, SO10, RP04]
- [ ] 5.5 Implement maintenance commands with safe retention and explicit destructive confirmation. [ST04]
- [ ] 5.6 G4: test offline fixture retrieval, migrations/restore, safe query parsing, exact spans, deterministic ranking and replay. [EV05, RP03, ST03]

## 6. P5 — External adapters and budget ledger

- [ ] 6.1 Implement persistent transactional reservation/reconciliation and shared caps; test unknown outcome, concurrency, retry and discrepancy cases. [BU01, BU02, BU03]
- [ ] 6.2 Implement consent, sensitivity and payload policies, allowlisted networking, safe extraction and redaction before provider dispatch. [SE01, SE02, SE04]
- [ ] 6.3 Implement Tavily search/extract, explicit parameters, cache, usage mapping and typed failures; mock all contracts before optional authorized live smoke. [RP01]
- [ ] 6.4 Implement academic adapters/citation edges with access limits, normalization and honest source-level metadata. [RP02, RP04]
- [ ] 6.5 Expose usage/diagnostic events and provider health, actual/reserved/unknown accounting. [BU04]
- [ ] 6.6 G5: collect budget and fault evidence; run small authorized Tavily smoke when possible, mark unavailable optional providers and required live blocker accurately. [EV05, RP01, BU02]

## 7. P6 — Research engine and SOARS in-loop

- [ ] 7.1 Implement original-query baseline, structured strategies, constraints, validation, dedup and deterministic fallback. [QP01, QP02]
- [ ] 7.2 Add optional HyDE and citation chaining behind flags, with no synthetic citations and normal policy boundary. [QP03]
- [ ] 7.3 Build per-query pool and RRF, compose Q+q_t, deterministic overlap/lead passage extraction before previews; preserve exact offsets. [RP04, SO01, SO02, SO03]
- [ ] 7.4 Integrate native batch scoring and expected rank, bounded stage control, complete-pool fallback and validated mode selection. [SO04, SO05, SO06, SO07, SO08, SO09]
- [ ] 7.5 Add selective extraction, protected bridge/counterevidence quota, separate applicability and verified evidence, pure vs policy order and chronological event trace. [EB01, EB02, EB03, EB04, SO10]
- [ ] 7.6 Implement bounded iterative gap analysis, cross-query fusion, checkpoint/stop/resume, structured JSON/Markdown report and handoff. [QP04, ST03, CL04]
- [ ] 7.7 Verify every dispatch respects policy; add hostile evidence fixtures and budget fault tests. [SE03, BU01]
- [ ] 7.8 G6: frozen two-round run, partial resume, exact spans, ordinal scoring, chronological preview/open ordering, offline/hybrid distinction and replay pass. [EV05, SO01, SO08, SO10]

## 8. P7 — Companion skills and real Codex UX

- [ ] 8.1 Implement verified discovery/versioned handoff and bounded host orchestration; no direct modifications to companions. [CO01, CO02]
- [ ] 8.2 Test actual Codex research/setup/benchmark skill invocation from fresh session, onboarding and standalone fallback. [CP02, CP03, CP04]
- [ ] 8.3 Test actual Creative Investigator and Academic Research handoff where available; optional Astra via verified capability only. [CO02]
- [ ] 8.4 G7: record real host and available companion evidence; explicitly mark unverified integration or missing host as blocked. [EV05, CO01]

## 9. P8 — Optional Mercury campaign (parallel after P1/P3 contracts)

- [ ] 9.1 Implement isolated optional adapter, verify service status, terms, endpoint, model, cutoff, permissions and usage schema before any request. [ME01, BU01, SE01]
- [ ] 9.2 Register public tasks, grouped splits, caps and allowed retention; implement checkpoint/export and noisy-label provenance. [ME02, ME03, EV01]
- [ ] 9.3 Run approved bounded pilot only if available; compare schema/diversity/retrieval value and actual token usage before any further authorized campaign. [ME02]
- [ ] 9.4 Test disabled/expired/401/timeout/unknown accounting and offline behavior; export permitted artifacts, leave reserve untouched unless explicitly authorized. [ME01, ME02, ME03]
- [ ] 9.5 G8: record optional evidence or SKIPPED_OPTIONAL with reason; never block core because Mercury is unavailable. [EV05, ME01]

## 10. P9 — Evaluation, target acceptance and release

- [ ] 10.1 Run frozen replay comparison with matched candidates, registered 2×2 composition/passage ablations, singleton/microbatch/order checks and optional comparators. [EV01, EV02, EV03]
- [ ] 10.2 Run matched bounded trajectory and bridge/counterevidence evaluations, with approved live cap; calculate independent evidence/answer quality, calibration and resource metrics. [EV02, EV03, EB02]
- [ ] 10.3 Apply frozen holdout promotion criteria; record SOARS_IMPLEMENTED, SOARS_TARGET_VALIDATED, SOARS_DEFAULT_APPROVED or SOARS_EXPERIMENTAL independently; retain safe default if gate fails. [EV04, SO09]
- [ ] 10.4 Run adversarial/security, privacy, dependency and license audit; verify no policy bypass or secret disclosure. [SE01, SE02, SE03, SE04, SE05]
- [ ] 10.5 Run actual RTX 3050 Ti GPU and Codex session tests, 20 bounded target smoke runs, clean install/rerun/repair/uninstall; record actual resource and failure evidence. [IN04, LI02, CP04, EV05]
- [ ] 10.6 Build ZIP package and SHA256, SBOM, README/runbook, changelog, ADRs, benchmark artifacts and IMPLEMENTATION_STATUS.md with commit and gate evidence. [EV06]
- [ ] 10.7 G9: check G0–G7 mandatory evidence, actual target and security/budget gates; report optional G8 state, quality status and blockers; no RELEASE_READY without actual target evidence. [EV05, EV06]
- [ ] 10.8 Verify implementation against specs and all applicable scenarios; sync/archive only after approved completion, no implicit push/publication. [EV06]
