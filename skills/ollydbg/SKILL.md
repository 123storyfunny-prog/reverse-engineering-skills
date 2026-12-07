---
name: ollydbg
description: >-
  Legacy 32-bit Windows PE debugging and quick assembly patching using OllyDbg
  (v1.10 / v2.01, OLLYDBG.EXE). Activate when the user specifically requests
  OllyDbg or analyzes legacy 32-bit x86 Windows executables with classic Olly plugins.
---

# OllyDbg — Legacy 32-Bit Windows PE Debugging

Standardized workflow for debugging 32-bit x86 Windows PE executables with OllyDbg, navigating strings/intermodular calls, and dumping unpacked 32-bit images.

## Scope & Authorization Gate

- Debug only authorized 32-bit binaries, legacy owned software, or CTF/training exercises.
- **Mandatory Lab Rule**: OllyDbg executes target code dynamically—run unknown samples strictly inside an isolated VM/lab environment with snapshots.
- Always work on a copy of the binary; keep `.udd` and `.bak` session files inside the working directory.

## Environment & Detection (Windows)

Verify `OLLYDBG.EXE` availability and confirm the target is **32-bit x86 PE (`0x10B`)** before starting:

```powershell
Get-Command OLLYDBG.EXE, ollydbg.exe -ErrorAction SilentlyContinue | Select-Object Name, Source
Get-ChildItem -Path "C:\tools", "C:\Program Files (x86)", "$env:USERPROFILE\Downloads" -Filter "*ollydbg*.exe" -Recurse -ErrorAction SilentlyContinue | Select-Object FullName

$bytes = [System.IO.File]::ReadAllBytes(".\sample_copy.exe")
$peOff = [BitConverter]::ToInt32($bytes, 0x3C)
$magic = [BitConverter]::ToUInt16($bytes, $peOff + 0x18)
if ($magic -ne 0x10B) { Write-Warning "NOT a 32-bit PE (magic=0x$($magic.ToString('X'))). Hand off to x64dbg." } else { "PE32 verified for OllyDbg" }
```

If missing, download the official release from `ollydbg.de` (v1.10 for classic plugins like OllyDumpEx, or v2.01).

## Standard Workflow

1. **Verify 32-Bit x86 Architecture**: Confirm `PE32` (`0x10B`). If `PE32+` (`0x20B`) or `.NET`, immediately switch to `x64dbg` or `dnspy`.
2. **Launch & Load Cleanly**: Start `OLLYDBG.EXE` (run elevated only if attaching to an elevated lab target) and open `sample_copy.exe` (OllyDbg pauses at Entry Point by default).
3. **Locate Code of Interest**:
   - Press `Ctrl+N` to list intermodular API calls (`MessageBoxA`, `CreateFileW`, `VirtualAlloc`, `strcmp`).
   - Right-click CPU pane -> `Search for -> All referenced text strings` to jump straight to key references.
   - Press `Ctrl+G` to jump to an RVA/expression.
4. **Breakpoint & Step Execution**: Set software breakpoints (`F2`), step into (`F7`), step over (`F8`), run (`F9`), or execute until return (`Ctrl+F9`).
5. **Patch or Dump (If Authorized)**: Assemble quick changes (`Space`), save patched bytes (`Right-click -> Copy to executable -> All modifications -> Save file`), or dump unpacked 32-bit memory via **OllyDumpEx** plugin and rebuild IAT.

## Essential Commands & Scripting Cheatsheet

Launch OllyDbg directly onto a 32-bit target with optional CLI arguments from PowerShell 5.1:

```powershell
& "C:\tools\ollydbg\OLLYDBG.EXE" ".\sample_copy.exe" arg1 arg2
```

Essential OllyDbg shortcut & expression reference:

```text
Navigation & Search:
  Ctrl+G              Go to address / symbol / RVA expression
  Ctrl+N              View all intermodular calls (imported APIs)
  Alt+E               Executable modules list
  Alt+M               Memory map (inspect RWX / unpacked sections)
  Alt+B               Breakpoints window

Execution Control:
  F2                  Toggle INT3 software breakpoint
  F4                  Run to cursor selection
  F7 / F8             Step Into / Step Over
  F9 / Ctrl+F9        Run / Execute till Return
  Ctrl+F2             Restart target process

Editing & Expressions:
  Space               Assemble instruction at EIP/cursor
  Ctrl+E              Binary edit selected bytes
  [ESP+4]             Inspect first __stdcall/__cdecl stack argument at call entry
```

## Verification Checklist

- Confirm target PE magic is `0x10B` (`PE32`) and not `PE32+` (`0x20B`).
- Verify breakpoints remain intact after ASLR rebase or target restart (enable/disable dynamic base only on lab copies if needed, or resolve via `Alt+E` module base).
- If patching or dumping, verify the saved output binary runs cleanly in the lab VM and passes hash/behavior comparison.

## Pitfalls & Skill Handoff

- **Strictly 32-Bit Only**: OllyDbg **cannot** debug 64-bit (`x64`) executables or modern WOW64 edge cases reliably—use `x64dbg` (`x64dbg.exe` / `x32dbg.exe`) as the modern default unless OllyDbg v1.10 plugins are explicitly required.
- **Windows 10/11 Compatibility**: Old OllyDbg v1.10 builds may hit WOW64/ASLR/TLS-callback quirks on modern Windows 11; verify `Events` pause options (`WinMain` vs `System breakpoint`) and avoid running untrusted `.udd`/plugin DLLs.
- **Anti-Debug Vulnerability**: Vanilla OllyDbg is easily detected by window-title checks (`OLLYDBG`), `PEB.BeingDebugged`, and `OutputDebugString` tricks.
- **Skill Handoff**: Hand off 64-bit PE or modern anti-debug targets to `x64dbg`, static decompilation to `ghidra` or `ida-pro`, and `.NET` binaries to `dnspy`.
