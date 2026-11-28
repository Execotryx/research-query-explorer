## ADDED Requirements

### Requirement: EB01 Selective evidence extraction
RQE SHALL open or extract only selected candidates within the approved limits, and verify cited spans against the exact saved document version, offsets and content hash.

#### Scenario: EB01-01 A generated citation references a non-existent source or mismatched span
- **WHEN** a generated citation references a non-existent source or mismatched span
- **THEN** the citation is rejected or marked unverified, never accepted as verified evidence.

#### Scenario: EB01-02 Only snippets are available
- **WHEN** only snippets are available
- **THEN** claims are explicitly limited to those excerpts.

### Requirement: EB02 Independent bridge and counterevidence selection
Local RQE SHALL reserve protected preview/read opportunities for potential cross-domain mechanisms and counterevidence within the total budget, retaining the pure SOARS order separately from policy selection.

#### Scenario: EB02-01 A low lexical-relevance source contains a plausible donor mechanism and a bridge slot exists
- **WHEN** a low lexical-relevance source contains a plausible donor mechanism and a bridge slot exists
- **THEN** the candidate remains available for investigation without claiming confirmed transfer.

#### Scenario: EB02-02 A candidate contradicts the favored hypothesis
- **WHEN** a candidate contradicts the favored hypothesis
- **THEN** the counterevidence route is not suppressed by agreement preference.

#### Scenario: EB02-03 A reserved category has no eligible candidate
- **WHEN** a reserved category has no eligible candidate
- **THEN** unused capacity returns to the general pool.

### Requirement: EB03 Relevance is not validity
RQE SHALL keep relevance, transferability, constraint compatibility, novelty and evidential stance separate; optional decision questions beyond ordinal relevance remain off until validated.

#### Scenario: EB03-01 A highly ranked paper violates a hard constraint
- **WHEN** a highly ranked paper violates a hard constraint
- **THEN** the report records incompatibility rather than declaring it a solution.

#### Scenario: EB03-02 Two sources contradict each other
- **WHEN** two sources contradict each other
- **THEN** both verified spans and unresolved disagreement remain visible.

### Requirement: EB04 Evidence bundle and gaps
RQE SHALL return evidence with citation identifiers, verified or unknown status, applicability, contradictions, gaps and selection rationale; a score alone MUST NOT establish truth or terminate research.

#### Scenario: EB04-01 No verified evidence supports a proposed mechanism
- **WHEN** no verified evidence supports a proposed mechanism
- **THEN** the output states the gap or no-evidence result instead of inventing a conclusion.
