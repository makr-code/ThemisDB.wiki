<!-- wiki-page: Architecture-MODULE-ARCHITECTURE-INDEX | source: docs/architecture/MODULE_ARCHITECTURE_INDEX.md | source_class: secondary | source_weight: 60 | generated: 2026-09-23T14:02:04Z | themisdb: 1.9.0-beta -->
> **Navigation:** [[Home|Home]] > Architecture

# ThemisDB Module Architecture Index

**Version:** 1.0  
**Last Updated:** 2026-04-06  
**Status:** Complete

---

## Overview

Each `src/<module>/` directory contains an `ARCHITECTURE.md` file that documents its
design, components, data flows, integration points, configuration, and security
considerations. This file is the index of those per-module guides.

For the overall system architecture see the root [`ARCHITECTURE.md`](https://github.com/makr-code/ThemisDB/blob/develop/ARCHITECTURE.md).
For the source directory inventory see [[`SOURCE_DIRECTORY_GUIDE.md`|Architecture-SOURCE-DIRECTORY-GUIDE]].

---

## Module Architecture Guides

### Core Infrastructure

| Module | Guide | Status |
|---|---|---|
| `src/base/` | [[ARCHITECTURE.md|Module-base-Architecture]] | Base classes, module loader |
| `src/utils/` | [[ARCHITECTURE.md|Module-utils-Architecture]] | Shared utilities: audit, PII, HKDF, cron, SIMD |
| `src/core/` | [[ARCHITECTURE.md|Module-core-Architecture]] | ConcernsContext, logger, error handling |
| `src/config/` | [[ARCHITECTURE.md|Module-config-Architecture]] | Configuration management |
| `src/themis/` | [[ARCHITECTURE.md|Module-themis-Architecture]] | Main orchestration, edition manager |

### Storage & Persistence

| Module | Guide | Status |
|---|---|---|
| `src/storage/` | [[ARCHITECTURE.md|Module-storage-Architecture]] | RocksDB wrapper, MVCC, BlobDB, key schema |
| `src/cache/` | [[ARCHITECTURE.md|Module-cache-Architecture]] | Multi-level cache, TieredCacheManager |
| `src/transaction/` | [[ARCHITECTURE.md|Module-transaction-Architecture]] | ACID, SAGA, 2PC, branch/merge |
| `src/temporal/` | [[ARCHITECTURE.md|Module-temporal-Architecture]] | Bitemporal, time-travel queries |
| `src/timeseries/` | [[ARCHITECTURE.md|Module-timeseries-Architecture]] | Gorilla compression, TSStore, continuous aggregation |

### Query & Processing

| Module | Guide | Status |
|---|---|---|
| `src/query/` | [[ARCHITECTURE.md|Module-query-Architecture]] | AQL parser, cost-based optimizer, execution engine |
| `src/aql/` | [[ARCHITECTURE.md|Module-aql-Architecture]] | AQL NL-to-query, BPMN, process mining |
| `src/analytics/` | [[ARCHITECTURE.md|Module-analytics-Architecture]] | OLAP, NLP, graph analytics |
| `src/metadata/` | [[ARCHITECTURE.md|Module-metadata-Architecture]] | Schema catalog, INFORMATION_SCHEMA, statistics |

### Index & Search

| Module | Guide | Status |
|---|---|---|
| `src/index/` | [[ARCHITECTURE.md|Module-index-Architecture]] | Vector (HNSW/IVF), B-tree, graph, spatial, inverted |
| `src/search/` | [[ARCHITECTURE.md|Module-search-Architecture]] | Hybrid BM25+vector, RRF, LLM reranker |
| `src/geo/` | [[ARCHITECTURE.md|Module-geo-Architecture]] | Geospatial: PostGIS-compatible ST_* functions |
| `src/graph/` | [[ARCHITECTURE.md|Module-graph-Architecture]] | Property graph, BFS/DFS/PageRank, BPMN |

### LLM & AI

| Module | Guide | Status |
|---|---|---|
| `src/llm/` | [[ARCHITECTURE.md|Module-llm-Architecture]] | LLM inference, paged KV-cache, LoRA, grammar, vision |
| `src/rag/` | [[ARCHITECTURE.md|Module-rag-Architecture]] | RAG pipeline, hybrid retrieval, multi-judge evaluation |
| `src/prompt_engineering/` | [[ARCHITECTURE.md|Module-prompt-engineering-Architecture]] | Prompt lifecycle, A/B testing, auto-optimization |
| `src/training/` | [[ARCHITECTURE.md|Module-training-Architecture]] | Auto-labeling, LoRA training, graph enrichment |
| `src/acceleration/` | [[ARCHITECTURE.md|Module-acceleration-Architecture]] | CUDA/OpenCL/Metal GPU compute backends |
| `src/gpu/` | [[ARCHITECTURE.md|Module-gpu-Architecture]] | GPU lifecycle, VRAM management |

### Server & API

| Module | Guide | Status |
|---|---|---|
| `src/server/` | [[ARCHITECTURE.md|Module-server-Architecture]] | HTTP/gRPC/WS/MQTT/PG wire, 40+ handlers |
| `src/api/` | [[ARCHITECTURE.md|Module-api-Architecture]] | Client-side API wrappers |
| `src/network/` | [[ARCHITECTURE.md|Module-network-Architecture]] | Binary wire protocol, TLS, QoS |
| `src/voice/` | [[ARCHITECTURE.md|Module-voice-Architecture]] | Voice assistant, Whisper STT, voice-to-AQL |

### Security & Auth

| Module | Guide | Status |
|---|---|---|
| `src/auth/` | [[ARCHITECTURE.md|Module-auth-Architecture]] | JWT, OIDC, RBAC, MFA, session |
| `src/security/` | [[ARCHITECTURE.md|Module-security-Architecture]] | AES-256-GCM, HSM/Vault, RBAC, RLS, PII, zero-trust |
| `src/governance/` | [[ARCHITECTURE.md|Module-governance-Architecture]] | Policy engine, compliance, AI ethics |

### Distributed Systems

| Module | Guide | Status |
|---|---|---|
| `src/sharding/` | [[ARCHITECTURE.md|Module-sharding-Architecture]] | Raft/Gossip/Paxos, SAGA, ShardRepairEngine |
| `src/replication/` | [[ARCHITECTURE.md|Module-replication-Architecture]] | Leader-follower Raft, WAL shipping, PITR |
| `src/cdc/` | [[ARCHITECTURE.md|Module-cdc-Architecture]] | Change Data Capture, SSE, Kafka, webhooks |

### Observability

| Module | Guide | Status |
|---|---|---|
| `src/observability/` | [[ARCHITECTURE.md|Module-observability-Architecture]] | Prometheus, OpenTelemetry, profiler, alerting |
| `src/performance/` | [[ARCHITECTURE.md|Module-performance-Architecture]] | Cycle metrics, WiscKey, Cicada, LIRS, NUMA |

### Data Integration

| Module | Guide | Status |
|---|---|---|
| `src/ingestion/` | [[ARCHITECTURE.md|Module-ingestion-Architecture]] | Multi-source data ingestion pipeline |
| `src/importers/` | [[ARCHITECTURE.md|Module-importers-Architecture]] | Format importers: CSV, JSON, Parquet, XML |
| `src/exporters/` | [[ARCHITECTURE.md|Module-exporters-Architecture]] | Format exporters: CSV, JSON, Parquet, Arrow |
| `src/content/` | [[ARCHITECTURE.md|Module-content-Architecture]] | Binary content: PDF, DOCX, images, STT |

### Extensibility & Lifecycle

| Module | Guide | Status |
|---|---|---|
| `src/plugins/` | [[ARCHITECTURE.md|Module-plugins-Architecture]] | Plugin loading, Ed25519 signing, hot-plug |
| `src/scheduler/` | [[ARCHITECTURE.md|Module-scheduler-Architecture]] | Cron scheduler, hybrid retention manager |
| `src/updates/` | [[ARCHITECTURE.md|Module-updates-Architecture]] | Hot-reload, schema migration, canary rollout |
| `src/chimera/` | [[ARCHITECTURE.md|Module-chimera-Architecture]] | Chimera benchmark and evaluation |

---

## How to Use These Guides

1. **New contributors** – start with `ARCHITECTURE.md` (root), then read the guides for
   the modules you are working on.
2. **Feature development** – check the module guide for the target module to understand
   how the component fits in, what interfaces to implement against, and how to test.
3. **Bug investigation** – the Data Flow section of each guide traces the path of a
   request; use it to identify which component handles a given operation.
4. **Cross-module changes** – the Integration Points table in each guide lists what a
   module depends on and what consumes it.

---

## Guide Conventions

Each `ARCHITECTURE.md` follows this structure:

1. **Overview** – what the module does
2. **Design Principles** – key architectural decisions
3. **Component Architecture** – key files and a component diagram
4. **Data Flow** – how data moves through the module
5. **Integration Points** – what the module depends on and exposes
6. **Threading & Concurrency Model** – how concurrency is handled
7. **Performance Architecture** – key optimization techniques
8. **Security Considerations** – security properties and threats
9. **Configuration** – key configuration parameters
10. **Error Handling** – how errors are handled
11. **Known Limitations & Future Work** – open items
12. **References** – links to READMEs, docs, papers

---

*Last updated automatically by the architecture guide generation process.*


---

_ThemisDB 1.9.0-beta_ · [[Home]] · [[Module-Index]] · [GitHub](https://github.com/makr-code/ThemisDB) · [Issues](https://github.com/makr-code/ThemisDB/issues)
