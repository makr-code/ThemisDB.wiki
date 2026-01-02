## ThemisDB Dokumentation

**Version:** 1.3.0 | **Stand:** Dezember 2025

---

### 📋 Schnellstart
- [Übersicht](index)
- [Home](home)
- [Dokumentations-Index](DOCUMENTATION_INDEX)
- [Quick Reference](DOCS_QUICKREF)
- [Sachstandsbericht 2025](THEMIS_SACHSTANDSBERICHT_2025)
- [Features](FEATURES)
- [Roadmap](ROADMAP)
- [Ecosystem Overview](ECOSYSTEM_OVERVIEW)
- [Strategische Übersicht](STRATEGIC_OVERVIEW)

---

### 🏗️ Architektur
- [Architektur Überblick](architecture)
- [Geo-Architektur](GEO_ARCHITECTURE)

---

### 🗄️ Basismodell
- [Base Entity & Keys](base_entity)
- [Pfad-Constraints](path_constraints)
- [Property Graph Modell](property_graph_model)

---

### 💾 Storage & MVCC
- [Geo/Relational Storage](storage-geo_relational_schema)
- [RocksDB Storage](storage-rocksdb_layout)
- [MVCC Design](mvcc_design)
- [Transaktionen](transactions)
- [Time-Series](time_series)
- [Memory Tuning](memory_tuning)
- [Chain of Thought Storage](chain_of_thought_storage)

---

### 📇 Indexe & Statistiken
- [Indexe](indexes)
- [Index-Statistiken & Wartung](index_stats_maintenance)
- [Index Backup](index_backup)
- [Cursor/Pagination](cursor_pagination)

---

### 🔍 Query & AQL
- [Query Engine & AQL](query_engine_aql)
- [AQL Syntax](aql_syntax)
- [Explain & Profile](aql_explain_profile)
- [Rekursive Pfadabfragen](recursive_path_queries)
- [Temporale Graphen](temporal_graphs)
- [Zeitbereichs-Abfragen](temporal_time_range_queries)
- [Semantischer Cache](semantic_cache)
- [Hybrid Queries (Phase 1.5)](hybrid-queries-phase1.5)
- [AQL Hybrid Queries](aql-hybrid-queries)
- [Hybrid Queries README](HYBRID_QUERIES_README)
- [Hybrid Query Benchmarks](HYBRID_QUERY_BENCHMARKS)
- [Subquery Quick Reference](SUBQUERY_QUICK_REFERENCE)
- [Subquery Implementation](SUBQUERY_IMPLEMENTATION_SUMMARY)

---

### 💰 Caching
- [Cache Invalidation Strategy](cache_invalidation_strategy)
- [Caching Data Structures](caching_data_structures)
- [Caching Lookup Patterns](caching_lookup_patterns)

---

### 📦 Content Pipeline
- [Content Pipeline](content_pipeline)
- [Architektur-Details](content_architecture)
- [Ingestion](content-ingestion)
- [JSON Ingestion Spec](ingestion/json_ingestion_spec)
- [Enterprise Ingestion Interface](ENTERPRISE_INGESTION_INTERFACE)
- [Geo-Processor Design](content-geo_processor_design)
- [Image-Processor Design](content-image_processor_design)

---

### 🔎 Suche
- [Hybrid Search Design](search-hybrid_search_design)
- [Fulltext API](search-fulltext_api)
- [Hybrid Fusion API](search-hybrid_fusion_api)
- [Stemming](search-stemming)
- [Performance Tuning](search-performance_tuning)
- [Migration Guide](search-migration_guide)
- [Future Work](search-future_work)
- [Pagination Benchmarks](search-pagination_benchmarks)

---

### ⚡ Performance & Benchmarks
- [Performance & Tuning](performance_benchmarks)
- [Kompression Benchmarks](compression_benchmarks)
- [Kompression Strategie](compression_strategy)
- [Encryption Metrics](encryption_metrics)

---

### 🏢 Enterprise Features
- [Enterprise README](enterprise/README)
- [Scalability Features](ENTERPRISE_SCALABILITY)
- [HTTP Client Pool](HTTP_CLIENT_POOL_COMPLETE)
- [Build Guide](ENTERPRISE_BUILD_GUIDE)
- [Implementation Status](ENTERPRISE_IMPLEMENTATION_STATUS)
- [Final Report](ENTERPRISE_FINAL_REPORT)
- [Integration Analysis](reports/INTEGRATION_ANALYSIS)
- [Enterprise Strategy](performance/ENTERPRISE_SCALABILITY_STRATEGY)

---

### ✅ Qualitätssicherung
- [Quality Assurance](quality_assurance)

---

### 🧮 Vektor & GNN
- [Vektor-Operationen](vector_ops)
- [GNN Embeddings](gnn_embeddings)
- [HNSW Persistenz](hnsw_persistence)

---

