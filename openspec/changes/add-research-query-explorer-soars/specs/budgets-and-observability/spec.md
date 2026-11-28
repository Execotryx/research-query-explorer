## ADDED Requirements

### Requirement: BU01 Transactional budget enforcement
A deterministic controller SHALL reserve bounded cost before every external or metered dispatch and enforce shared run/global limits, deadlines, concurrency, retries and storage caps independently of model output.

#### Scenario: BU01-01 Concurrent requests would jointly exceed a shared cap
- **WHEN** concurrent requests would jointly exceed a shared cap
- **THEN** only reservations fitting the remaining budget can dispatch.

#### Scenario: BU01-02 A model requests additional search beyond the limit
- **WHEN** a model requests additional search beyond the limit
- **THEN** the controller blocks it and records the budget stop.

### Requirement: BU02 Unknown paid outcomes
RQE SHALL distinguish pending, settled, known-failed and unknown-outcome reservations; uncertain billed requests MUST remain reserved until reconciled and MUST NOT be automatically repeated.

#### Scenario: BU02-01 A Tavily request times out after dispatch
- **WHEN** a Tavily request times out after dispatch
- **THEN** its reservation stays unknown and no automatic duplicate paid call is issued.

#### Scenario: BU02-02 Observed usage exceeds the reservation
- **WHEN** observed usage exceeds the reservation
- **THEN** the run stops with a discrepancy and preserves actual and reserved units.

### Requirement: BU03 Bounded profiles
RQE SHALL implement quick, balanced, deep, offline and benchmark profiles with configurable hard limits; deeper and remote-assisted operation cannot bypass user consent or hard caps.

#### Scenario: BU03-01 A project config or CLI profile attempts to exceed authorized global limits
- **WHEN** a project config or CLI profile attempts to exceed authorized global limits
- **THEN** the override is rejected or bounded by the policy.

#### Scenario: BU03-02 Offline profile is selected
- **WHEN** offline profile is selected
- **THEN** all external credit budgets are zero and external dispatch is blocked.

### Requirement: BU04 Local diagnostics and honest accounting
RQE SHALL expose redacted local events and usage with actual, reserved and unknown units, observed latency and resource metrics, effective mode and stop reasons; external telemetry MUST be disabled by default.

#### Scenario: BU04-01 Provider usage is unavailable
- **WHEN** provider usage is unavailable
- **THEN** the report marks it unknown rather than inventing a value.

#### Scenario: BU04-02 A decision path falls back
- **WHEN** a decision path falls back
- **THEN** requested and effective ranking mode and reason appear in the report.
