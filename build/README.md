# ThemisDB Build Documentation

**Letzte Aktualisierung:** 18. Dezember 2025  
**Version:** 1.2.0+

---

## 📋 Übersicht

Diese Dokumentation fasst alle build-relevanten Informationen für ThemisDB zusammen. Hier finden Sie Anleitungen für verschiedene Plattformen, Compiler-Konfigurationen, Build-Varianten und Troubleshooting.

---

## 🚀 Quick Start

### Windows (MSVC)
```powershell
# Voraussetzungen: Visual Studio 2022, vcpkg
cmake -B build-msvc -DCMAKE_BUILD_TYPE=Release
cmake --build build-msvc --config Release -- /m:8
```

### Windows mit llama.cpp Integration
```powershell
# Statischer Build (empfohlen wegen DLL export limit)
cmake -B build-llama -DTHEMIS_ENABLE_LLM=ON -DTHEMIS_CORE_SHARED=OFF
cmake --build build-llama --config Release -- /m:8
```

### Linux/WSL
```bash
cmake -B build-linux -DCMAKE_BUILD_TYPE=Release
cmake --build build-linux -j$(nproc)
```

### Docker
```bash
docker build -t themisdb:latest .
docker-compose up -d
```

---

## 📚 Build-Dokumentation

### Grundlegende Build-Anleitungen
- **[Build Toolchain Guide](../guides/guides_build.md)** - Hauptanleitung für alle Plattformen
- **[Build Strategy](../guides/guides_build_strategy.md)** - Build-Varianten und Optimierungen
- **[Hardware Acceleration](../development/build_acceleration.md)** - GPU-beschleunigte Builds (CUDA, Vulkan)

### Enterprise & Spezial-Builds
- **[Enterprise Build Guide](../guides/guides_enterprise_build.md)** - Enterprise-Features aktivieren
- **[Enterprise Build Analyse (DE)](../enterprise/ENTERPRISE_BUILD_GUIDE.md)** - Deutsche Enterprise-Dokumentation

### Platform-spezifisch

