## ADDED Requirements

### Requirement: CL01 Strict configuration
RQE SHALL validate versioned configuration with safe defaults, user settings, restricted project overrides and bounded CLI overrides; untrusted project settings MUST NOT elevate privileges or budgets.

#### Scenario: CL01-01 A project override enables external sharing or changes a provider endpoint without authorization
- **WHEN** a project override enables external sharing or changes a provider endpoint without authorization
- **THEN** validation rejects it before dispatch.

#### Scenario: CL01-02 An unknown field or invalid schema version is supplied
- **WHEN** an unknown field or invalid schema version is supplied
- **THEN** a typed configuration error is returned.

### Requirement: CL02 Typed research request
The CLI SHALL validate strict versioned requests, preserve the original question and immutable constraints, assign safe run identifiers, and default unknown sensitivity to restricted handling.

#### Scenario: CL02-01 A query planner attempts to remove a constraint
- **WHEN** a query planner attempts to remove a constraint
- **THEN** the controller rejects or labels the proposed exploratory variant; original constraints remain intact.

#### Scenario: CL02-02 A task identifier contains path traversal
- **WHEN** a task identifier contains path traversal
- **THEN** the identifier is rejected or safely isolated; no path outside owned storage is touched.

### Requirement: CL03 Operational command contract
RQE SHALL expose the documented setup, doctor, research, resume, replay, corpus, benchmark, usage and maintenance commands with machine-readable status and stable exit semantics.

#### Scenario: CL03-01 Doctor runs without explicit network permission
- **WHEN** doctor runs without explicit network permission
- **THEN** only read-only local diagnostics occur.

#### Scenario: CL03-02 A bounded run returns usable evidence after a provider failure
- **WHEN** a bounded run returns usable evidence after a provider failure
- **THEN** the CLI returns partial/degraded status and exit code 5, with a reason.

#### Scenario: CL03-03 A valid offline run completes
- **WHEN** a valid offline run completes
- **THEN** exit code 0 is returned without claiming online retrieval.

### Requirement: CL04 Structured evidence report
The CLI SHALL emit versioned JSON and human-readable Markdown with query lineage, ranked sources, verified spans, gaps, contradictions, budgets, stop reasons and effective runtime/ranking mode.

#### Scenario: CL04-01 A run is completed or partially completed
- **WHEN** a run is completed or partially completed
- **THEN** both report formats identify actual evidence and limitations, and never fabricate success.

#### Scenario: CL04-02 The model uses CPU fallback
- **WHEN** the model uses CPU fallback
- **THEN** the report records actual offload and degraded status.
