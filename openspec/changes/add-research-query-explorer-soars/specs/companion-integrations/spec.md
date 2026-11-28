## ADDED Requirements

### Requirement: CO01 Versioned companion discovery
RQE SHALL discover actual supported Creative Investigator and Academic Research skills and host capabilities without assuming a textual namespace is an executable API; it MUST NOT modify their sources without separate authorization.

#### Scenario: CO01-01 A companion is installed with a verified contract
- **WHEN** a companion is installed with a verified contract
- **THEN** the host-mediated handoff records its identity/version and actual outcome.

#### Scenario: CO01-02 A companion is missing or incompatible
- **WHEN** a companion is missing or incompatible
- **THEN** standalone research continues and the integration is marked unavailable.

### Requirement: CO02 Bounded handoff
RQE SHALL expose a versioned request/evidence handoff with provenance and limits; Codex mediates companion invocation and optional Astra critique without unbounded recursion.

#### Scenario: CO02-01 Creative Investigator requests supporting evidence
- **WHEN** creative Investigator requests supporting evidence
- **THEN** rQE returns a compact bundle with source IDs, gaps and constraints, rather than granting direct shell or network access.

#### Scenario: CO02-02 Astra is unavailable
- **WHEN** astra is unavailable
- **THEN** the ordinary workflow completes without false claims of review.
