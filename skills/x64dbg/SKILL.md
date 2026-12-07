---
name: x64dbg
description: >-
  Dynamic debugging, memory dumping, IAT reconstruction, and script automation
  for Windows x86/x64 PE binaries using x64dbg (x64dbg.exe / x32dbg.exe).
  Activate when debugging Windows executables or DLLs, unpacking, or tracing runtime state.
---

# x64dbg — Windows x86/x64 Dynamic Debugging & Unpacking

Standardized workflow for live debugging, API/memory breakpoints, unpacking, Scylla IAT rebuilding, and debugger scripting for 32-bit and 64-bit Windows PE targets.

## Scope & Authorization Gate

- Debug only authorized binaries, owned builds, CTF challenges, or approved malware-lab specimens.
- **Mandatory Lab Rule**: Debugging executes target code live—always run unknown or suspicious PE binaries inside an isolated VM/sandbox with snapshots enabled, never on a production host.
- Always debug a working copy so self-modifying/patching operations or `.dd64`/`.dd32` databases do not touch originals.

## Environment & Detection (Windows)

Check binary paths and target PE architecture in PowerShell 5.1:

```powershell
Get-Command x64dbg.exe, x32dbg.exe, x96dbg.exe -ErrorAction SilentlyContinue | Select-Object Name, Source
Get-ChildItem -Path "C:\tools", "C:\Program Files", "$env:USERPROFILE\Downloads" -Filter "x64dbg.exe" -Recurse -ErrorAction SilentlyContinue | Select-Object FullName
```

Check PE bitness (`PE32` -> `x32dbg.exe`, `PE32+` -> `x64dbg.exe`) before launching:

```powershell
$bytes = [System.IO.File]::ReadAllBytes(".\sample_copy.exe")
$peOff = [BitConverter]::ToInt32($bytes, 0x3C)
$magic = [BitConverter]::ToUInt16($bytes, $peOff + 0x18)
if ($magic -eq 0x10B) { "PE32 -> use x32dbg.exe" } elseif ($magic -eq 0x20B) { "PE32+ -> use x64dbg.exe" } else { "Unknown PE magic" }
```

If missing, install via Scoop (`scoop bucket add extras; scoop install x64dbg`) or download the official release from `x64dbg/x64dbg` on GitHub.

## Standard Workflow

1. **Match Bitness**: Open 32-bit PE targets in `x32dbg.exe` and 64-bit PE targets in `x64dbg.exe` (or use `x96dbg.exe` launcher).
2. **Configure Initial Breakpoints**: Pause at System Breakpoint / Entry Point (`Preferences -> Events`), disable intrusive exceptions only if needed, and note anti-debug checks (`IsDebuggerPresent`, `NtQueryInformationProcess`).
3. **Set Targeted Breakpoints**: Break on key Windows APIs (`bp VirtualAlloc`, `bp WriteProcessMemory`, `bp CreateFileW`, `bp CryptDecrypt`) or RVA offsets computed from static analysis.
4. **Trace, Inspect & Dump**: Step (`F7` Step Into / `F8` Step Over / `Ctrl+F9` Execute till Return), dump memory regions at OEP (Original Entry Point), and reconstruct imports via built-in **Scylla** (`Plugins -> Scylla`, `IAT Autosearch -> Get Imports -> Dump -> Fix Dump`).
5. **Feed Static Tools**: Open the dumped/unpacked PE back in `ghidra` or `ida-pro` for clean decompilation.

## Essential Commands & Scripting Cheatsheet

x64dbg CLI / Script bar commands (also usable inside `.txt` debugger scripts via `Script -> Load`):

```text
// Breakpoints & Execution
bp VirtualAlloc
bp kernelbase.CreateFileW
bphws 00007FF712341000, x, 1   // Hardware execute breakpoint
SetBPX GetProcAddress          // Alias for software bp
erun                           // Run and pass exception to program
sti                            // Step into (F7)
sto                            // Step over (F8)
rtr                            // Run to return (Ctrl+F9)

// Inspection & Dumping
d rax                          // Follow RAX in Dump
dis cip                        // Disassemble at current RIP/EIP
savedata "C:\lab\out_buf.bin", rcx, rdx   // Dump buffer: address, size
dump "C:\lab\mem_region.bin", base, size

// Anti-Debug Quick Tweak (x64 PEB.BeingDebugged)
mov byte:[peb()+2], 0
```

Example x64dbg trace-and-dump script (`trace_alloc.txt` — load in Script tab and run with `Space`):

```text
cls
log "Starting VirtualAlloc monitor..."
bp VirtualAlloc
erun
loop:
  log "VirtualAlloc size={arg.get(1)} protect={arg.get(3)}"
  rtr
  log "Allocated buffer at {rax}"
  erun
  jmp loop
```

## Verification Checklist

- Confirm `x32dbg.exe` / `x64dbg.exe` matches PE bitness (`0x10B` vs `0x20B`).
- Confirm breakpoints resolve to valid module addresses (`Log` tab shows `Breakpoint at ... set!` without `Invalid address`).
- If unpacking with Scylla, verify every import in `Get Imports` is valid (green `YES`) before `Fix Dump`, and test the fixed PE header in `ghidra` or `radare2`.
- Remove temporary dump artifacts or `.dd32`/`.dd64` files outside the lab folder.

## Pitfalls & Skill Handoff

- **32-bit vs 64-bit Mismatch**: `x64dbg.exe` refuses 32-bit targets and `x32dbg.exe` refuses 64-bit targets—always check the PE optional header magic first.
- **Anti-Debug Detection**: Targets checking `PEB.BeingDebugged`, `NtGlobalFlag`, `RDTSC`, or hardware breakpoints can detect standard attachment; use ScyllaHide (in an authorized lab) or inspect checks statically first.
- **ASLR Offset Drift**: Use `mod.base("module.exe") + <RVA>` in commands instead of hardcoded absolute addresses across restarts.
- **Skill Handoff**: Use `ghidra` or `ida-pro` for static RVA discovery and post-dump decompilation; use `dnspy` instead if the target is a `.NET` CLR binary, or `ollydbg` only for legacy 32-bit plugins.