#### Windows
- **[Troubleshooting: RocksDB Windows Build Issues](../troubleshooting/rocksdb-windows-build-issues.md)**
- **Wichtig:** Windows DLL Export Limit (65,535 Symbole)
  - **Lösung:** `THEMIS_CORE_SHARED=OFF` für statischen Build
  - **Roadmap:** Modularisierung in v2.0.0 geplant (siehe [ROADMAP.md](../roadmap/ROADMAP.md#L303))

#### ARM (Raspberry Pi, QNAP)
- **[ARM Implementation Summary](../reports/ARM_IMPLEMENTATION_SUMMARY.md)**
- **[ARM Packages](../deployment/deployment_arm_packages.md)**
- **[ARM Build](../deployment/deployment_arm_build.md)**
- **[ARM Benchmarks](../deployment/deployment_arm_benchmarks.md)**
- **[Raspberry Pi Tuning](../deployment/deployment_raspberry_tuning.md)**
- **[QNAP Deployment](../deployment/deployment_qnap.md)**
- **[QNAP CPU Compatibility](../deployment/QNAP_CPU_COMPATIBILITY.md)**

### CI/CD & Automatisierung
- **[CI/CD Workflows](../cicd/cicd_workflows.md)**
- **[Multi-Arch CI/CD](../deployment/deployment_cicd_multiarch.md)**
- **[Docker Multi-Arch](../deployment/deployment_docker_multiarch.md)**
- **[Docker Build Guide](../deployment/docker_build.md)**
- **[Docker Status](../deployment/docker_status.md)**

### Build-Reports & Status
- **[Build Success Report](../reports/BUILD_SUCCESS_REPORT.md)**
- **[Known Issues](../guides/guides_known_issues.md)**

---

## 🔧 Build-Optionen

### CMake Haupt-Optionen
```cmake
# Core Optionen
THEMIS_CORE_SHARED           # ON: Shared Library (DLL), OFF: Static Library (empfohlen auf Windows)
THEMIS_BUILD_TESTS           # Unit Tests aktivieren
THEMIS_BUILD_BENCHMARKS      # Benchmarks aktivieren

# Features
THEMIS_ENABLE_LLM            # llama.cpp Integration aktivieren
THEMIS_ENABLE_GPU            # GPU-Beschleunigung (CUDA/Vulkan)
THEMIS_ENABLE_TRACING        # OpenTelemetry Tracing
THEMIS_ENABLE_AVX2           # AVX2/FMA SIMD-Optimierungen (x86-64)

# Plattform-spezifisch
THEMIS_QNAP_BUILD            # QNAP NAS Build (baseline x86-64, kein AVX)
THEMIS_STATIC_BUILD          # Vollständig statischer Build
THEMIS_ENABLE_HSM_REAL       # Echte PKCS#11 HSM Integration

# Content Processors
THEMIS_ENABLE_CONTENT_PROCESSORS  # Audio/Image/Video/Geo/CAD Prozessoren
```

### Build-Varianten (v1.1.0+)
```bash
# OLTP - Online Transaction Processing (Default)
cmake -B build -DTHEMIS_BUILD_VARIANT=OLTP

# OLAP - Online Analytical Processing
cmake -B build -DTHEMIS_BUILD_VARIANT=OLAP

# Embedded - Minimale Footprint für IoT/Edge
cmake -B build -DTHEMIS_BUILD_VARIANT=Embedded

# vLLM - Co-location mit vLLM
cmake -B build -DTHEMIS_BUILD_VARIANT=vLLM
```

---

## 🐛 Häufige Build-Probleme

### Windows: LNK1189 - Library Limit Exceeded
**Problem:** `LINK : fatal error LNK1189: Bibliothekbeschränkung von 65535 Objekten überschritten`

**Ursache:** Windows DLL-Format (COFF) limitiert Exports auf 65,535 Symbole. `WINDOWS_EXPORT_ALL_SYMBOLS` exportiert >69,000 Symbole.

**Lösung:**
```powershell
# Statischen Build verwenden
cmake -B build-llama -DTHEMIS_CORE_SHARED=OFF
cmake --build build-llama --config Release
```

**Langfristig:** Modularisierung in v2.0.0 ([Roadmap](../roadmap/ROADMAP.md))

### Windows: LTCG/IPO Inkompatibilität mit __create_def
**Problem:** `unrecognized file format in adaptive_index.obj`

**Ursache:** `/GL` (Link-Time Code Generation) erzeugt "ANONYMOUS OBJECT" Format, das cmake's `__create_def` nicht parsen kann.

**Lösung:** Bereits in [CMakeLists.txt](../../CMakeLists.txt#L679-L690) implementiert:
```cmake
if(MSVC AND THEMIS_CORE_SHARED)
    set_target_properties(themis_core PROPERTIES INTERPROCEDURAL_OPTIMIZATION FALSE)
    set_target_properties(themis_core PROPERTIES VS_GLOBAL_WholeProgramOptimization "false")
    target_compile_options(themis_core PRIVATE /GL-)
    target_link_options(themis_core PRIVATE /LTCG:OFF)
endif()
```

### vcpkg Integration
**Problem:** Pakete nicht gefunden

**Lösung:**
```powershell
# VCPKG_ROOT setzen
$env:VCPKG_ROOT = "C:\VCC\themis\vcpkg"

# CMake mit vcpkg toolchain
cmake -B build -DCMAKE_TOOLCHAIN_FILE="$env:VCPKG_ROOT/scripts/buildsystems/vcpkg.cmake"
```

---

## 📊 Build-Performance

### Empfohlene Parallel-Jobs
```powershell
# Windows (MSVC)
cmake --build build --config Release -- /m:8

# Linux
cmake --build build -j$(nproc)

# WSL (begrenzt auf 4-6 wegen Memory)
cmake --build build -j4
```

### ccache (Linux)
```bash
sudo apt install ccache
cmake -B build -DCMAKE_C_COMPILER_LAUNCHER=ccache -DCMAKE_CXX_COMPILER_LAUNCHER=ccache
```

---

## 📦 Packaging & Distribution

- **[Packaging Guide](../guides/guides_packaging.md)**
- **[Packaging Quick Reference](../guides/guides_packaging_quickref.md)**
- **[Package Maintainers Guide](../guides/guides_package_maintainers.md)**
- **[Publishing Guide](../guides/guides_publishing.md)**
- **[Publishing Checklist](../clients/clients_publishing_checklist.md)**

---

## 🔐 Security & Compliance

- **[Security Build Verification](../security/BUILD_VERIFICATION_GUIDE.md)**
- **[Code Quality](../guides/guides_code_quality.md)**
- **[Google Test Compliance](../development/GOOGLE_TEST_COMPLIANCE.md)**

---

## 📈 Build-Historie & Roadmap

### Aktuelle Version (v1.2.0)
- ✅ Static themis_core Build (Windows DLL limit Workaround)
- ✅ llama.cpp Integration
- ✅ 4 Build-Varianten (OLTP, OLAP, Embedded, vLLM)
- ✅ Multi-Arch Support (x86-64, ARM64)

### Geplant (v2.0.0)
- 📋 themis_core Modularisierung (Siehe [Roadmap v2.0.0](../roadmap/ROADMAP.md#L303))
  - `themis_storage` - Speicher-Backends
  - `themis_query` - Query Engine
  - `themis_security` - Security & Encryption
  - `themis_sharding` - Distributed Systems
  - `themis_llm` - LLM Integration
  - Vorteil: Bessere Incremental Builds, <65k Exports pro Modul

---

## 🔗 Weiterführende Dokumentation

### Root-Dokumente
- [CHANGELOG.md](../../CHANGELOG.md) - Release Notes
- [CONTRIBUTING.md](../../CONTRIBUTING.md) - Contribution Guidelines

### Deployment
- [Deployment Strategy](../deployment/deployment_strategy.md)
- [Docker Deployment](../../DOCKER_DEPLOYMENT.md)

### Development
- [Development Summary](../development/DEVELOPMENT_SUMMARY.md)
- [Implementation Plan](../development/IMPLEMENTATION_PLAN.md)
- [Source Code Audit](../development/SOURCE_CODE_AUDIT.md)

---

## 📞 Support

Bei Build-Problemen:
1. Prüfen Sie [Known Issues](../guides/guides_known_issues.md)
2. Konsultieren Sie [Troubleshooting](../troubleshooting/README.md)
3. Erstellen Sie ein [GitHub Issue](https://github.com/makr-code/ThemisDB/issues)

---

**Letzte Aktualisierung:** 18. Dezember 2025  
**Maintainer:** ThemisDB Core Team
