## ADDED Requirements

### Requirement: EV01 Registered frozen evaluation
RQE SHALL preregister tasks, corpus versions, grouped dev/holdout splits, labels, comparison arms and quality thresholds before tuning; it MUST distinguish frozen replay from live trajectory evaluation.

#### Scenario: EV01-01 The same problem family appears in multiple variants
- **WHEN** the same problem family appears in multiple variants
- **THEN** all variants stay in the same split.

#### Scenario: EV01-02 A public benchmark corpus is inaccessible
- **WHEN** a public benchmark corpus is inaccessible
- **THEN** reference reproduction is marked blocked instead of fabricating results.

### Requirement: EV02 SOARS comparison and ablations
Evaluation SHALL compare matched baseline and local SOARS with available dedicated and generative comparators, composition and passage ablations, singleton/batch checks and bridge-quota variants under fixed conditions.

#### Scenario: EV02-01 A frozen candidate set is used
- **WHEN** a frozen candidate set is used
- **THEN** each arm sees the same candidate set and differences reflect ranking, not retrieval changes.

#### Scenario: EV02-02 A bounded end-to-end comparison is run
- **WHEN** a bounded end-to-end comparison is run
- **THEN** planner, initial conditions, budgets and stopping policies are matched; later query differences are recorded.

### Requirement: EV03 Quality and calibration metrics
Reports SHALL include relevant ranking, evidence, calibration, cross-domain, contradiction, efficiency and resource metrics with label coverage, per-task results and uncertainty; unavailable metrics MUST be marked.

#### Scenario: EV03-01 Labels are incomplete
- **WHEN** labels are incomplete
- **THEN** only defensible pooled or judged metrics are reported with coverage; unbiased recall is not claimed.

#### Scenario: EV03-02 Native probabilities are assessed
- **WHEN** native probabilities are assessed
- **THEN** brier, NLL, ECE and ordinal error are calculated under the registered protocol without asserting vendor calibration.

### Requirement: EV04 Conditional default promotion
SOARS default approval SHALL require matched target hardware and preregistered quality/resource evidence; a lack of improvement MUST retain the safe baseline or verified comparator, with separate implementation, target and default status.

#### Scenario: EV04-01 SOARS fails a registered noninferiority, resource or quality criterion
- **WHEN** sOARS fails a registered noninferiority, resource or quality criterion
- **THEN** it remains experimental with reasons and no default promotion.

#### Scenario: EV04-02 All registered promotion gates pass on untouched holdout and target hardware
- **WHEN** all registered promotion gates pass on untouched holdout and target hardware
- **THEN** only the validated configuration becomes eligible for default selection.

### Requirement: EV05 Target validation and release status
Release readiness SHALL require mandatory gate evidence, actual target Windows GPU and Codex invocation, installation lifecycle, security and budget acceptance; untested hardware/host MUST be labeled not target validated.

#### Scenario: EV05-01 CI passes but the RTX 3050 Ti or real Codex host is unavailable
- **WHEN** cI passes but the RTX 3050 Ti or real Codex host is unavailable
- **THEN** status is IMPLEMENTED_NOT_TARGET_VALIDATED, not RELEASE_READY.

#### Scenario: EV05-02 An optional Mercury, Astra or academic integration is unavailable
- **WHEN** an optional Mercury, Astra or academic integration is unavailable
- **THEN** the release records the optional blocker without misrepresenting test results.

### Requirement: EV06 Release evidence and artifacts
RQE SHALL deliver source, lockfile, installable package, checksums, docs, SBOM/license/audit, benchmark and implementation status artifacts with explicit gate evidence and known failures; no publication or push is implicit.

#### Scenario: EV06-01 A release candidate is prepared
- **WHEN** a release candidate is prepared
- **THEN** artifact contents, checksums, tests and commit provenance are verified and recorded.

#### Scenario: EV06-02 A gate fails
- **WHEN** a gate fails
- **THEN** it stays open or blocked with evidence; no task is marked complete solely on generated claims.
