## ADDED Requirements

### Requirement: CP01 Supported host and target
RQE SHALL run as a native Windows x64 CLI-backed Codex plugin on the explicitly authorized personal machine; it MUST reject unsupported targets before mutation.

#### Scenario: CP01-01 Bootstrap is initiated on the personal Windows target with valid machine authorization
- **WHEN** bootstrap is initiated on the personal Windows target with valid machine authorization
- **THEN** preflight continues and records hardware and host identity.

#### Scenario: CP01-02 Bootstrap runs on macOS, WSL, Linux, cloud Codex, or an unauthorized machine
- **WHEN** bootstrap runs on macOS, WSL, Linux, cloud Codex, or an unauthorized machine
- **THEN** no installation or configuration mutation occurs; a typed blocker is returned.

### Requirement: CP02 Discoverable package
The package SHALL provide a versioned Codex manifest, local marketplace, research, setup and benchmark skills, bundled runtime and lockfile, using the documented host contract verified at P0.

#### Scenario: CP02-01 A supported Codex installation loads the package
- **WHEN** a supported Codex installation loads the package
- **THEN** all three skills are discoverable and their declared entry points resolve within the package.

#### Scenario: CP02-02 The host does not support a proposed manifest field or registration mechanism
- **WHEN** the host does not support a proposed manifest field or registration mechanism
- **THEN** the installer uses a verified supported route or reports the exact blocker without emulating activation.

### Requirement: CP03 Safe invocation and registration
Skill wrappers SHALL resolve bundled paths independently of the current directory and registration SHALL preserve unrelated host configuration and obey host trust and approvals.

#### Scenario: CP03-01 Invocation originates from another directory with spaces or Unicode in the path
- **WHEN** invocation originates from another directory with spaces or Unicode in the path
- **THEN** the CLI resolves and receives the validated request without shell interpolation.

#### Scenario: CP03-02 Existing Codex config contains unrelated entries
- **WHEN** existing Codex config contains unrelated entries
- **THEN** only the authorized plugin entry is merged, validated and backed up.

#### Scenario: CP03-03 Host approval is denied
- **WHEN** host approval is denied
- **THEN** no bypass occurs; the exact necessary action is reported.

### Requirement: CP04 Onboarding and standalone operation
The plugin SHALL support explicit bootstrap and marketplace-first setup, and the standalone CLI MUST remain usable without Codex or companion skills.

#### Scenario: CP04-01 A newly installed skill finds runtime not ready
- **WHEN** a newly installed skill finds runtime not ready
- **THEN** it invokes the documented bootstrap flow, subject to host permissions, rather than assuming install hooks ran.

#### Scenario: CP04-02 Codex or companions are absent
- **WHEN** codex or companions are absent
- **THEN** the standalone runtime works with available providers and reports unavailable integrations.
