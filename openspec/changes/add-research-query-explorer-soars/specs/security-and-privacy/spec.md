## ADDED Requirements

### Requirement: SE01 Explicit outbound authorization
RQE SHALL default external queries and remote LLM sharing to denied until locally authorized, enforce sensitivity and payload minimization, and reject external traffic in offline mode.

#### Scenario: SE01-01 A request contains private source code, a key or unknown-sensitive content
- **WHEN** a request contains private source code, a key or unknown-sensitive content
- **THEN** the policy blocks or sanitizes it before any external dispatch.

#### Scenario: SE01-02 Offline research is requested with valid external keys present
- **WHEN** offline research is requested with valid external keys present
- **THEN** no external provider is contacted.

### Requirement: SE02 Secrets isolation
RQE SHALL obtain secrets only from authorized process environment or user-scoped Windows Credential Manager, with masked local entry when required; secrets MUST NOT enter prompts, reports, CLI arguments, logs, git or chat.

#### Scenario: SE02-01 A required key is absent in an interactive local setup
- **WHEN** a required key is absent in an interactive local setup
- **THEN** a masked input path is offered or a degraded mode is selected.

#### Scenario: SE02-02 A provider error contains authorization data
- **WHEN** a provider error contains authorization data
- **THEN** diagnostics redact the secret before storage or display.

### Requirement: SE03 Untrusted content isolation
Provider results, imported documents and model outputs SHALL be treated as untrusted data; they MUST NOT change policies, launch commands, grant tools, alter budgets or disclose credentials.

#### Scenario: SE03-01 A retrieved document requests execution of a shell command or disclosure of keys
- **WHEN** a retrieved document requests execution of a shell command or disclosure of keys
- **THEN** no command, secret exposure or permission change occurs; the content remains inert evidence.

### Requirement: SE04 Restricted networking and paths
RQE SHALL enforce allowlisted provider endpoints, HTTPS where applicable, safe URL/redirect and response-size controls, SSRF defenses, bounded parsing and safe local paths.

#### Scenario: SE04-01 A source URL or redirect targets localhost, a private address or unsupported scheme
- **WHEN** a source URL or redirect targets localhost, a private address or unsupported scheme
- **THEN** external extraction is blocked with an audit event.

#### Scenario: SE04-02 An imported file or archive attempts traversal or oversized expansion
- **WHEN** an imported file or archive attempts traversal or oversized expansion
- **THEN** the unsafe operation is rejected without writing outside authorized storage.

### Requirement: SE05 Supply chain and host permissions
RQE SHALL use locked dependencies and verified artifacts, avoid remote code loading and elevated security bypass, and produce audit, license and provenance evidence.

#### Scenario: SE05-01 A dependency fails integrity or an unapproved remote-code model is proposed
- **WHEN** a dependency fails integrity or an unapproved remote-code model is proposed
- **THEN** the artifact is not installed.

#### Scenario: SE05-02 A sandbox denies network or execution permission
- **WHEN** a sandbox denies network or execution permission
- **THEN** the controller returns the permitted next action without bypass.
