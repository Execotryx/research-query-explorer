## ADDED Requirements

### Requirement: IN01 Preflight and machine isolation
The installer SHALL check OS, machine authorization, GPU, driver, RAM, disk, permissions, host version and existing dependencies before acquiring or changing anything.

#### Scenario: IN01-01 Disk, driver or target authorization is insufficient
- **WHEN** disk, driver or target authorization is insufficient
- **THEN** installation stops or offers a verified safe degraded path with actionable diagnostics.

#### Scenario: IN01-02 Multiple GPUs are present
- **WHEN** multiple GPUs are present
- **THEN** the compatible NVIDIA GPU is selected deterministically or one necessary disambiguation is requested.

### Requirement: IN02 Verified dependency acquisition
The bootstrap SHALL reuse compatible uv, Python 3.12 x64, Ollama and Codex; missing dependencies SHALL be acquired from verified official sources with pinned versions and available integrity evidence.

#### Scenario: IN02-01 Dependencies are absent on an authorized clean machine
- **WHEN** dependencies are absent on an authorized clean machine
- **THEN** the bootstrap acquires only missing required artifacts and runs locked environment synchronization.

#### Scenario: IN02-02 An artifact cannot be authenticated
- **WHEN** an artifact cannot be authenticated
- **THEN** no unverified installer is executed; the missing evidence is reported.

### Requirement: IN03 Automatic model provisioning
The installer SHALL discover compatible local models, verify tags, digests and capabilities, download only required missing artifacts, and run bounded smoke probes.

#### Scenario: IN03-01 Compatible models already exist
- **WHEN** compatible models already exist
- **THEN** they are reused without duplicate downloads.

#### Scenario: IN03-02 The decision model is unsupported or too large
- **WHEN** the decision model is unsupported or too large
- **THEN** a verified compatible alternative or explicit degraded baseline is selected; no cloud fallback occurs.

### Requirement: IN04 Idempotent transactional lifecycle
Installation, repair and upgrade SHALL use versioned user-scoped staging, atomic activation, backups, owned-resource tracking and rollback; uninstall MUST preserve shared dependencies and research data by default.

#### Scenario: IN04-01 The same release is installed twice
- **WHEN** the same release is installed twice
- **THEN** the second run does not duplicate dependencies, models or registrations.

#### Scenario: IN04-02 Upgrade fails before activation
- **WHEN** upgrade fails before activation
- **THEN** previous working runtime and configuration remain available.

#### Scenario: IN04-03 Uninstall uses default options
- **WHEN** uninstall uses default options
- **THEN** only owned package artifacts are removed; user data and shared models remain.

### Requirement: IN05 Minimal interaction
The installer SHALL request input only for unresolved necessary decisions, missing authorized credentials, required host/OS approvals, or destructive or budget-changing actions; noninteractive mode MUST return machine-readable actions instead of blocking.

#### Scenario: IN05-01 All prerequisites and permissions are available
- **WHEN** all prerequisites and permissions are available
- **THEN** installation completes without manual edits or additional questions.

#### Scenario: IN05-02 A Tavily key is missing in noninteractive mode
- **WHEN** a Tavily key is missing in noninteractive mode
- **THEN** local mode remains available and missing credential is reported without waiting for input.

#### Scenario: IN05-03 A required approval is denied
- **WHEN** a required approval is denied
- **THEN** the installer reports NEEDS_USER_ACTION without weakening policies.

### Requirement: IN06 Safe installer modes
Bootstrap SHALL support dry-run, offline, repair, noninteractive and optional-feature controls as defined in the design; it MUST not alter UAC, Defender, firewall, execution policy or unrelated global settings.

#### Scenario: IN06-01 WhatIf is requested
- **WHEN** whatIf is requested
- **THEN** no filesystem mutation or network request occurs.

#### Scenario: IN06-02 Offline install lacks a cached dependency
- **WHEN** offline install lacks a cached dependency
- **THEN** the missing artifact is reported without accessing the network.

#### Scenario: IN06-03 Repair finds a damaged owned runtime
- **WHEN** repair finds a damaged owned runtime
- **THEN** only the affected owned component is repaired and the result is validated.
