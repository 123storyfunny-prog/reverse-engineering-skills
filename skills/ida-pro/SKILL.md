---
name: ida-pro
description: >-
  Static disassembly, Hex-Rays decompilation, and IDAPython automation using
  IDA Pro (idat64.exe / ida64.exe) or IDA Free. Activate when analyzing PE, ELF,
  Mach-O, or .i64/.idb databases with IDA or automating IDAPython scripts.
---

# IDA Pro — Disassembly, Hex-Rays & IDAPython Automation

Standardized workflow for binary disassembly, Hex-Rays C decompilation, database management (`.i64`/`.idb`), and headless IDAPython batch extraction on Windows.

## Scope & Authorization Gate

- Operate only on authorized binaries, owned builds, CTF challenges, or approved research targets.
- Treat unknown binaries as untrusted: IDA static loading does not execute target code, but untrusted `.idb`/`.i64` databases can contain scripts—inspect before opening untrusted databases and run any debugger sessions only in an isolated VM.
- Always copy the target binary to a working directory so `.i64`/`.idb` artifacts do not pollute or alter source folders.

## Environment & Detection (Windows)

Detect IDA Pro / IDA Free binaries and headless `idat` runners in PowerShell 5.1:

```powershell
Get-Command ida64.exe, idat64.exe, ida.exe, idat.exe -ErrorAction SilentlyContinue | Select-Object Name, Source
Get-ChildItem -Path "C:\Program Files\IDA*", "C:\tools\IDA*" -Filter "ida*.exe" -ErrorAction SilentlyContinue | Select-Object FullName
```

Edition distinction:
- **IDA Pro**: Supports `idat64.exe` / `idat.exe` headless batch mode (`-A -S...`), full IDAPython API, and local Hex-Rays decompilers (licensed).
- **IDA Free**: GUI-only (`ida64.exe`), no headless `idat64.exe` batch scripting, and cloud/restricted x86-64 decompiler support.

## Standard Workflow

1. **Select Binary & Edition**: Confirm target bitness (`PE32` vs `PE32+`) and whether licensed IDA Pro (`idat64.exe`) or IDA Free (`ida64.exe`) is available.
2. **Generate or Open Database**: Run initial auto-analysis to produce a `.i64` (modern IDA 9+ unified / 64-bit) or `.idb` database without running the binary.
3. **Run IDAPython Extraction (IDA Pro)**: Execute a batch script with `-A -S"script.py args"` and `-L` logging to export function names, strings, cross-references, and Hex-Rays pseudocode.
4. **Interactive Refinement (GUI)**: Rename functions/structs, apply FLIRT signatures (`Shift+F5`), and fix types (`Y`) where auto-analysis needs hints.
5. **Hand Off Dynamic Verification**: Export key virtual addresses (`RVA` / `VA`) to `x64dbg` or `frida` for runtime breakpoint verification.

## Essential Commands & Scripting Cheatsheet

Run headless IDA Pro batch analysis + IDAPython script in PowerShell 5.1:

```powershell
$ida = "C:\Program Files\IDA Pro 9.0\idat64.exe"
& $ida -A -L".\ida_batch.log" -S".\scripts\ida_dump.py .\ida_out.txt" ".\sample_copy.exe"
```

Re-run against an existing `.i64` database cleanly (preventing dialog prompts with `-A`):

```powershell
& $ida -A -L".\ida_query.log" -S".\scripts\ida_dump.py .\ida_out.txt" ".\sample_copy.i64"
```

Complete IDAPython batch script (`ida_dump.py` — safe for headless `idat64.exe` because it always calls `idc.qexit(0)`):

```python
import ida_auto
import ida_hexrays
import idautils
import idc

def main():
    ida_auto.auto_wait()
    out_path = idc.ARGV[1] if len(idc.ARGV) > 1 else "ida_dump.txt"
    has_hexrays = ida_hexrays.init_hexrays_plugin()

    lines = []
    for ea in idautils.Functions():
        name = idc.get_func_name(ea)
        flags = idc.get_func_attr(ea, idc.FUNCATTR_FLAGS)
        if flags & idc.FUNC_LIB or flags & idc.FUNC_THUNK:
            continue
        lines.append("=== 0x%X : %s ===" % (ea, name))
        if has_hexrays:
            try:
                cfunc = ida_hexrays.decompile(ea)
                if cfunc:
                    lines.append(str(cfunc))
            except ida_hexrays.DecompilationFailure:
                lines.append("// [Hex-Rays decompilation failed]")

    with open(out_path, "w", encoding="utf-8") as f:
        f.write("\n".join(lines))

if __name__ == "__main__":
    try:
        main()
    finally:
        idc.qexit(0)
```

## Verification Checklist

- Confirm `idat64.exe` returned `$LASTEXITCODE -eq 0` and did not hang waiting for a GUI prompt.
- Inspect `ida_batch.log` for `Plugin` or `IDAPython` tracebacks.
- Confirm `ida_out.txt` exists, is non-empty, and includes decompiled functions (or assembly fallback if Hex-Rays is absent).
- Ensure `.i64` / `.idb` lock files (`.til`, `.id0`, `.id1`, `.nam`) are cleanly closed.

## Pitfalls & Skill Handoff

- **Headless Process Hanging**: Always include `-A` (autonomous mode) and `idc.qexit(0)` inside a `try/finally` block in IDAPython batch scripts; otherwise `idat64.exe` waits indefinitely on exit.
- **IDA Free Limitations**: Do not attempt `idat64.exe` CLI automation on IDA Free—it does not support headless batch scripting; switch to `ghidra` or `radare2` for CLI automation.
- **Image Base Rebase Mismatch**: When comparing addresses with `x64dbg` under ASLR, compute `RVA = EA - ida_nalt.get_imagebase()` rather than copying raw absolute addresses.
- **Skill Handoff**: Hand off Windows runtime debugging/unpacking to `x64dbg`, free CLI automation to `ghidra` or `radare2`, and mobile hooking to `frida`.
