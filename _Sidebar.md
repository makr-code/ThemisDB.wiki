## ThemisDB Wiki
* [[Home|Home]]
* [[Features Overview|FEATURES]]
* [[Quick Reference|DOCS_QUICKREF]]
* [[Documentation Index|DOCUMENTATION_INDEX]]

### Getting Started
* [[Build Guide|BUILD_GUIDE]]
* [[Architecture Overview|architecture]]
* [[Deployment Guide|guides-deployment]]
* [[Operations Runbook|guides-operations_runbook]]

### SDKs and Clients
* [[JavaScript SDK|clients-javascript_sdk_quickstart]]
* [[Python SDK|clients-python_sdk_quickstart]]
* [[Rust SDK|clients-rust_sdk_quickstart]]
* [[SDK Implementation Status|clients-sdk_implementation_plan]]
* [[SDK Language Analysis|clients-sdk_language_analysis]]

### Query Language (AQL)
* [[AQL Overview|aql-README]]
* [[AQL Syntax Reference|aql-syntax]]
* [[EXPLAIN and PROFILE|aql-explain_profile]]
* [[Hybrid Queries|aql-hybrid-queries]]
* [[Pattern Matching|aql-pattern_matching]]
* [[Subquery Implementation|aql-subquery_implementation_summary]]
* [[Subquery Quick Reference|aql-subquery_quick_reference]]
* [[Fulltext Release Notes|aql-release_notes_fulltext]]

### Search and Retrieval
* [[Hybrid Search Design|search-hybrid_search_design]]
* [[Fulltext Search API|search-fulltext_api]]
* [[Content Search|content-search_api]]
* [[Pagination Benchmarks|search-pagination_benchmarks]]
* [[Stemming|search-stemming]]
* [[Hybrid Fusion API|search-hybrid_fusion_api]]
* [[Performance Tuning|search-performance_tuning]]
* [[Migration Guide|search-migration_guide]]

### Storage and Indexes
* [[Storage Overview|src-storage-README]]
* [[RocksDB Layout|storage-rocksdb_layout]]
* [[Geo Schema|storage-geo_relational_schema]]
* [[Index Types|features-indexes]]
* [[Index Statistics|features-index_stats_maintenance]]
* [[Index Backup|features-index_backup]]
* [[HNSW Persistence|features-hnsw_persistence]]
* [[Vector Index|src-index-vector_index.cpp]]
* [[Graph Index|src-index-graph_index.cpp]]
* [[Secondary Index|src-index-secondary_index.cpp]]

### Security and Compliance
* [[Security Overview|security-overview]]
* [[RBAC and Authorization|guides-rbac_authorization]]
* [[TLS Setup|guides-tls_setup]]
* [[Certificate Pinning|security-certificate_pinning]]
* [[Encryption Strategy|security-encryption_strategy]]
* [[Column Encryption|security-column_encryption]]
* [[Key Management|security-key_management]]
* [[Key Rotation|security-key_rotation_strategy]]
* [[HSM Integration|security-hsm_integration]]
* [[PKI Integration|security-pki_integration_architecture]]
* [[eIDAS Signatures|security-eidas_qualified_signatures]]
* [[PII Detection|security-pii_detection]]
* [[PII API|security-pii_api]]
* [[Threat Model|security-threat_model]]
* [[Hardening Guide|security-hardening_guide]]
* [[Incident Response|security-INCIDENT_RESPONSE_PLAN]]
* [[SBOM|security-SBOM]]

### Enterprise Features
* [[Enterprise Overview|enterprise-README]]
* [[Scalability Features|ENTERPRISE_SCALABILITY]]
* [[Scalability Strategy|performance-ENTERPRISE_SCALABILITY_STRATEGY]]
* [[HTTP Client Pool|HTTP_CLIENT_POOL_COMPLETE]]
* [[Enterprise Build Guide|ENTERPRISE_BUILD_GUIDE]]
* [[Enterprise Ingestion|features-enterprise_ingestion]]

### Performance and Optimization
* [[Benchmarks Overview|performance-benchmarks]]
* [[Compression Benchmarks|performance-compression_benchmarks]]
* [[Compression Strategy|performance-compression_strategy]]
* [[Memory Tuning|performance-memory_tuning]]
* [[Hardware Acceleration|performance-HARDWARE_ACCELERATION]]
* [[GPU Acceleration Plan|performance-GPU_ACCELERATION_PLAN]]
* [[CUDA Backend|performance-CUDA_BACKEND]]
* [[Vulkan Backend|performance-VULKAN_BACKEND]]
* [[Multi-CPU Support|performance-MULTI_CPU_SUPPORT]]
* [[TBB Integration|performance-TBB_INTEGRATION]]

### Features and Capabilities
* [[Time Series|features-time_series]]
* [[Vector Operations|features-vector_ops]]
* [[Graph Features|features-property_graph_model]]
* [[Temporal Graphs|features-temporal_graphs]]
* [[Path Constraints|features-path_constraints]]
* [[Recursive Queries|features-recursive_path_queries]]
* [[Audit Logging|features-audit_logging]]
* [[Change Data Capture|features-change_data_capture]]
* [[Transactions|features-transactions]]
* [[Semantic Cache|features-semantic_cache]]
* [[Cursor Pagination|features-cursor_pagination]]
* [[Compliance Features|features-compliance]]
* [[GNN Embeddings|features-gnn_embeddings]]

### Geo and Spatial
* [[Geo Overview|geo-README]]
* [[Geo Architecture|geo-architecture]]
* [[3D Game Acceleration|geo-geo_acceleration_3d_games]]
* [[Geo Feature Tiering|geo-geo_feature_tiering]]
* [[G3 Phase 2 Status|geo-geo_g3_phase2_status]]
* [[G5 Implementation|geo-geo_g5_implementation]]
* [[Integration Guide|geo-geo_integration_readme]]

