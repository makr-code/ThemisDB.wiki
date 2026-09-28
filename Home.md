<!-- wiki-page: Home | source: generated:Home | source_class: metadata | source_weight: 20 | generated: 2026-09-28T05:20:03Z | themisdb: 1.9.0-beta -->
# ThemisDB

> High-performance multi-model database with native AI/LLM integration

[![Version](https://img.shields.io/badge/version-2.4.0--alpha-blue)](CHANGELOG.md)
[![License](https://img.shields.io/badge/license-MIT-green)](docs/de/legal/license.md)
[![Status](https://img.shields.io/badge/status-ACTIVE_DEVELOPMENT-orange)](ROADMAP.md)
[![Maturity](https://img.shields.io/badge/maturity-72_sync__19_PC__48_H__2_E__3_T-orange)](ROADMAP.md)
[![Contributing](https://img.shields.io/badge/contributions-welcome-brightgreen)](CONTRIBUTING.md)
[![Build Workflow](https://github.com/makr-code/ThemisDB/actions/workflows/build-mainline.yml/badge.svg?branch=develop)](https://github.com/makr-code/ThemisDB/actions/workflows/build-mainline.yml)
[![Release Workflow](https://github.com/makr-code/ThemisDB/actions/workflows/release-mainline.yml/badge.svg?branch=develop)](https://github.com/makr-code/ThemisDB/actions/workflows/release-mainline.yml)
[![Core LOC](https://img.shields.io/badge/dynamic/json?url=https://raw.githubusercontent.com/makr-code/ThemisDB/develop/.github/badges/lines-of-code.json&query=%24.message&label=Core%20LOC&color=blue)](docs/en/badges/loc.md)

---

| 🚀 Quick Start | 📦 Install | 📖 AQL Guide | 🔧 Module Index | 📋 Changelog | 🗺️ Roadmap | 📑 All Pages |
|---|---|---|---|---|---|---|
| [[Demo-Quickstart]] | [[Training-Pres-04-installation-und-setup]] | [[AQL-Overview]] | [[Module-Index]] | [[Root-Changelog]] | [[Root-Future-Enhancements]] | [[Wiki-Index]] |

---

## What is ThemisDB?

- 🔒 ACID transactions with snapshot isolation (MVCC)
- 🔍 Multi-model: relational, graph, vector, document in one system
- 🚀 High-performance storage engine built on RocksDB
- 🧠 AI-Ready: hybrid search, embedding cache, LLM integration
- 🌐 Distributed: sharding, replication, Kubernetes-ready
- 🛡️ Enterprise security: TLS 1.3, RBAC, encryption, audit logging

## Module Status Snapshot

**72 modules** across the codebase: ✅ 19 Production-Candidate · 🟡 48 Hardening · 🔴 2 Experimental · ⚪ 3 Thin/Placeholder

| Module | Status | Summary |
|--------|:------:|--------|
| [[access_model|Module-access-model-Roadmap]] | ✅ | **Phase 1 Complete:** Unified architecture documented, core  |
| [[analytics|Module-analytics-Roadmap]] | ✅ | Production analytics runtime exists across OLAP, streaming/C |
| [[graph|Module-graph-Roadmap]] | ✅ | Production graph runtime exists across query planning, const |
| [[image_analysis|Module-image-analysis-Roadmap]] | ✅ | Production-ready image analysis with multi-engine support fo |
| [[index|Module-index-Roadmap]] | ✅ | Production index runtime exists across vector/secondary/spat |
| [[llm|Module-llm-Roadmap]] | ✅ | The module provides production-grade LLM runtime surfaces ac |
| [[llm_streaming|Module-llm-streaming-Roadmap]] | ✅ | Production-candidate LLM streaming infrastructure with real- |
| [[network|Module-network-Roadmap]] | ✅ | Production-grade transport and protocol layer with TCP wire  |
| [[observability|Module-observability-Roadmap]] | ✅ | Production observability runtime exists across metrics, trac |
| [[prompt_engineering|Module-prompt-engineering-Roadmap]] | ✅ | Production-capable prompt engineering runtime exists for tem |
| [[query|Module-query-Roadmap]] | ✅ | Production-ready multi-model query stack with parser, optimi |
| [[rag|Module-rag-Roadmap]] | ✅ | Production-grade RAG runtime with retrieval fusion, context  |
| [[replication|Module-replication-Roadmap]] | ✅ | Production-capable replication runtime exists for orchestrat |
| [[server|Module-server-Roadmap]] | ✅ | Production-ready server stack with HTTP/1.1, HTTP/2, HTTP/3, |
| [[sharding|Module-sharding-Roadmap]] | ✅ | Production-capable sharding runtime exists for routing/place |
| [[temporal|Module-temporal-Roadmap]] | ✅ | Production-capable temporal runtime exists for temporal/bite |
| [[training|Module-training-Roadmap]] | ✅ | Production-usable training runtime exists for labeling, enri |
| [[transaction|Module-transaction-Roadmap]] | ✅ | Production-grade transaction stack with ACID lifecycle manag |
| [[acceleration|Module-acceleration-Roadmap]] | 🟡 | Production-grade acceleration runtime with backend selection |
| [[ai|Module-ai-Roadmap]] | 🟡 | Production runtime exists for prompt validation, endpoint in |
| [[api|Module-api-Roadmap]] | 🟡 | Production API adapter surfaces exist for GraphQL, gRPC, Web |
| [[aql|Module-aql-Roadmap]] | 🟡 | Production AQL-assistance surfaces exist across translation, |
| [[auth|Module-auth-Roadmap]] | 🟡 | Production authentication runtime exists across JWT/OIDC, Ke |
| [[base|Module-base-Roadmap]] | 🟡 | Production runtime foundations exist for secure module loadi |
| [[cache|Module-cache-Roadmap]] | 🟡 | Production cache runtime exists across adaptive query cache, |
| [[cdc|Module-cdc-Roadmap]] | 🟡 | Production CDC runtime exists for change capture, buffering, |
| [[chaos|Module-chaos-Roadmap]] | 🟡 | Production-ready in-process fault injection and scheduler su |
| [[chimera|Module-chimera-Roadmap]] | 🟡 | Production adapter runtime (v0.0.47, 96/100 maturity score)  |
| [[config|Module-config-Roadmap]] | 🟡 | Production config runtime exists for path resolution, schema |
| [[content|Module-content-Roadmap]] | 🟡 | Production content runtime exists across ingestion orchestra |
| [[core|Module-core-Roadmap]] | 🟡 | Core runtime foundations are delivered: `ConcernsContext`, o |
| [[distributed_knowledge|Module-distributed-knowledge-Roadmap]] | 🟡 | Production distributed_knowledge runtime exists across capab |
| [[document|Module-document-Roadmap]] | 🟡 | Production document runtime exists across store/manager cont |
| [[ethics_ai|Module-ethics-ai-Roadmap]] | 🟡 | Production-grade ethics_ai runtime exists for profile loadin |
| [[evaluation|Module-evaluation-Roadmap]] | 🟡 | Issue #5643 remains open. The evaluation module is no longer |
| [[execution|Module-execution-Roadmap]] | 🟡 | The execution module has a working bounded scheduler and a w |
| [[exporters|Module-exporters-Roadmap]] | 🟡 | Production exporter runtime exists across format-specific pi |
| [[failover|Module-failover-Roadmap]] | 🟡 | Production failover runtime exists across automatic failover |
| [[geo|Module-geo-Roadmap]] | 🟡 | Production geo runtime exists across CPU/GPU backends, spati |
| [[governance|Module-governance-Roadmap]] | 🟡 | Production governance runtime exists across policy enforceme |
| [[gpu|Module-gpu-Roadmap]] | 🟡 | Production GPU runtime exists across device discovery, alloc |
| [[importers|Module-importers-Roadmap]] | 🟡 | Production importer runtime exists across relational/documen |
| [[ingestion|Module-ingestion-Roadmap]] | 🟡 | Production ingestion runtime exists across multi-source conn |
| [[llm_wiki|Module-llm-wiki-Roadmap]] | 🟡 | - Standalone semantic/wiki module under `src/llm_wiki/` with |
| [[maintenance|Module-maintenance-Roadmap]] | 🟡 | Production maintenance runtime exists for schedule orchestra |
| [[metadata|Module-metadata-Roadmap]] | 🟡 | Production metadata runtime exists across schema discovery,  |
| [[onnx_clip|Module-onnx-clip-Roadmap]] | 🟡 | v0.2.0 — `ONNXClipPlugin` is Production-ready. Full `IImageA |
| [[performance|Module-performance-Roadmap]] | 🟡 | Production performance runtime with comprehensive measuremen |
| [[plugins|Module-plugins-Roadmap]] | 🟡 | Production plugin runtime exists for lifecycle management, m |
| [[process|Module-process-Roadmap]] | 🟡 | Production-capable process modeling runtime with hardened ed |
| [[projects|Module-projects-Roadmap]] | 🟡 | Production-capable project-domain runtime with hardened life |
| [[rpc_grpc|Module-rpc-grpc-Roadmap]] | 🟡 | Production-capable gRPC RPC plugin runtime exists for server |
| [[scheduler|Module-scheduler-Roadmap]] | 🟡 | Production-capable scheduler runtime exists for task lifecyc |
| [[scraper|Module-scraper-Roadmap]] | 🟡 | Production-capable scraper runtime exists for source seeding |
| [[search|Module-search-Roadmap]] | 🟡 | Production-ready search runtime (v2.0.0 GA) with complete bu |
| [[security|Module-security-Roadmap]] | 🟡 | Production-grade security stack with transport/auth/access-c |
| [[storage|Module-storage-Roadmap]] | 🟡 | Production-capable storage runtime exists for durable persis |
| [[tensor|Module-tensor-Roadmap]] | 🟡 | Production-usable tensor runtime exists for tensor index man |
| [[themis|Module-themis-Roadmap]] | 🟡 | Production-usable themis core runtime exists for build ident |
| [[timeseries|Module-timeseries-Roadmap]] | 🟡 | Production-capable timeseries runtime exists for ingest, Gor |
| [[toolbox|Module-toolbox-Roadmap]] | 🟡 | Production-usable toolbox runtime exists for ingestion-orien |
| [[updates|Module-updates-Roadmap]] | 🟡 | Production-usable updates runtime exists for state-machine o |
| [[user_storage_encrypted|Module-user-storage-encrypted-Roadmap]] | 🟡 | Production-usable encrypted user-storage behavior exists for |
| [[utils|Module-utils-Roadmap]] | 🟡 | Production-usable shared utility behavior exists for observa |
| [[vector_search|Module-vector-search-Roadmap]] | 🟡 | Production-candidate vector search infrastructure providing  |
| [[voice|Module-voice-Roadmap]] | 🟡 | Production-grade voice runtime with assistant orchestration, |
| [[whisper|Module-whisper-Roadmap]] | 🟡 | v2.3.0 — Thread-safe. MP3/OGG input via FFmpeg adapter. Stre |
| [[llama_cpp|Module-llama-cpp-Roadmap]] | 🔴 | v2.2.0 — Real `LlamaWrapper` inference wired in behind `THEM |
| [[stable_diffusion|Module-stable-diffusion-Roadmap]] | 🔴 | Core pipeline is operational in stub mode and optional real- |
| [[ai_working|Module-ai-working-Roadmap]] | ⚪ | The `ai_working` module is a documentation-only context and  |
| [[distributed_tensor|Module-distributed-tensor-Roadmap]] | ⚪ | <!-- Status: current | validated: 2026-07-28 --> |
| [[retrieval|Module-retrieval-Roadmap]] | ⚪ | Phase 3 (Issue #5416) delivered: LoRAPackage and PortableAda |

_Full details: [[Module-Index]]_

## Getting Started

```bash
This installs the latest stable Community release as a portable executable.  
After installation `themis_server` is available on the PATH.
```

➡️ Full guide: [[Demo-Quickstart]] · [[Training-Pres-04-installation-und-setup]]

## Hero Articles

Curated entry points for newcomers, research readers, and audit/compliance readers.

➡️ Explore: [[Hero-Index]]

## Architecture Overview

See the [[Module-Index]] for per-module architecture pages.

## Latest Release

## [2.4.0] - 2026-08-13 - GA Release: v2.4.0 General Availability
### Summary

**Status: Ready for Human Release Approval Sign-Off (Section 9 of `docs/governance/GA_PROMOTION_SIGN_OFF.md`)**

All technical gates (A-1 through E-5) **PASS**. All supporting modules (Process Phase 1-6, Failover Phase 2+3, Updates Phase 2-6) production-ready. All security evidence (sanitizer, penetration test) delivered. All deferred items (DEF-01..04) documented. Documentation consolidated. Ready for human release approver to complete governance sign-off.

### Wave A Module Integration Consolidation (2026-08-13)

### Wave A Module Integration Consolidation (2026-08-13)

**Production-Ready Supporting Modules for v2.4.0 GA Promotion:**

_[…see [[Root-Changelog]] for full details]_

➡️ Full history: [[Root-Changelog]]

## Roadmap & Current Focus

**Wave A** — C COMPLETE, Wave D PLANNED** | **REMEDIATED 2026-09-16** | Wave A (runtime relia

**Active work:**
- 🔄 Weiterarbeit priorisiert nach offenem Backlog-Druck + Gate-Relevanz: `acceleration`, `llm_wiki`, `qu
- 🔄 Verbleibende `[I]`/`[P]` bleiben bewusst offen, wenn aktuell kein hinreichender Abschlussnachweis di
- 🔄 Every roadmap status claim with scientific/algorithmic relevance is linked to canonical research sou
- 🔄 Other modules use legacy four-column format; will be expanded on next per-module roadmap sync.
- 🔄 Phase 1-6 execution contract largely complete: implementation closure is broad, but representative-h

➡️ Full roadmap: [[Root-Future-Enhancements]]

## Contributing

Thank you for your interest in contributing to ThemisDB! This document provides guidelines and instructions for contributing.

- [[Root-Contributing]]
- [[Developer-INDEX]]
- [[Branching-Strategy]]

---

_This page is auto-generated on every wiki publish from repository sources. Last generated: 2026-09-28_


---

_ThemisDB 1.9.0-beta_ · [[Home]] · [[Module-Index]] · [GitHub](https://github.com/makr-code/ThemisDB) · [Issues](https://github.com/makr-code/ThemisDB/issues)
