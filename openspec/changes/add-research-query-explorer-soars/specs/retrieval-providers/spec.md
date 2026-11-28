## ADDED Requirements

### Requirement: RP01 Tavily search and extract
RQE SHALL implement bounded Tavily search and selective extraction with explicit request parameters, normalized results and verified usage accounting; advanced search requires a permitted profile or policy decision.

#### Scenario: RP01-01 An authorized public query is submitted with budget remaining
- **WHEN** an authorized public query is submitted with budget remaining
- **THEN** a search returns normalized title, URL, excerpt, rank and provenance; usage is reconciled.

#### Scenario: RP01-02 A ranked candidate warrants full text
- **WHEN** a ranked candidate warrants full text
- **THEN** only approved selected URLs are extracted within per-run limits.

#### Scenario: RP01-03 Tavily key is invalid or quota exhausted
- **WHEN** tavily key is invalid or quota exhausted
- **THEN** a typed failure is recorded and permitted alternatives are used without repeated prompts.

### Requirement: RP02 Academic provider adapters
RQE SHOULD support arXiv, OpenAlex and Semantic Scholar with provider-specific authentication, rate limits, normalized metadata and citation links; unavailable optional providers MUST be reported honestly.

#### Scenario: RP02-01 An academic provider returns an abstract and DOI
- **WHEN** an academic provider returns an abstract and DOI
- **THEN** metadata and source level are preserved and normalized without inventing full text.

#### Scenario: RP02-02 Credentials or access are missing
- **WHEN** credentials or access are missing
- **THEN** that provider is marked unavailable or SKIPPED_OPTIONAL, without blocking the core workflow.

### Requirement: RP03 Local hybrid retrieval
RQE SHALL support local FTS5 lexical retrieval and compatible semantic embeddings over stored/imported content, with deterministic lexical fallback and safe query parameterization.

#### Scenario: RP03-01 The network is disconnected and the corpus contains a known relevant document
- **WHEN** the network is disconnected and the corpus contains a known relevant document
- **THEN** offline retrieval returns stored evidence without external calls.

#### Scenario: RP03-02 No embedding model is available
- **WHEN** no embedding model is available
- **THEN** fTS5 remains usable with explicit fallback provenance.

### Requirement: RP04 Normalization and fusion
RQE SHALL normalize and deduplicate candidates by verified identifiers, canonical URLs and content hashes, preserve all retrieval provenance, and fuse provider ranks within each query before SOARS.

#### Scenario: RP04-01 Two providers return versions of the same DOI
- **WHEN** two providers return versions of the same DOI
- **THEN** a canonical document links its distinct versions and all retrieval hits.

#### Scenario: RP04-02 Multiple subqueries return candidates
- **WHEN** multiple subqueries return candidates
- **THEN** per-query ranking is retained and cross-query fusion occurs only after independent search-step ranking.
