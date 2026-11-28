## ADDED Requirements

### Requirement: ST01 Durable versioned storage
RQE SHALL use local SQLite migrations, transactional metadata, content-addressed blobs, safe paths and exact version references; data MUST survive runtime upgrade.

#### Scenario: ST01-01 An interrupted write creates an unreferenced blob
- **WHEN** an interrupted write creates an unreferenced blob
- **THEN** the recovery process preserves committed data and cleans only eligible orphans after reference checks.

#### Scenario: ST01-02 A schema migration fails
- **WHEN** a schema migration fails
- **THEN** the prior database remains recoverable from the verified backup.

### Requirement: ST02 Cache and snapshots
RQE SHALL separate expiring cache from immutable research snapshots; cache keys MUST include effective provider, scope, request and model/batch/selector configuration where relevant.

#### Scenario: ST02-01 A model digest or ordered scoring batch changes
- **WHEN** a model digest or ordered scoring batch changes
- **THEN** the previous decision cache is not incorrectly reused.

#### Scenario: ST02-02 An expired web cache entry is needed for replay
- **WHEN** an expired web cache entry is needed for replay
- **THEN** the immutable snapshot is used without refreshing the web.

### Requirement: ST03 Resume and offline replay
RQE SHALL checkpoint completed work and resume only compatible runs; replay MUST avoid external calls and reproduce recorded artifacts apart from explicitly identified runtime metadata.

#### Scenario: ST03-01 A research run is interrupted after some judgments and paid requests
- **WHEN** a research run is interrupted after some judgments and paid requests
- **THEN** resume reuses compatible completed work and does not retry unknown billed outcomes.

#### Scenario: ST03-02 The network is disabled
- **WHEN** the network is disabled
- **THEN** replay reproduces stored ranks and evidence with zero external requests.

### Requirement: ST04 Corpus maintenance and retention
RQE SHALL bound cache/storage and support import, export, backup, restore and safe deletion; durable evidence MUST NOT be silently deleted to free cache space.

#### Scenario: ST04-01 Durable storage is exhausted
- **WHEN** durable storage is exhausted
- **THEN** the controller stops and requests an explicit retention or relocation decision if needed.

#### Scenario: ST04-02 A destructive operation is requested
- **WHEN** a destructive operation is requested
- **THEN** a preview and necessary confirmation precede deletion.