### Content and Ingestion
* [[Content Architecture|architecture-content_architecture]]
* [[Content Pipeline|architecture-content_pipeline]]
* [[Content Manager|src-content-content_manager.cpp]]
* [[JSON Ingestion|ingestion-json_ingestion_spec]]
* [[Content Ingestion|content-ingestion]]
* [[Filesystem API|content-filesystem_api]]
* [[Image Processor|content-image_processor_design]]
* [[Geo Processor|content-geo_processor_design]]
* [[Policy Implementation|content-policy_implementation]]

### Sharding and Scaling
* [[Sharding Overview|sharding-README]]
* [[Horizontal Scaling|sharding-horizontal_scaling_strategy]]
* [[Phase 1 Report|sharding-phase1_report]]
* [[Phases 1-3 Summary|sharding-phases_1-3_summary]]
* [[Implementation Summary|sharding-implementation_summary]]

### APIs and Integration
* [[OpenAPI Specification|apis-openapi]]
* [[Hybrid Search API|apis-hybrid_search_api]]
* [[ContentFS API|apis-contentfs_api]]
* [[HTTP Server Implementation|src-server-http_server.cpp]]
* [[REST API|src-api-README]]

### Admin Tools
* [[Admin Guide|admin_tools-admin_guide]]
* [[User Guide|admin_tools-user_guide]]
* [[Feature Matrix|admin_tools-feature_matrix]]
* [[Search Sort Filter|admin_tools-search_sort_filter]]
* [[Demo Script|admin_tools-demo_script]]

### Observability
* [[Metrics Overview|observability-metrics]]
* [[Prometheus Metrics|observability-prometheus_metrics]]
* [[Tracing|observability-tracing]]

### Development
* [[Developer Guide|development-README]]
* [[Implementation Status|development-implementation_status]]
* [[Development Roadmap|development-roadmap]]
* [[Build Strategy|BUILD_STRATEGY]]
* [[Build Acceleration|development-build_acceleration]]
* [[Code Quality Guide|guides-code_quality]]
* [[AQL LET Implementation|development-aql_let_implementation_guide]]
* [[Audit API Implementation|development-audit_api_implementation]]
* [[SAGA API Implementation|development-saga_api_implementation]]
* [[PKI eIDAS|development-pki-eidas]]
* [[WAL Archiving|development-wal-archiving]]

### Architecture
* [[Architecture Overview|architecture-README]]
* [[Strategic Overview|architecture-strategic_overview]]
* [[Ecosystem|architecture-ecosystem_overview]]
* [[MVCC Design|architecture-mvcc_design]]
* [[Base Entity|architecture-base_entity]]
* [[Caching Strategy|architecture-cache_invalidation_strategy]]
* [[Caching Data Structures|architecture-caching_data_structures]]

### Deployment and Operations
* [[Docker Build|deployment-docker_build]]
* [[Docker Status|deployment-docker_status]]
* [[Multi-Arch CI/CD|CI_CD_MULTIARCH]]
* [[ARM Build Guide|ARM_RASPBERRY_PI_BUILD]]
* [[ARM Packages|ARM_PACKAGES]]
* [[Raspberry Pi Tuning|RASPBERRY_PI_TUNING]]
* [[Packaging Guide|packaging]]
* [[Package Maintainers|PACKAGE-MAINTAINERS]]

### Exporters and Integrations
* [[JSONL LLM Exporter|exporters-JSONL_LLM_EXPORTER]]
* [[LoRA Adapter Metadata|exporters-LORA_ADAPTER_METADATA]]
* [[vLLM Multi-LoRA|exporters-VLLM_MULTI_LORA_INTEGRATION]]
* [[Postgres Importer|importers-POSTGRES_IMPORTER]]

### Reports and Status
* [[Roadmap|roadmap]]
* [[Changelog|changelog]]
* [[Database Capabilities|reports-database_capabilities_roadmap]]
* [[Implementation Summary|reports-themis_implementation_summary]]
* [[Sachstandsbericht 2025|reports-themis_sachstandsbericht_2025]]
* [[Enterprise Final Report|ENTERPRISE_FINAL_REPORT]]
* [[Test Report|reports-TEST_REPORT]]
* [[Build Success Report|reports-BUILD_SUCCESS_REPORT]]
* [[Integration Analysis|reports-INTEGRATION_ANALYSIS]]

### Compliance and Governance
* [[BCP and DRP|compliance-BCP_DRP]]
* [[DPIA|compliance-DPIA]]
* [[Risk Register|compliance-RISK_REGISTER]]
* [[Vendor Assessment|compliance-VENDOR_ASSESSMENT]]
* [[Compliance Dashboard|COMPLIANCE_DASHBOARD]]
* [[Compliance Strategy|features-compliance_governance_strategy]]

### Testing and Quality
* [[Quality Assurance|guides-quality_assurance]]
* [[Known Issues|guides-known_issues]]
* [[Content Features Test|content-features_test_report]]

### Source Code Documentation
* [[Source Overview|src-README]]
* [[API Implementation|src-api-README]]
* [[Query Engine|src-query-README]]
* [[Storage Layer|src-storage-README]]
* [[Security Implementation|src-security-README]]
* [[CDC Implementation|src-cdc-README]]
* [[Time Series|src-timeseries-README]]
* [[Utils and Helpers|src-utils-README]]

### Reference
* [[Glossary|glossary]]
* [[Style Guide|guides-styleguide]]
* [[Publishing Guide|guides-publishing]]

---
_Updated: 2025-11-30_
