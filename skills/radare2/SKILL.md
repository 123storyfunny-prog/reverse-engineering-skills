---
name: radare2
description: >-
  Fast CLI binary triage, disassembly, patching, diffing, and r2pipe Python
  automation using Radare2 (r2, rabin2, rahash2, radiff2). Activate for
  scriptable CLI reverse engineering, ELF/PE/Mach-O inspection, or r2pipe tasks.
---

# Radare2 — CLI Reverse Engineering & `r2pipe` Automation

Standardized workflow for fast command-line binary triage, disassembly, binary diffing, and automated Python scripting with Radare2 and `r2pipe` on Windows.

## Scope & Authorization Gate

- Operate only on authorized binaries, owned builds, CTF challenges, or approved research targets.
- Perform static inspection (`rabin2`, `r2` without `-d`) by default; only enable debugger mode (`r2 -d`) inside an isolated lab/VM.
- Work on a copied binary when testing binary patches (`r2 -w`) so original files remain untouched.

## Environment & Detection (Windows)

Check Radare2 binaries and `r2pipe` Python binding in PowerShell 5.1:

```powershell
Get-Command r2.exe, rabin2.exe, radiff2.exe, rahash2.exe -ErrorAction SilentlyContinue | Select-Object Name, Source
r2 -v
python -m pip show r2pipe
```

If missing:
- Install Radare2 via Scoop (`scoop install radare2`) or download the Windows release zip from `radareorg/radare2` on GitHub and add `bin\` to `PATH`.
- Install Python binding: `python -m pip install r2pipe`.
- Optional Ghidra decompiler plugin inside `r2`: `r2pm -U; r2pm -ci r2ghidra` (gives `pdg` command).

## Standard Workflow

1. **Zero-Cost Triage (`rabin2` / `rahash2`)**: Inspect headers, sections, entropy, imports, and strings before launching full analysis.
2. **Choose Analysis Depth**: Use `aa` (fast basic) or `aac` (call targets) on large binaries; reserve `aaa` for small/medium binaries (`< 5 MB`) to avoid timeouts.
3. **Inspect Functions & Disassembly**: List functions (`afl`), inspect strings (`iz` / `izz`), check cross-references (`axt @ addr`), and disassemble (`pdf @ func`).
4. **Automate via `r2pipe`**: Query JSON outputs (`aflj`, `izj`, `axtj`, `pdj`) from Python for deterministic parsing instead of scraping text.
5. **Diff or Patch (Optional)**: Compare two builds with `radiff2` or apply targeted byte patches on a copy (`r2 -w`).

## Essential Commands & Scripting Cheatsheet

Non-interactive one-liner triage and disassembly in PowerShell 5.1:

```powershell
rabin2 -I .\sample_copy.exe        # Binary info (arch, bits, OS, canary, NX, PIE)
rabin2 -i .\sample_copy.exe        # Imports
rabin2 -z .\sample_copy.exe        # Strings in data sections
r2 -q -c "aa; afl; pdf @ main" .\sample_copy.exe
radiff2 -C .\old.bin .\new.bin     # Function-level binary diff
```

Complete `r2pipe` Python JSON extraction script (`r2_triage.py`):

```python
import json
import sys
import r2pipe

def analyze_binary(path: str) -> dict:
    r2 = r2pipe.open(path, flags=["-2"])  # -2 suppresses stderr noise
    try:
        info = r2.cmdj("ij") or {}
        r2.cmd("aa")  # fast analysis; switch to "aaa" for small CTF binaries
        funcs = r2.cmdj("aflj") or []
        imports = r2.cmdj("iij") or []
        strings = r2.cmdj("izj") or []

        interesting_funcs = [
            {"name": f.get("name"), "offset": hex(f.get("offset", 0)), "size": f.get("size")}
            for f in funcs[:25]
        ]
        return {
            "bin": info.get("bin", {}),
            "function_count": len(funcs),
            "import_count": len(imports),
            "string_count": len(strings),
            "sample_functions": interesting_funcs,
        }
    finally:
        r2.quit()

if __name__ == "__main__":
    target = sys.argv[1]
    print(json.dumps(analyze_binary(target), indent=2))
```

## Verification Checklist

- Confirm `r2 -v` and `rabin2 -I <target>` execute cleanly (`$LASTEXITCODE -eq 0`).
- Verify `r2pipe` closes cleanly (`r2.quit()`) so no background `r2.exe` process locks the binary.
- Confirm `aflj` returns non-empty functions when analyzing valid code sections (if empty, check packing/entropy or run `aaa`).

## Pitfalls & Skill Handoff

- **Analysis Stall with `aaa`**: Running `aaa` on large C++ binaries or packed executables can stall for minutes; start with `rabin2 -I` and `aa` / `aac`, then expand selectively.
- **Raw `r2` Without Decompiler**: Built-in `pdc` pseudocode is basic; install `r2ghidra` (`pdg`) or hand off deep decompilation to `ghidra` or `ida-pro`.
- **Windows Interactive Debugger (`r2 -d`)**: Works for simple tasks, but Windows GUI debugging is far richer in `x64dbg`.
- **Skill Handoff**: Hand off deep C decompilation to `ghidra` or `binary-ninja`, Windows dynamic debugging to `x64dbg`, and mobile hooking to `frida`.
