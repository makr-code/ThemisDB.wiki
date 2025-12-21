# Build Logs Cleanup - Obsolete Dateien

**Erstellt:** 18. Dezember 2025  
**Zweck:** Liste aller obsoleten Build-Logs im Root-Verzeichnis, die gelöscht werden können

---

## 📋 Obsolete Build Logs (Root-Verzeichnis)

Die folgenden Build-Log-Dateien im Root-Verzeichnis sind veraltet und können sicher gelöscht werden:

### Build-Output Logs
```
build-1.2.0-final.log
build-1.2.0-original.log
build-1.2.0.log
build-final.log
build-msvc-1.2.0.log
build2.txt
build_auto.log
build_clean.txt
build_current.log
build_debug_output.log
build_final.txt
build_final_attempt.log
build_fresh.log
build_full.log
build_output.txt
build_output_fixed.log
build_quick.txt
build_retry.log
build_server.log
build_static.log
build_static_v2.log
build_try.log
```

### Docker Build Logs
```
docker-build-debug.txt
docker-build-vcpkg-local.txt
docker-build.log
```

### MSBuild/MSVC Logs
```
msbuild_output.txt
msvc_build_output.txt
```

### Vcpkg Logs
```
vcpkg-x64-windows-install.log
```

### CMake Logs
```
cmake_config.log
```

### Sonstige
```
CTempmetrics_from_test.txt
```

---

## 🗑️ Empfohlene Aktion

```powershell
# Windows PowerShell - Alle obsoleten Build-Logs löschen
cd C:\VCC\themis

# Build Logs
Remove-Item -Path "build*.log", "build*.txt" -Force
Remove-Item -Path "docker-build*.log", "docker-build*.txt" -Force
Remove-Item -Path "msbuild_output.txt", "msvc_build_output.txt" -Force
Remove-Item -Path "vcpkg-x64-windows-install.log" -Force
Remove-Item -Path "cmake_config.log" -Force
Remove-Item -Path "CTempmetrics_from_test.txt" -Force

# Bestätigung
Get-ChildItem -Path . -File | Where-Object { $_.Name -match "build|log" }
```

```bash
# Linux/macOS - Alle obsoleten Build-Logs löschen
cd /mnt/c/VCC/themis  # oder entsprechender Pfad

rm -f build*.log build*.txt
rm -f docker-build*.log docker-build*.txt
rm -f msbuild_output.txt msvc_build_output.txt
rm -f vcpkg-x64-windows-install.log
rm -f cmake_config.log
rm -f CTempmetrics_from_test.txt

# Bestätigung
ls -la | grep -E 'build|log'
```

---

## ✅ Was NICHT gelöscht werden sollte

### Build-Verzeichnisse (behalten)
```
build-linux/       # Aktives Linux Build-Verzeichnis
build-llama/       # Aktives llama.cpp Integration Build
build-msvc/        # Aktives MSVC Build-Verzeichnis
build-msvc-dynamic/
build-msvc-ninja-debug/
build-msvc-ninja-release/
```

### Build-Scripts (behalten)
```
build-docker-1.2.0.ps1  # Docker Build-Script
quick-build.ps1         # Quick Build-Script
setup.ps1              # Windows Setup-Script
setup.sh               # Linux Setup-Script
```

### CMake-Dateien (behalten)
```
CMakeLists.txt
CMakePresets.json
CMakeCache.txt        # Wird automatisch regeneriert
CMakeFiles/           # Wird automatisch regeneriert
```

---

## 📝 Hinweise

1. **Build-Verzeichnisse:** Nicht löschen - enthalten kompilierte Artefakte
2. **Logs in build-Verzeichnissen:** Können behalten werden für Debugging
3. **Git-Ignore:** `.gitignore` sollte bereits `*.log` und `build*.txt` enthalten
4. **Nach dem Löschen:** Build-Logs werden bei zukünftigen Builds neu erstellt

---

## 🔍 Verifikation nach Cleanup

```powershell
# Prüfe, dass keine obsoleten Logs mehr existieren
Get-ChildItem -Path "C:\VCC\themis" -File | 
    Where-Object { $_.Name -match "^(build|docker-build|msbuild|msvc_build|vcpkg.*install|cmake_config).*\.(log|txt)$" } |
    Select-Object Name, Length, LastWriteTime
```

Erwartetes Ergebnis: **Keine Dateien gefunden**

---

**Status:** Ready for cleanup  
**Geschätzter Speicherplatz:** ~50-100 MB
