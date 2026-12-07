---
name: ghidra
description: >-
  Static binary analysis, disassembly, and C decompilation using NSA Ghidra
  (GUI and analyzeHeadless.bat). Activate when inspecting PE, ELF, Mach-O,
  native .so libraries, or firmware with Ghidra or automating headless decompilation.
---

# Ghidra — Static Disassembly & Headless Decompilation

Standardized workflow for analyzing native binaries and exporting function lists, cross-references, and decompiled C pseudocode using NSA Ghidra on Windows.

## Scope & Authorization Gate

- Operate only on authorized binaries, owned builds, CTF challenges, or approved research targets.
- Treat unknown binaries as untrusted: run static analysis in Ghidra without executing the sample; run dynamic follow-up only inside an isolated VM/lab.
- Always analyze a working copy of the target binary inside a scratch or project folder—never modify or overwrite the original artifact.

## Environment & Detection (Windows)

Check for an existing Ghidra installation and Java runtime in PowerShell 5.1:

```powershell
Get-Command java -ErrorAction SilentlyContinue | Select-Object Source
Get-Command analyzeHeadless.bat -ErrorAction SilentlyContinue | Select-Object Source
Get-ChildItem -Path "C:\tools", "C:\Program Files", "$env:USERPROFILE\Downloads" -Filter "analyzeHeadless.bat" -Recurse -ErrorAction SilentlyContinue | Select-Object FullName
```

If missing:
- Install JDK 17 or 21 LTS (required by modern Ghidra) via Winget: `winget install EclipseAdoptium.Temurin.21.JDK`
- Install Ghidra via Scoop (`scoop install ghidra`) or extract the official release zip from `NationalSecurityAgency/ghidra` on GitHub and add `<ghidra_root>\support` to `PATH`.

## Standard Workflow

1. **Triage Target First**: Identify architecture, bitness, packing, and imports before importing into Ghidra so the correct processor/language ID is selected.
2. **Prepare Isolated Project**: Use a dedicated temporary project directory (e.g., `.\ghidra_proj`) and pass `-deleteProject` for one-shot headless runs, or retain a persistent `.gpr` project for multi-step analysis.
3. **Run Headless or GUI Auto-Analysis**: Execute `analyzeHeadless.bat` with JVM heap sizing (`MAXMEM`) tuned to binary size, or load in `ghidraRun.bat` for interactive renaming and struct recovery.
4. **Extract Decompiled Functions & Symbols**: Run a Ghidra Python/Java post-script using `DecompInterface` to export function addresses, signatures, and C pseudocode to disk.
5. **Cross-Reference & Hand Off**: Map suspicious API imports, hardcoded keys, or entry points, then hand off runtime verification to `x64dbg` or `frida`.

## Essential Commands & Scripting Cheatsheet

Run headless import + auto-analysis + post-script export in PowerShell 5.1:

```powershell
$env:MAXMEM = "4G"
New-Item -ItemType Directory -Force -Path ".\ghidra_proj", ".\ghidra_out" | Out-Null
& "C:\tools\ghidra\support\analyzeHeadless.bat" ".\ghidra_proj" "TempProj" `
  -import ".\sample_copy.exe" `
  -scriptPath ".\scripts" `
  -postScript "export_decompiled.py" ".\ghidra_out\decompiled.c" `
  -deleteProject
```

Re-run a script against an existing saved project without re-analyzing (`-noanalysis`):

```powershell
& "C:\tools\ghidra\support\analyzeHeadless.bat" ".\ghidra_proj" "SavedProj" `
  -process "sample_copy.exe" -noanalysis `
  -scriptPath ".\scripts" -postScript "export_decompiled.py" ".\ghidra_out\decompiled.c"
```

Complete headless Ghidra Jython/PyGhidra post-script (`export_decompiled.py`):

```python
# @category Analysis
from ghidra.app.decompiler import DecompInterface
from ghidra.util.task import ConsoleTaskMonitor

args = getScriptArgs()
out_path = args[0] if len(args) > 0 else "ghidra_decompiled.c"

monitor = ConsoleTaskMonitor()
ifc = DecompInterface()
ifc.openProgram(currentProgram)

fm = currentProgram.getFunctionManager()
funcs = list(fm.getFunctions(True))

with open(out_path, "w") as f:
    f.write("// Program: %s\n// Functions: %d\n\n" % (currentProgram.getName(), len(funcs)))
    for fn in funcs:
        if fn.isThunk() or fn.isExternal():
            continue
        res = ifc.decompileFunction(fn, 60, monitor)
        if res and res.decompileCompleted():
            c_code = res.getDecompiledFunction().getC()
            f.write("// === %s @ %s ===\n%s\n\n" % (fn.getName(), fn.getEntryPoint(), c_code))

ifc.dispose()
print("[+] Exported %d functions to %s" % (len(funcs), out_path))
```

## Verification Checklist

- Confirm `analyzeHeadless.bat` exited with `$LASTEXITCODE -eq 0` and logged `REPORT: Execute script succeeded`.
- Verify the exported file exists and is non-empty (`Get-Item .\ghidra_out\decompiled.c | Select-Object Name, Length`).
- Confirm expected entry point (`entry` / `main` / `DllMain`) and key imports appear in the output.
- Clean up temporary `.gpr` / `.rep` project folders if `-deleteProject` was not used.

## Pitfalls & Skill Handoff

- **Slow Analysis / OutOfMemoryError on Large Binaries**: Set `$env:MAXMEM = "4G"` or `"8G"` before running `analyzeHeadless.bat`, and disable unnecessary analyzers in custom pre-scripts for multi-megabyte firmware/C++ binaries.
- **Packed Binaries**: Ghidra cannot statically decompile encrypted/packed payloads; dump the unpacked image from memory first.
- **Python 2 vs Python 3 Scripting**: Built-in Ghidra `GhidraScript` uses Jython (Python 2.7 syntax); use PyGhidra (`pyghidraRun.bat`) only if Python 3 libraries are required.
- **Skill Handoff**: Use `x64dbg` (Windows PE) or `frida` (runtime hooking/mobile `.so`) for dynamic unpacking and runtime verification; use `jadx` when `.so` libraries live inside an Android APK.
