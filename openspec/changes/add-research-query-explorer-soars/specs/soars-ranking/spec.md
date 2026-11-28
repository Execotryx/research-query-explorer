## ADDED Requirements

### Requirement: SO01 In-loop ranking boundary
RQE SHALL implement SOARS-style ranking for each search step before candidate previews or selective reads, with the original question and current subquery jointly assessed; reference and local modes MUST be distinguishable.

#### Scenario: SO01-01 SOARS is active for a search step with candidates
- **WHEN** sOARS is active for a search step with candidates
- **THEN** the controller persists the candidate pool and ranks it before surfacing previews or opening full text.

#### Scenario: SO01-02 Multiple queries run in one round
- **WHEN** multiple queries run in one round
- **THEN** each query has an independent ranking trace; later fusion cannot replace the original step rankings.

### Requirement: SO02 Global and local query composition
The scorer SHALL preserve Q verbatim and use Q plus the current q_t; local mode also carries immutable constraints, while reference ablations may omit them and use q_t alone.

#### Scenario: SO02-01 Two subqueries target different mechanisms
- **WHEN** two subqueries target different mechanisms
- **THEN** their scorer state and cache keys differ even if candidates are identical.

#### Scenario: SO02-02 A query is too long for a singleton batch
- **WHEN** a query is too long for a singleton batch
- **THEN** the system rejects that mode or falls back without silently truncating Q or constraints.

### Requirement: SO03 Deterministic relevant passage selection
RQE SHALL select a versioned source passage starting at the earliest eligible term match in q_t, with title separately and a default 128-token window; lead fallback and approximate tokenization MUST be explicit.

#### Scenario: SO03-01 A query term occurs deep in a document
- **WHEN** a query term occurs deep in a document
- **THEN** overlap selects the earliest eligible match and preserves exact source offsets and hash.

#### Scenario: SO03-02 No eligible match exists
- **WHEN** no eligible match exists
- **THEN** a deterministic lead/available-text fallback is recorded.

#### Scenario: SO03-03 Only a snippet or abstract is available
- **WHEN** only a snippet or abstract is available
- **THEN** the passage is marked accordingly and no full-text access is implied.

### Requirement: SO04 Native ordinal relevance
Each candidate SHALL receive native System One probabilities for mutually exclusive levels 0 unrelated, 1 topical, 2 partial information and 3 complete information for the composed query; fabricated generative probabilities MUST NOT qualify.

#### Scenario: SO04-01 A valid response contains probabilities [0.05, 0.15, 0.60, 0.20]
- **WHEN** a valid response contains probabilities [0.05, 0.15, 0.60, 0.20]
- **THEN** the canonical expected score is 1.95 and all probabilities are preserved.

#### Scenario: SO04-02 A candidate ID is missing, duplicated, unknown or probability values are invalid
- **WHEN** a candidate ID is missing, duplicated, unknown or probability values are invalid
- **THEN** the scoring operation is rejected with a typed reason.

### Requirement: SO05 Expected-score ranking
RQE SHALL rank descending by the unrounded expected ordinal value p1 + 2*p2 + 3*p3, using documented deterministic tie-breaking; missing content MUST NOT be interpreted as zero probability.

#### Scenario: SO05-01 Two candidates have the same argmax class but different expected values
- **WHEN** two candidates have the same argmax class but different expected values
- **THEN** their order follows expected value, not argmax or confidence.

#### Scenario: SO05-02 A provider's scalar disagrees with the calculated value beyond registered tolerance
- **WHEN** a provider's scalar disagrees with the calculated value beyond registered tolerance
- **THEN** the mismatch is handled as specified by the validated adapter and recorded; it cannot silently replace the canonical score.

### Requirement: SO06 Pointwise batched decisions
The provider SHALL use independent named ordinal questions bound to opaque candidate IDs in a shared state and respect verified context, question and memory limits; physical batches MUST be auditable.

#### Scenario: SO06-01 Twenty candidates exceed measured single-request capacity
- **WHEN** twenty candidates exceed measured single-request capacity
- **THEN** the controller deterministically partitions them into bounded microbatches and preserves every ID.

#### Scenario: SO06-02 Batch or order effects exceed the registered tolerance
- **WHEN** batch or order effects exceed the registered tolerance
- **THEN** a verified bounded singleton policy or whole-step baseline fallback is used.

### Requirement: SO07 Resource-bound scoring
SOARS SHALL enforce per-query candidate, batch, stage and per-run decision limits, with at most one bounded resize retry; no remote decision fallback is permitted by default.

#### Scenario: SO07-01 A batch overflows context or times out
- **WHEN** a batch overflows context or times out
- **THEN** the controller performs at most the allowed resize/retry or falls back; every attempt counts against limits.

#### Scenario: SO07-02 A candidate pool is empty
- **WHEN** a candidate pool is empty
- **THEN** no decision request is issued and NO_CANDIDATES is recorded.

### Requirement: SO08 Whole-step safe fallback
When native scoring fails or a complete ranking is invalid, RQE SHALL restore the complete original per-query baseline pool rather than mix partial decision scores with incomparable baseline scores.

#### Scenario: SO08-01 One batch succeeds and a later batch returns malformed probabilities
- **WHEN** one batch succeeds and a later batch returns malformed probabilities
- **THEN** the entire step uses its original RRF/baseline order and records the fallback reason.

#### Scenario: SO08-02 The user cancels scoring
- **WHEN** the user cancels scoring
- **THEN** state is checkpointed and no further dispatch occurs.

### Requirement: SO09 Ranking modes and approval
RQE SHALL distinguish rrf_baseline, soars_reference, soars_local and experimental hybrid modes, and validated_auto MUST select only configurations with matching target and quality evidence.

#### Scenario: SO09-01 Local SOARS is implemented but lacks target or holdout evidence
- **WHEN** local SOARS is implemented but lacks target or holdout evidence
- **THEN** production remains on a safe baseline and SOARS is labeled experimental.

#### Scenario: SO09-02 A validated model digest, runtime or relevant hardware profile changes
- **WHEN** a validated model digest, runtime or relevant hardware profile changes
- **THEN** affected default approval is invalidated and must be re-established.

### Requirement: SO10 Search trajectory audit
Each search step SHALL record passage versions, batches, probabilities, rankings, fallback reason and surfaced, previewed, opened and cited events independently.

#### Scenario: SO10-01 Full text is fetched and rescored after preview
- **WHEN** full text is fetched and rescored after preview
- **THEN** a new version and judgment are stored; the initial ranking history is unchanged.

#### Scenario: SO10-02 A replay is requested
- **WHEN** a replay is requested
- **THEN** recorded rankings and events are reconstructed without new inference or network calls.
