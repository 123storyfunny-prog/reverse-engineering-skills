---
name: jadx
description: >-
  Android APK, DEX, XAPK, AAR, and JAR decompilation to readable Java/Kotlin-like
  source code using jadx / jadx-gui. Activate when analyzing Android apps,
  inspecting AndroidManifest.xml, searching hardcoded endpoints, or exporting Gradle trees.
---

# JADX — Android APK & DEX Decompilation

Standardized workflow for decompiling Android `.apk`, `.dex`, `.aab`/`.xapk`, and `.jar` packages into searchable Java source and decoded resources using `jadx` CLI and `jadx-gui` on Windows.

## Scope & Authorization Gate

- Analyze only authorized Android applications, owned builds, bug-bounty scoped targets, or CTF challenges.
- JADX performs static decompilation without installing or executing the app on a device.
- Always work on a copy of the `.apk`/`.dex` and export output to a clean directory (`.\jadx_out`).

## Environment & Detection (Windows)

Check `jadx` / `jadx-gui` and Java runtime in PowerShell 5.1:

```powershell
Get-Command jadx, jadx.bat, jadx-gui, jadx-gui.bat, java -ErrorAction SilentlyContinue | Select-Object Name, Source
jadx --version
```

If missing:
- Install via Scoop (`scoop install jadx`) or Winget (`winget install Skylot.jadx`), or download official releases from `skylot/jadx` on GitHub.
- Requires Java 11+ (`winget install EclipseAdoptium.Temurin.21.JDK`).

## Standard Workflow

1. **Allocate Sufficient Heap & Decompile**: Run `jadx` CLI on the APK copy with `--deobf` (if ProGuard/R8 minified) and `--show-bad-code` so partial methods still render.
2. **Inspect `AndroidManifest.xml` & Permissions**: Check `package`, `exported="true"` activities/services/receivers, custom URI schemes (`intent-filter`), `networkSecurityConfig`, and `android:debuggable`.
3. **Trace Entry Points & Logic**: Search exported `sources\` for `MainActivity`, `Application` subclasses, authentication, encryption, pinning, and API base URLs.
4. **Check Native Libraries (`lib/<abi>/*.so`)**: Search for `System.loadLibrary` / `native ` JNI declarations to identify native `.so` modules hidden inside the APK.
5. **Hand Off Next Stage**: Pass native `.so` libraries to `ghidra`, Smali/resource patching to `apktool`, and runtime bypass/hooking to `frida` or `objection`.

## Essential Commands & Scripting Cheatsheet

PowerShell 5.1 CLI decompilation and static triage commands:

```powershell
# 1. Tune JVM heap for large APKs and decompile cleanly
$env:JAVA_OPTS = "-Xmx4g"
New-Item -ItemType Directory -Force -Path ".\jadx_out" | Out-Null
jadx -d .\jadx_out --deobf --show-bad-code --threads-count 4 .\app_copy.apk

# 2. Optional: export as Gradle project structure
jadx -d .\jadx_gradle --export-gradle .\app_copy.apk

# 3. Inspect Manifest and native JNI libraries
Select-String -Path ".\jadx_out\resources\AndroidManifest.xml" -Pattern 'package=|exported="true"|scheme=|debuggable|networkSecurityConfig'
Get-ChildItem ".\jadx_out\resources\lib" -Recurse -Filter "*.so" -ErrorAction SilentlyContinue | Select-Object FullName

# 4. Search decompiled Java sources for API endpoints, crypto, and JNI hooks
Get-ChildItem ".\jadx_out\sources" -Recurse -Filter "*.java" |
  Select-String -Pattern "https?://|CertificatePinner|TrustManager|SecretKeySpec|System\.loadLibrary" |
  Select-Object Path, LineNumber, Line
```

## Verification Checklist

- Confirm `jadx` finished without fatal `OutOfMemoryError` (`$LASTEXITCODE -eq 0`, or review partial error count in summary).
- Confirm `.\jadx_out\resources\AndroidManifest.xml` and `.\jadx_out\sources\` exist and contain `.java` files.
- Check for `/* JADX: method processing error */` comments; inspect tricky methods in `jadx-gui` (Smali fallback view) or via `apktool`.

## Pitfalls & Skill Handoff

- **`OutOfMemoryError` on Large APKs**: Multi-DEX commercial APKs frequently exhaust default JVM heap; always set `$env:JAVA_OPTS = "-Xmx4g"` (or `-Xmx6g`) before running `jadx`.
- **`--deobf` Renaming Caveat**: Deobfuscation (`--deobf`) invents synthetic names (`p000...`, `C1234a`) which do not match raw Smali names in `apktool` or runtime names in `frida`; re-run without `--deobf` (or check `jobf` mapping) before writing Frida hooks!
- **Read-Only Analysis**: JADX cannot rebuild or re-sign a modified APK.
- **Skill Handoff**: Hand off Smali/manifest modification and APK repacking to `apktool`, native `.so` disassembly to `ghidra`/`ida-pro`, and live SSL-pinning/root-check hooking to `frida` or `objection`.
