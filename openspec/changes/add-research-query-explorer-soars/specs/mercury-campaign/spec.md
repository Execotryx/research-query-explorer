## ADDED Requirements

### Requirement: ME01 Optional temporary provider
Mercury SHALL remain disabled by default and independent of core operation; any invocation requires verified endpoint/model/terms, explicit remote consent, approved token limits and confirmed availability.

#### Scenario: ME01-01 Mercury is disabled, expired, unavailable or unauthorized
- **WHEN** mercury is disabled, expired, unavailable or unauthorized
- **THEN** no request is sent and local operation remains functional.

#### Scenario: ME01-02 The operator has confirmed a service cutoff and it is reached
- **WHEN** the operator has confirmed a service cutoff and it is reached
- **THEN** mercury calls are disabled automatically; no alternate unverified endpoint is used.

### Requirement: ME02 Budgeted campaign
An optional Mercury benchmark campaign SHALL begin with an authorized bounded pilot, cap total use by the verified remaining allowance and approved allocation, and persist checkpoints; reserve tokens MUST NOT be consumed automatically.

#### Scenario: ME02-01 The pilot shows poor schema validity or low added retrieval value
- **WHEN** the pilot shows poor schema validity or low added retrieval value
- **THEN** the campaign stops or is revised within approval instead of consuming the remaining allowance.

#### Scenario: ME02-02 A token accounting field is missing or ambiguous
- **WHEN** a token accounting field is missing or ambiguous
- **THEN** large-scale generation is blocked until a defensible accounting method exists.

### Requirement: ME03 Durable and lawful evaluation artifacts
Campaign outputs SHALL preserve provenance, grouped splits, noisy-label status and verified permitted retention/use; they MUST NOT be treated as scientific truth or training data without appropriate rights.

#### Scenario: ME03-01 Mercury supplies relevance labels or query variants
- **WHEN** mercury supplies relevance labels or query variants
- **THEN** they are tagged as provisional and independently checked where required.

#### Scenario: ME03-02 Terms do not permit the proposed retention or reuse
- **WHEN** terms do not permit the proposed retention or reuse
- **THEN** the disallowed operation is skipped and reported; core release is unaffected.