### 🌍 Geo Features
- [Geo 3D Games Acceleration](geo_acceleration_3d_games)
- [Geo Execution Plan](geo_execution_plan_over_blob)
- [Geo Feature Tiering](geo_feature_tiering)
- [Geo Research Report MVP](research_postgis_opensearch_h3s2_mvp)

---

### 🛡️ Sicherheit & Governance
- [Security Overview](security/overview)
- [RBAC & Authorization](rbac_authorization)
- [RBAC](RBAC)
- [Policies (MVP)](security/policies)

#### Authentication
- [JWT](auth/jwt)
- [Benutzerverwaltung](guides/guides_user_management)

#### Schlüsselverwaltung
- [Key Management](security/key_management)

#### Verschlüsselung
- [Verschlüsselungsstrategie](encryption_strategy)
- [Verschlüsselungsdeployment](encryption_deployment)
- [Spaltenverschlüsselung](column_encryption)
- [Encryption Next Steps](encryption_next_steps)
- [Multi-Party Encryption](multi_party_encryption)
- [Key Rotation Strategy](key_rotation_strategy)
- [Security Encryption Gap Analysis](security_encryption_gap_analysis)

#### TLS & Certificates
- [TLS Setup](TLS_SETUP)
- [Certificate Pinning](CERTIFICATE_PINNING)

#### PKI & Signatures
- [PKI Integration](pki_integration_architecture)
- [PKI Signatures](pki_signatures)
- [PKI RSA Integration](security/pki_rsa_integration)
- [eIDAS Qualified Signatures](eidas_qualified_signatures)

#### PII Detection
- [PII-Detection](security/pii_detection)
- [PII-Detection Engines](pii_detection_engines)
- [PII Engine Signing](pii_engine_signing)
- [PII API](pii_api)

#### Vault & HSM
- [Vault](VAULT)
- [HSM Integration](hsm_integration)

#### Audit & Compliance
- [Audit Logging](AUDIT_LOGGING)
- [Audit & Retention](security/audit_and_retention)
- [Compliance Audit](compliance_audit)
- [Compliance](compliance)
- [Extended Compliance Features](EXTENDED_COMPLIANCE_FEATURES)
- [Governance-Strategie](compliance_governance_strategy)
- [Compliance-Integration](compliance_integration)
- [Governance Usage](governance_usage)
- [Security/Compliance Review](security/security_compliance_review)

#### Security Audits
- [Threat Model](security/threat_model)
- [Security Hardening Guide](security_hardening_guide)
- [Security Audit Checklist](security_audit_checklist)
- [Security Audit Report](security_audit_report)
- [Security Implementation](SECURITY_IMPLEMENTATION_SUMMARY)

#### Gap Analysis
- [Competitive Gap Analysis](competitive_gap_analysis)

---

### 🚀 Deployment & Betrieb
- [Deployment](deployment)

#### Docker
- [Docker Build](DOCKER_BUILD)
- [Docker Status](DOCKER_STATUS)
- [QNAP Deployment](QNAP_DEPLOYMENT)

#### Observability
- [Tracing](tracing)
- [Prometheus Metrics](observability/prometheus_metrics)
- [Metrics](observability/metrics)

#### Change Data Capture
- [Change Data Capture](change_data_capture)
- [CDC](cdc)

#### Operations
- [Operations Runbook](operations_runbook)
- [Infrastructure Roadmap](infrastructure_roadmap)
- [Horizontal Scaling](horizontal_scaling_implementation_strategy)

---

### 💻 Entwicklung
- [Development README](development/README)
- [Code Quality Pipeline](code_quality)
- [Developers Guide](development/developers)
- [Cost Models](development/cost-models)
- [Todo Liste](development/todo)
- [Tool Todo](development/tool_todo)
- [Core Feature Todo](development/core_feature_todo)
- [Priorities](development/priorities)
- [Implementation Status](development/implementation_status)
- [Roadmap](development/roadmap)
- [Future Work](development/future_work)
- [Next Steps Analysis](development/NEXT_STEPS_ANALYSIS)
- [AQL LET Implementation](development/aql_let_implementation_guide)
- [Development Audit](DEVELOPMENT_AUDIT)
- [Sprint Summary (2025-11-17)](development/sprint_summary_2025-11-17)
- [WAL Archiving](development/wal-archiving)
- [Search Gap Analysis](development/search_gap_analysis)
- [Source Documentation Plan](development/src_documentation_plan)

#### API Implementations
- [Audit API](development/audit_api_implementation)
- [SAGA API](development/saga_api_implementation)
- [Code Audit Mockups/Stubs](development/code_audit_mockups_stubs)

#### Changefeed
- [Changefeed README](development/changefeed/README)
- [Changefeed CMake Patch](development/changefeed/changefeed_cmake_patch)
- [Changefeed OpenAPI](development/changefeed/changefeed_openapi)
- [Changefeed OpenAPI Auth](development/changefeed/changefeed_openapi_auth)
- [Changefeed SSE Examples](development/changefeed/changefeed_sse_examples)
- [Changefeed Test Harness](development/changefeed/changefeed_test_harness)
- [Changefeed Tests](development/changefeed/changefeed_tests)

