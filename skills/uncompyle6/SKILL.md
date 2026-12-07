---
name: uncompyle6
description: >-
  Python bytecode (.pyc) decompilation for Python 1.0–3.8 using uncompyle6,
  with magic-number version checks, PyInstaller triage, and pycdc/dis fallbacks
  for Python 3.9+. Activate when recovering source from .pyc or frozen Python binaries.
---

# Uncompyle6 — Python `.pyc` Bytecode Decompilation

Standardized workflow for checking `.pyc` magic headers, decompiling Python 1.0–3.8 bytecode with `uncompyle6`, handling PyInstaller-extracted `.pyc` files, and routing Python 3.9+ bytecode to compatible fallbacks.

## Scope & Authorization Gate

- Decompile only authorized `.pyc` bytecode, owned Python builds, incident-response artifacts, or CTF challenges.
- Never `import` or execute unknown `.pyc` files (loading a module runs top-level code); inspect headers and disassemble/decompile statically only.
- Always work on a copy of the `.pyc` or extracted archive and output `.py` files to a separate directory.

## Environment & Detection (Windows)

Check `uncompyle6` (and fallback `pycdc` if installed) in PowerShell 5.1:

```powershell
Get-Command uncompyle6, pycdc -ErrorAction SilentlyContinue | Select-Object Name, Source
python -m pip show uncompyle6 xdis
uncompyle6 --version
```

If missing:

```powershell
python -m pip install uncompyle6
```

## Standard Workflow

1. **Inspect `.pyc` Magic Number First**: Read the first 4 bytes of the `.pyc` file to determine the exact Python version that compiled it before running `uncompyle6`.
2. **Route by Python Version Ceiling**:
   - **Python 1.0 – 3.8**: Proceed with `uncompyle6`.
   - **Python 3.9 – 3.13+**: `uncompyle6` does **not** support 3.9+ bytecode—use `pycdc` (Decompyle++) or `decompyle3` (limited 3.7–3.8), and fall back to Python's `dis` + `marshal` inspection using a matching Python interpreter.
3. **Fix Stripped Headers (If From PyInstaller/py2exe)**: Verify the `.pyc` has a valid 16-byte header (Python 3.7+) or 12-byte/8-byte header; `pyinstxtractor.py` normally reconstructs headers automatically.
4. **Batch Decompile**: Run `uncompyle6 -o <out_dir>` across target `.pyc` files.
5. **Validate Decompiled `.py`**: Syntax-check recovered Python code with `python -m py_compile` (without executing it).

## Essential Commands & Scripting Cheatsheet

Check `.pyc` header magic bytes safely in PowerShell 5.1 / Python (zero code execution):

```powershell
python -c "import importlib.util, struct, sys; p=sys.argv[1]; data=open(p,'rb').read(16); print('Hex:', data.hex()); print('Magic int:', struct.unpack('<H', data[:2])[0])" .\sample_copy.pyc
```

Common magic numbers for quick triage:
- `3394` (`0x0D42`): Python 3.7 -> supported by `uncompyle6`
- `3413` (`0x0D55`): Python 3.8 -> supported by `uncompyle6`
- `3425` (`0x0D61`): Python 3.9 -> **use `pycdc` / `dis`**
- `3439` (`0x0D6F`): Python 3.10 -> **use `pycdc` / `dis`**
- `3495` (`0x0DA7`): Python 3.11 -> **use `pycdc` / `dis`**
- `3531` (`0x0DCB`): Python 3.12 -> **use `pycdc` / `dis`**

Decompile single or multiple `.pyc` files with `uncompyle6`:

```powershell
New-Item -ItemType Directory -Force -Path ".\pyc_src" | Out-Null

# Single file
uncompyle6 -o .\pyc_src .\sample_copy.pyc

# Recursive directory of .pyc files
Get-ChildItem ".\extracted_pyc" -Recurse -Filter "*.pyc" | ForEach-Object {
    uncompyle6 -o .\pyc_src $_.FullName
}
```

Safe static disassembly fallback for Python 3.9+ (inspect code objects without executing them — run under the same Python minor version as the `.pyc`):

```python
import dis
import marshal
import sys

def dump_pyc_disassembly(pyc_path: str, header_size: int = 16) -> None:
    with open(pyc_path, "rb") as f:
        f.read(header_size)  # 16 bytes for Python 3.7+
        code_obj = marshal.load(f)
    print(f"=== Disassembly: {pyc_path} ===")
    dis.dis(code_obj)

if __name__ == "__main__":
    dump_pyc_disassembly(sys.argv[1])
```

## Verification Checklist

- Confirm `.pyc` magic version is `<= 3.8` before expecting clean `uncompyle6` output.
- Confirm `uncompyle6` exited with `$LASTEXITCODE -eq 0` and generated `.py` files in `.\pyc_src` without `Parse error` blocks.
- Run `python -m py_compile .\pyc_src\sample_copy.py` to confirm syntactically valid Python.

## Pitfalls & Skill Handoff

- **Python 3.9+ Unsupported Error**: `uncompyle6` raises `Unsupported Python version` or `Unknown magic number` for Python 3.9–3.13+—this is an upstream limitation, not a broken install; switch to `pycdc` (`zrax/pycdc`) or `dis.dis()`.
- **Headerless / Encrypted PyInstaller Payloads**: Older `py2exe` or custom PyInstaller `--key` builds encrypt `.pyc` blobs or strip the 16-byte header; check extracted `PYZ-00.pyz_extracted` and verify magic bytes first.
- **Native `.pyd` Extensions**: `.pyd` files are compiled C/Cython Windows DLLs, not `.pyc` bytecode—do not feed `.pyd` to `uncompyle6`.
- **Skill Handoff**: Hand off `.pyd` / Cython / PyInstaller native bootloader analysis to `ghidra` or `ida-pro`, and Windows runtime dumping of packed Python EXEs to `x64dbg` or `frida`.
