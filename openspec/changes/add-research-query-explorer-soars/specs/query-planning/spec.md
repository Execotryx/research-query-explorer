## ADDED Requirements

### Requirement: QP01 Original query baseline
RQE SHALL retain the verbatim original question and original-query baseline, with query provenance, even when generated variants or providers fail.

#### Scenario: QP01-01 A generated expansion returns invalid JSON or drifts from intent
- **WHEN** a generated expansion returns invalid JSON or drifts from intent
- **THEN** the baseline is still executed where authorized or its explicit unavailable status is recorded.

### Requirement: QP02 Diverse constrained expansion
The planner SHALL produce bounded, distinct direct, synonym/terminology, step-back and cross-domain mechanism variants, preserving mandatory constraints and labeling exploratory variants.

#### Scenario: QP02-01 A technical task contains domain-specific constraints
- **WHEN** a technical task contains domain-specific constraints
- **THEN** accepted non-exploratory variants preserve the intent, while each distinct strategy and parent query is recorded.

#### Scenario: QP02-02 Variants differ only in punctuation or near-duplicate wording
- **WHEN** variants differ only in punctuation or near-duplicate wording
- **THEN** the validator rejects or merges them without inflating diversity.

### Requirement: QP03 Optional HyDE and citation chaining
RQE SHOULD support separately controlled HyDE and citation chaining; hypothetical text MUST NOT be stored or cited as source evidence.

#### Scenario: QP03-01 HyDE is enabled
- **WHEN** hyDE is enabled
- **THEN** generated text is a retrieval aid only and cited sources must resolve independently.

#### Scenario: QP03-02 Citation chaining is enabled
- **WHEN** citation chaining is enabled
- **THEN** new queries enter the same policy, budget and ranking boundary as other searches.

### Requirement: QP04 Iterative bounded research
RQE SHALL run a bounded gap-driven research loop using verified evidence, novelty, budgets, cancellation and stopping criteria; model outputs cannot authorize more work.

#### Scenario: QP04-01 New gaps are detected within remaining budget
- **WHEN** new gaps are detected within remaining budget
- **THEN** the next bounded search round is planned and validated.

#### Scenario: QP04-02 No useful new evidence, limits, cancellation or sufficient verified coverage occurs
- **WHEN** no useful new evidence, limits, cancellation or sufficient verified coverage occurs
- **THEN** the controller stops with recorded reason; no recursive self-research or unbounded loop occurs.
