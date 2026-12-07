---
name: binary-ninja
description: >-
  Static binary analysis, LLIL/MLIL/HLIL decompilation, and Python API
  scripting with Binary Ninja. Activate when analyzing PE, ELF, Mach-O, or
  .bndb files in Binary Ninja or writing Binary Ninja IL/type automation scripts.
---

# Binary Ninja — Multi-IL Disassembly & Python API

Standardized workflow for binary reverse engineering using Binary Ninja's lifted intermediate languages (LLIL, MLIL, HLIL), type system, and Python automation API on Windows.

## Scope & Authorization Gate

- Analyze only authorized binaries, owned builds, CTF challenges, or approved research targets.
- Treat unknown binaries and third-party plugins as untrusted: run static analysis without executing the sample, and run dynamic debugging only in an isolated VM.
- Always work on a copy of the binary so `.bndb` database saves never touch original files.

## Environment & Detection (Windows)

Detect Binary Ninja installation and Python API availability in PowerShell 5.1:

```powershell
Get-Command binaryninja.exe -ErrorAction SilentlyContinue | Select-Object Source
Get-ChildItem -Path "$env:LOCALAPPDATA\Programs\Vector35\BinaryNinja", "C:\Program Files\Vector35\BinaryNinja" -Filter "binaryninja.exe" -ErrorAction SilentlyContinue | Select-Object FullName
python -c "import binaryninja; print(binaryninja.core_version())" 2>$null
```

Edition distinction:
- **Binary Ninja Free**: GUI-only interactive analysis and HLIL/MLIL/LLIL views; headless `import binaryninja` Python execution outside the GUI requires Commercial/Enterprise (though plugins/scripts inside the GUI Python console work).
- **Commercial / Enterprise**: Supports full headless `binaryninja.load()` Python scripting, MCP bridges (e.g., BinAssist / MCP plugins), and `.bndb` batch pipelines.

## Standard Workflow

1. **Load & Analyze (`BinaryView`)**: Open the target binary in Binary Ninja GUI (or `binaryninja.load()` in Commercial headless mode) and allow analysis to complete (`bv.update_analysis_and_wait()`).
2. **Triage Sections, Symbols & Strings**: Review Entry Point, Imports, Exports, and Strings (`bv.strings`) to locate high-value functions.
3. **Inspect Across IL Levels**:
   - **Disassembly**: Exact instructions and bytes.
   - **LLIL / MLIL**: Stack/register-normalized IR (best for automated data-flow/taint/constant tracing).
   - **HLIL**: C-like decompiled high-level view (best for human comprehension).
4. **Recover Types & Cross-References**: Define C headers/structs (`bv.parse_types_from_string`) and trace callers via `bv.get_code_refs(addr)`.
5. **Save `.bndb` & Hand Off**: Persist annotations to a `.bndb` file and hand off dynamic validation to `x64dbg` or `frida`.

## Essential Commands & Scripting Cheatsheet

Complete Binary Ninja Python script (`bn_export_hlil.py` — works headless on Commercial/Enterprise or pasted into the GUI Python console):

```python
import sys
import binaryninja as bn

def export_hlil(target_path: str, out_path: str) -> None:
    with bn.load(target_path) as bv:
        bv.update_analysis_and_wait()
        with open(out_path, "w", encoding="utf-8") as f:
            f.write(f"// Arch: {bv.arch.name} | Entry: {hex(bv.entry_point)}\n")
            f.write(f"// Functions: {len(bv.functions)}\n\n")
            for func in bv.functions:
                if func.symbol and func.symbol.type == bn.SymbolType.ImportedFunctionSymbol:
                    continue
                f.write(f"// === {func.name} @ {hex(func.start)} ===\n")
                for line in func.hlil.root.lines if func.hlil else []:
                    f.write(f"{line}\n")
                f.write("\n")

if __name__ == "__main__":
    export_hlil(sys.argv[1], sys.argv[2])
```

Quick MLIL constant-argument trace snippet (run inside Binary Ninja Python Console):

```python
target_sym = bv.get_symbol_by_raw_name("strcmp")
if target_sym:
    for ref in bv.get_code_refs(target_sym.address):
        mlil_instr = ref.function.get_llil_at(ref.address).mlil
        print(hex(ref.address), "->", mlil_instr)
```

## Verification Checklist

- Confirm `bv.update_analysis_and_wait()` finishes without architecture/loader errors.
- Verify `len(bv.functions) > 0` and exported HLIL output is non-empty.
- If running headless Python on Windows, confirm `$env:BN_LICENSE` / license activation is valid before batch runs.

## Pitfalls & Skill Handoff

- **Free Edition Headless Limit**: `python script.py` calling `import binaryninja` fails without a Commercial/Enterprise headless license; run snippets inside the GUI Python console on Free, or use `ghidra` / `radare2` for headless CLI pipelines.
- **Packed / High-Entropy Code**: HLIL becomes stubby or empty on packed executables; unpack dynamically first.
- **IL Confusion**: Prefer **MLIL** (SSA form) for programmatic data-flow analysis rather than HLIL, because MLIL eliminates dead-store folding quirks.
- **Skill Handoff**: Hand off live Windows PE debugging/unpacking to `x64dbg`, headless free batch decompilation to `ghidra`, and `.NET` assemblies to `ilspy` / `dnspy`.
