<!-- wiki-page: Tool-Themis.AdminTools.Shared-README | source: tools/Themis.AdminTools.Shared/README.md | source_class: secondary | source_weight: 60 | generated: 2026-09-23T14:02:04Z | themisdb: 1.9.0-beta -->
> **Navigation:** [[Home|Home]] > Pages

> **Build:** `cmake --preset linux-ninja-release && cmake --build --preset linux-ninja-release`

# Themis Admin Tools Shared Library

Shared components and utilities for ThemisDB admin tools.

## Components

- **ApiClient/** - Shared API client for connecting to ThemisDB
- **Models/** - Common data models used across admin tools

## Usage

This library is referenced by all admin tools:
- Themis.AuditLogViewer
- Themis.ClassificationDashboard
- Themis.ComplianceReports
- Themis.KeyRotationDashboard
- Themis.PIIManager
- Themis.RetentionManager
- Themis.SAGAVerifier

## Building

Build as part of the admin tools solution or individually using .NET SDK.

## Documentation

For admin tools documentation, see:
- [Admin Tools User Guide](https://github.com/makr-code/ThemisDB/blob/develop/docs/admin_tools_user_guide.md)
- [Admin Tools Admin Guide](https://github.com/makr-code/ThemisDB/blob/develop/docs/admin_tools_admin_guide.md)
- [Admin Tools Feature Matrix](https://github.com/makr-code/ThemisDB/blob/develop/docs/admin_tools_feature_matrix.md)


---

_ThemisDB 1.9.0-beta_ · [[Home]] · [[Module-Index]] · [GitHub](https://github.com/makr-code/ThemisDB) · [Issues](https://github.com/makr-code/ThemisDB/issues)