#### Security Development
- [Security README](development/security/README)
- [Content ZSTD HKDF](development/security/content_zstd_hkdf)
- [PKI-eIDAS](development/pki-eidas)

#### Development Overviews
- [Overview README](development/overviews/README)
- [Consolidated Development Overview](development/overviews/consolidated_development_overview)
- [Feature Status](development/overviews/feature_status_changefeed_encryption)
- [Verification by Area](development/overviews/verification_by_area)

---

### 📄 Publikation & Ablage
- [Publishing](publishing)

---

### 🔧 Admin-Tools
- [Admin Guide](admin_tools_admin_guide)
- [User Guide](admin_tools_user_guide)
- [Feature Matrix](admin_tools_feature_matrix)
- [Suche/Sortierung/Filter](admin_tools_search_sort_filter)
- [Demo-Script](admin_tools_demo_script)

---

### 🔌 APIs
- [OpenAPI & Endpunkte](apis/openapi)
- [ContentFS API](apis/contentfs_api)
- [Hybrid Search API](apis/hybrid_search_api)

---

### 📚 Client SDKs
- [JavaScript SDK](clients/javascript_sdk_quickstart)
- [Python SDK](clients/python_sdk_quickstart)
- [Rust SDK](clients/rust_sdk_quickstart)

---

### 📊 Implementierungs-Zusammenfassungen
- [ThemisDB Implementation](THEMIS_IMPLEMENTATION_SUMMARY)
- [Database Capabilities Roadmap](DATABASE_CAPABILITIES_ROADMAP)
- [Release Scope Core](release_scope_core)

---

### 📅 Planung & Reports
- [Phase 1.5 Completion Report](PHASE_1.5_COMPLETION_REPORT)
- [Phase 2 Plan](PHASE_2_PLAN)
- [Phase 3 Plan](PHASE_3_PLAN)
- [Phase 4 Plan](PHASE_4_PLAN)
- [Sprint A Plan](sprint_a_plan)

---

### 📖 Dokumentation
- [Dokumentations-Inventar](_inventory)
- [Documentation Summary](DOCUMENTATION_SUMMARY)
- [Documentation TODO](DOCUMENTATION_TODO)
- [Documentation Gap Analysis](DOCUMENTATION_GAP_ANALYSIS)
- [Documentation Consolidation](DOCUMENTATION_CONSOLIDATION_PLAN)
- [Documentation Final Status](DOCUMENTATION_FINAL_STATUS)
- [Documentation Phase 3](DOCUMENTATION_PHASE3_REPORT)
- [Documentation Cleanup Validation](DOCUMENTATION_CLEANUP_VALIDATION_REPORT)

---

### 📝 Release Notes
- [AQL Fulltext](RELEASE_NOTES_AQL_FULLTEXT)
- [Temporal Aggregation (2025-11-11)](release_notes/2025-11-11-temporal-aggregation)

---

### 📖 Styleguide & Glossar
- [Styleguide](styleguide)
- [Glossar](glossary)

---

### 🗺️ Roadmap & Changelog
- [Roadmap](roadmap)
- [Changelog](changelog)

---

### 💾 Source Code Documentation
- [Source Root README](src/root_README)
- [Source Documentation](src/README)

#### Main Programs
- [Main](src/main.cpp)
- [Main (Detailed)](src/main.cpp/main.cpp)
- [Main Server](src/main_server.cpp)
- [Main Server (Detailed)](src/main_server.cpp/main_server.cpp)
- [Demo Encryption](src/demo_encryption.cpp)
- [Demo Encryption (Detailed)](src/demo_encryption.cpp/demo_encryption.cpp)

#### Source Code Module
- [API](src/api/README)
- [Authentication](src/auth/README)
- [Cache](src/cache/README)
- [CDC](src/cdc/README)
- [Content](src/content/README)
- [Geo](src/geo/README)
- [Governance](src/governance/README)
- [Index](src/index/README)
- [LLM](src/llm/README)
- [Query](src/query/README)
- [Security](src/security/README)
- [Server](src/server/README)
- [Storage](src/storage/README)
- [Time Series](src/timeseries/README)
- [Transaction](src/transaction/README)
- [Utils](src/utils/README)

---

### 🗄️ Archive
- [Archive README](archive/README)
- [CDC Legacy](archive/cdc_legacy)
- [Geo Research Report MVP](archive/geo_research_report_mvp)
- [Path Constraints Concept](archive/path_constraints_concept)
- [Release Scope Core Draft](archive/release_scope_core_draft)

---

### 🤝 Community & Support
- [GitHub Repository](https://github.com/makr-code/ThemisDB)
- [Contributing](CONTRIBUTING)
- [Security Policy](SECURITY)

---

**Vollständige Dokumentation:** [https://makr-code.github.io/ThemisDB/](https://makr-code.github.io/ThemisDB/)
