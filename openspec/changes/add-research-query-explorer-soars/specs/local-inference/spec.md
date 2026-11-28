## ADDED Requirements

### Requirement: LI01 Local Ollama contract
RQE SHALL use Ollama loopback as its sole mandatory local inference runtime and validate chat, embedding and model identity capabilities; deterministic planning and lexical retrieval remain available on failure.

#### Scenario: LI01-01 Structured chat output is malformed
- **WHEN** structured chat output is malformed
- **THEN** one bounded repair may be attempted, followed by deterministic fallback.

#### Scenario: LI01-02 Embedding dimensions or values are invalid
- **WHEN** embedding dimensions or values are invalid
- **THEN** the vector is rejected and lexical retrieval remains usable.

### Requirement: LI02 GPU-aware scheduling
RQE SHALL serialize its own local model stages under a machine lock, bound context and batch sizes, measure actual VRAM/offload and avoid unloading other applications' models.

#### Scenario: LI02-01 Two RQE runs request inference simultaneously
- **WHEN** two RQE runs request inference simultaneously
- **THEN** the shared resource manager prevents concurrent model residency induced by RQE.

#### Scenario: LI02-02 A GPU is busy or inference encounters OOM
- **WHEN** a GPU is busy or inference encounters OOM
- **THEN** a single bounded adaptation is attempted, then documented CPU/template/baseline fallback; other processes are untouched.

### Requirement: LI03 Reproducible model provenance
Each local inference result SHALL record model digest, runtime, prompt and relevant decoding or embedding parameters; replay MUST use persisted results rather than assuming deterministic inference.

#### Scenario: LI03-01 A model digest or embedding configuration changes
- **WHEN** a model digest or embedding configuration changes
- **THEN** a separate embedding space is used or rebuilt atomically; stale capabilities and relevant approvals are invalidated.

### Requirement: LI04 System One capability discovery
The runtime SHALL verify native ordinal scoring, response mapping, candidate identity, actual context, batch limits, model identity and resource behavior before accepting a local System One provider.

#### Scenario: LI04-01 An Ollama endpoint returns only a scalar or confidence without a documented four-level distribution
- **WHEN** an Ollama endpoint returns only a scalar or confidence without a documented four-level distribution
- **THEN** the provider is not accepted as native SOARS scoring.

#### Scenario: LI04-02 A verified decision artifact passes singleton and multi-candidate probes
- **WHEN** a verified decision artifact passes singleton and multi-candidate probes
- **THEN** a capability record contains observed response format, model digest, latency and resource limits.
