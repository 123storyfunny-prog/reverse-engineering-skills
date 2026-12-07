# Reverse Engineering Agent Skills (14 Tools)

A standardized collection of **14 `SKILL.md` AI agent skills** for static analysis, dynamic debugging, bytecode decompilation, and mobile/native instrumentation—tailored for **Windows PowerShell 5.1**, **Antigravity Global Skills**, **Claude Code**, **Cursor**, and **`skills.sh`**.

## Included Skills

| # | Skill | Category | Primary Use Case | File |
|---|---|---|---|---|
| 1 | **Ghidra** | Native Disassembly & Decompilation | PE/ELF/Mach-O/firmware static analysis & headless `analyzeHeadless.bat` C export | [`SKILL.md`](./skills/ghidra/SKILL.md) |
| 2 | **IDA Pro** | Native Disassembly & Decompilation | Disassembly, Hex-Rays decompilation, `.i64`/`.idb` & IDAPython automation | [`SKILL.md`](./skills/ida-pro/SKILL.md) |
| 3 | **x64dbg** | Windows Dynamic Debugger | Live x86/x64 PE debugging, unpacking, memory dumps & Scylla IAT rebuild | [`SKILL.md`](./skills/x64dbg/SKILL.md) |
| 4 | **OllyDbg** | Legacy 32-bit Debugger | Classic 32-bit x86 Windows PE debugging, string/API tracing & OllyDumpEx | [`SKILL.md`](./skills/ollydbg/SKILL.md) |
| 5 | **Radare2** | CLI RE Framework | Fast `rabin2` triage, `r2` disassembly, `radiff2` diffing & `r2pipe` Python | [`SKILL.md`](./skills/radare2/SKILL.md) |
| 6 | **Binary Ninja** | Multi-IL Disassembler | LLIL/MLIL/HLIL analysis, type recovery & Binary Ninja Python API scripting | [`SKILL.md`](./skills/binary-ninja/SKILL.md) |
| 7 | **dnSpy / dnSpyEx** | .NET Decompiler & Debugger | .NET Framework/.NET Core C#/IL decompilation, live debugging & module patching | [`SKILL.md`](./skills/dnspy/SKILL.md) |
| 8 | **ILSpy** | .NET CLI & GUI Decompiler | Open-source .NET C#/IL decompilation via `ILSpy.exe` & headless `ilspycmd` | [`SKILL.md`](./skills/ilspy/SKILL.md) |
| 9 | **JD-GUI** | Java Bytecode Decompiler | `.jar`/`.class`/`.war` inspection, `.src.zip` export, `javap` & CLI fallbacks | [`SKILL.md`](./skills/jd-gui/SKILL.md) |
| 10 | **JADX** | Android APK/DEX Decompiler | Decompiling `.apk`/`.dex`/`.xapk` to Java, manifest triage & endpoint search | [`SKILL.md`](./skills/jadx/SKILL.md) |
| 11 | **Apktool** | Android APK Resource & Smali | Decoding `AndroidManifest.xml`/Smali, rebuilding, `zipalign` & `apksigner` | [`SKILL.md`](./skills/apktool/SKILL.md) |
| 12 | **Uncompyle6** | Python `.pyc` Decompiler | Python 1.0–3.8 `.pyc` recovery, magic-byte triage & Python 3.9+ fallbacks | [`SKILL.md`](./skills/uncompyle6/SKILL.md) |
| 13 | **Frida** | Dynamic Instrumentation | Android/iOS/Windows runtime JS hooks, `frida-trace` & native `Interceptor` | [`SKILL.md`](./skills/frida/SKILL.md) |
| 14 | **Objection** | Mobile Runtime Exploration | Frida-powered Android/iOS runtime exploration, keystore/memory & `patchapk` | [`SKILL.md`](./skills/objection/SKILL.md) |

## Unified Skill Standard

Every `SKILL.md` follows a consistent 6-section structure optimized for progressive disclosure:

1. **Scope & Authorization Gate** — Safety guardrails, isolated VM/lab rules, and copy-first workflow.
2. **Environment & Detection (Windows)** — PowerShell 5.1 detection commands and Winget/Scoop/`pip`/`dotnet` install paths.
3. **Standard Workflow** — Reproducible 5-step execution runbook from triage to export/verification.
4. **Essential Commands & Scripting Cheatsheet** — Ready-to-run CLI commands and complete automation scripts.
5. **Verification Checklist** — Concrete checks to validate outputs, exit codes, and signatures.
6. **Pitfalls & Skill Handoff** — Known tool limitations and routing across sibling skills.

## Installation

### Antigravity Global Skills

Copy the `skills/*` folders into your global Antigravity skills directory:

- **Windows (PowerShell):**
  ```powershell
  Copy-Item -Recurse -Force .\skills\* "$env:USERPROFILE\.gemini\config\skills\"
  ```
- **macOS / Linux:**
  ```bash
  cp -r ./skills/* ~/.gemini/config/skills/
  ```

### Skills CLI (`skills.sh`)

```bash
npx skills add 123storyfunny-prog/reverse-engineering-skills --all
```

## Responsible Use & Authorization

These skills are intended strictly for authorized security research, malware analysis inside isolated sandboxes/VMs, CTF challenges, interoperability/audit work, and owned software builds. Always verify explicit authorization before inspecting or instrumenting any target.
