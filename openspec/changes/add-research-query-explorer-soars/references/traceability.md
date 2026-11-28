# Traceability: v2 source → OpenSpec → implementation

Source SHA-256: `8e84f83f1149bb5b7c90f78833262dcb322fa39a4371405acdd8ef6413db6952`

Each source section reference points to the exact bundled v2 document. Task identifiers refer to `tasks.md`. All scenarios inherit the source constraints; optional features stay optional.

| Capability | Requirement | Source § | Tasks | Scenarios |
|---|---|---|---|---:|
| codex-plugin | CP01 Supported host and target | 0, 2, 3.2 | 1.1, 1.8 | 2 |
| codex-plugin | CP02 Discoverable package | 2 | 1.2, 2.1, 2.5, 8.2 | 2 |
| codex-plugin | CP03 Safe invocation and registration | 2, 3.1, 13 | 1.2, 2.1, 3.4, 8.2 | 3 |
| codex-plugin | CP04 Onboarding and standalone operation | 2, 3.1, 13 | 1.2, 2.1, 3.4, 8.2, 10.5 | 2 |
| automated-installation | IN01 Preflight and machine isolation | 3.2 | 1.1, 3.1, 3.5 | 2 |
| automated-installation | IN02 Verified dependency acquisition | 3.4 | 3.1, 3.5 | 2 |
| automated-installation | IN03 Automatic model provisioning | 3.4, 5 | 3.1, 3.5, 4.5 | 2 |
| automated-installation | IN04 Idempotent transactional lifecycle | 3.3, 3.5 | 3.2, 3.5, 10.5 | 3 |
| automated-installation | IN05 Minimal interaction | 3.1, 3.6 | 3.3, 3.5 | 3 |
| automated-installation | IN06 Safe installer modes | 3.1, 3.5 | 3.3, 3.5 | 3 |
| configuration-and-cli | CL01 Strict configuration | 4, 6 | 2.2 | 2 |
| configuration-and-cli | CL02 Typed research request | 6 | 2.2 | 2 |
| configuration-and-cli | CL03 Operational command contract | 15 | 2.2, 2.5 | 3 |
| configuration-and-cli | CL04 Structured evidence report | 6, 13, 15, 19 | 2.2, 7.6 | 2 |
| local-inference | LI01 Local Ollama contract | 5.1, 5.2 | 1.3, 4.1 | 2 |
| local-inference | LI02 GPU-aware scheduling | 5.2, 5.3 | 1.3, 4.2, 4.6, 10.5 | 2 |
| local-inference | LI03 Reproducible model provenance | 5.2 | 1.3, 4.1, 5.2 | 1 |
| local-inference | LI04 System One capability discovery | 5.3, 9.4 | 1.1, 1.3, 2.3, 4.3, 4.5 | 2 |
| query-planning | QP01 Original query baseline | 7.1, 16.3 | 7.1 | 1 |
| query-planning | QP02 Diverse constrained expansion | 7.1 | 7.1 | 2 |
| query-planning | QP03 Optional HyDE and citation chaining | 7, 8 | 7.2 | 2 |
| query-planning | QP04 Iterative bounded research | 7.2, 7.3 | 7.6 | 2 |
| retrieval-providers | RP01 Tavily search and extract | 8.1 | 1.4, 6.3, 6.6 | 3 |
| retrieval-providers | RP02 Academic provider adapters | 8.2 | 1.4, 6.4 | 2 |
| retrieval-providers | RP03 Local hybrid retrieval | 8.3, 10 | 5.2, 5.6 | 2 |
| retrieval-providers | RP04 Normalization and fusion | 9.1, 9.2 | 5.4, 6.4, 7.3 | 2 |
| soars-ranking | SO01 In-loop ranking boundary | 1.1, 9.2, 9.4F | 7.3, 7.8 | 2 |
| soars-ranking | SO02 Global and local query composition | 9.4A | 1.3, 7.3 | 2 |
| soars-ranking | SO03 Deterministic relevant passage selection | 9.4B | 1.3, 5.4, 7.3 | 3 |
| soars-ranking | SO04 Native ordinal relevance | 9.4C-D | 1.3, 2.3, 4.3, 4.6, 7.4 | 2 |
| soars-ranking | SO05 Expected-score ranking | 9.4C | 4.3, 7.4 | 2 |
| soars-ranking | SO06 Pointwise batched decisions | 9.4D-E | 1.3, 2.3, 4.4, 7.4 | 2 |
| soars-ranking | SO07 Resource-bound scoring | 5.3, 9.4E | 4.4, 7.4 | 2 |
| soars-ranking | SO08 Whole-step safe fallback | 9.6 | 4.4, 7.4, 7.8 | 2 |
| soars-ranking | SO09 Ranking modes and approval | 1.1, 9.6, 16.2a | 7.4, 10.3 | 2 |
| soars-ranking | SO10 Search trajectory audit | 9.4F, 10, 16.2a | 2.3, 5.4, 7.5, 7.8 | 2 |
| evidence-and-bisociation | EB01 Selective evidence extraction | 9.3, 9.4F | 7.5 | 2 |
| evidence-and-bisociation | EB02 Independent bridge and counterevidence selection | 9.5 | 7.5, 10.2 | 3 |
| evidence-and-bisociation | EB03 Relevance is not validity | 9.3, 9.5 | 7.5 | 2 |
| evidence-and-bisociation | EB04 Evidence bundle and gaps | 6, 9.3, 13 | 7.5 | 1 |
| local-storage | ST01 Durable versioned storage | 10 | 5.1 | 2 |
| local-storage | ST02 Cache and snapshots | 10 | 5.3 | 2 |
| local-storage | ST03 Resume and offline replay | 10, 15 | 5.3, 5.6, 7.6 | 2 |
| local-storage | ST04 Corpus maintenance and retention | 10 | 5.5 | 2 |
| budgets-and-observability | BU01 Transactional budget enforcement | 11 | 1.4, 6.1, 7.7, 9.1 | 2 |
| budgets-and-observability | BU02 Unknown paid outcomes | 11 | 1.4, 6.1, 6.6 | 2 |
| budgets-and-observability | BU03 Bounded profiles | 4, 11 | 6.1 | 2 |
| budgets-and-observability | BU04 Local diagnostics and honest accounting | 11, 15 | 6.5 | 2 |
| security-and-privacy | SE01 Explicit outbound authorization | 0, 4, 14 | 1.5, 6.2, 9.1, 10.4 | 2 |
| security-and-privacy | SE02 Secrets isolation | 4, 14 | 1.5, 3.3, 6.2, 10.4 | 2 |
| security-and-privacy | SE03 Untrusted content isolation | 14 | 1.5, 7.7, 10.4 | 1 |
| security-and-privacy | SE04 Restricted networking and paths | 14 | 1.5, 6.2, 10.4 | 2 |
| security-and-privacy | SE05 Supply chain and host permissions | 3.4, 14, 17 | 1.5, 2.4, 3.5, 10.4 | 2 |
| companion-integrations | CO01 Versioned companion discovery | 13.1 | 1.7, 8.1, 8.4 | 2 |
| companion-integrations | CO02 Bounded handoff | 13.2, 13.3 | 1.7, 8.1, 8.3 | 2 |
| mercury-campaign | ME01 Optional temporary provider | 12.1 | 1.4, 9.1, 9.4, 9.5 | 2 |
| mercury-campaign | ME02 Budgeted campaign | 12.2, 12.3 | 9.2, 9.3, 9.4 | 2 |
| mercury-campaign | ME03 Durable and lawful evaluation artifacts | 12.2, 12.3, 16 | 9.2, 9.4 | 2 |
| evaluation-and-release | EV01 Registered frozen evaluation | 16.1, 16.2 | 1.6, 9.2, 10.1 | 2 |
| evaluation-and-release | EV02 SOARS comparison and ablations | 16.2a | 1.6, 10.1, 10.2 | 2 |
| evaluation-and-release | EV03 Quality and calibration metrics | 16.2, 16.2a | 1.6, 10.1, 10.2 | 2 |
| evaluation-and-release | EV04 Conditional default promotion | 9.6, 16.2a, 16.3 | 1.6, 10.3 | 2 |
| evaluation-and-release | EV05 Target validation and release status | 17, 18, 19 | 1.8, 2.5, 3.6, 4.6, 5.6, 6.6, 7.8, 8.4, 9.5, 10.5, 10.7 | 2 |
| evaluation-and-release | EV06 Release evidence and artifacts | 17, 19 | 10.6, 10.7, 10.8 | 2 |

## Source section coverage

| Original section | Destination |
|---|---|
| 0–1 | proposal, design, CP/IN/LI/SO |
| 2–3 | design D1, CP/IN |
| 4–6 | design D2–D3, CL/LI/SE |
| 7–9 | design D4–D6, QP/RP/SO/EB |
| 10–11 | design D7, ST/BU |
| 12 | design D9, ME |
| 13–14 | design D8, CO/SE |
| 15 | design D2, CL |
| 16–17 | design D9, EV and acceptance tasks |
| 18–20 | tasks P0–P9 and gate evidence; original Codex instruction retained |
| 21 | original references and verification limits retained |
