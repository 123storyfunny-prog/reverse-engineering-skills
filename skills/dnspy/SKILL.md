---
name: dnspy
description: >-
  .NET (C#/VB/IL) assembly decompilation, live debugging, and IL/C# patching
  using dnSpy or dnSpyEx (dnSpy.exe / dnSpy-x86.exe / dnSpy.Console.exe).
  Activate when reversing or debugging .NET Framework/.NET Core Windows binaries.
---

# dnSpy / dnSpyEx — .NET Decompilation, Debugging & Patching

Standardized workflow for inspecting, decompiling, live-debugging, and editing .NET assemblies (`.exe` / `.dll`) on Windows using `dnSpy` (or its actively maintained `dnSpyEx` fork).

## Scope & Authorization Gate

- Inspect, debug, or patch only authorized .NET assemblies, owned builds, or CTF challenges.
- Treat unknown `.NET` executables as untrusted: inspect statically in Assembly Explorer first; attach the live debugger only inside an isolated VM/lab.
- Always work on a copy of the `.exe`/`.dll` before using `Edit Method (C#)` / `Edit IL Instructions` -> `Save Module`.

## Environment & Detection (Windows)

Check for `dnSpy` / `dnSpyEx` executables and confirm the target is a .NET CLR assembly in PowerShell 5.1:

```powershell
Get-Command dnSpy.exe, dnSpy-x86.exe, dnSpy.Console.exe -ErrorAction SilentlyContinue | Select-Object Name, Source
Get-ChildItem -Path "C:\tools", "C:\Program Files", "$env:USERPROFILE\Downloads" -Filter "dnSpy*.exe" -Recurse -ErrorAction SilentlyContinue | Select-Object FullName
```

Verify `.NET` CLR header (check `AssemblyName.GetAssemblyName` succeeds):

```powershell
try {
    [System.Reflection.AssemblyName]::GetAssemblyName((Resolve-Path ".\sample_copy.exe")) | Format-List Name, Version, ProcessorArchitecture
} catch {
    Write-Warning "Not a standard .NET managed assembly (may be native C/C++ or ReadyToRun/NativeAOT)."
}
```

If missing, install **dnSpyEx** (recommended modern fork supporting .NET 6/7/8+) from `dnSpyEx/dnSpy` releases on GitHub or via Scoop (`scoop bucket add extras; scoop install dnspyex`).

## Standard Workflow

1. **Verify Managed .NET & Bitness**: Confirm CLR metadata exists and check `ProcessorArchitecture` (`MSIL`, `X86`, or `Amd64`) so you launch `dnSpy-x86.exe` for 32-bit targets and `dnSpy.exe` (x64) for 64-bit targets.
2. **Static Decompilation & Search**: Drag the `.exe`/`.dll` into Assembly Explorer, inspect the Entry Point (`Right-click assembly -> Go to Entry Point`), and search strings/types (`Ctrl+Shift+K`).
3. **Headless Project Export (`dnSpy.Console.exe`)**: When you need plain `.cs` files on disk for code review or grep, export a Visual Studio project via CLI.
4. **Live Debugging**: Set breakpoints (`F9`) on key C# methods (e.g., license check, crypto helper, `Assembly.Load`), press `F5` (`Debug -> Start Debugging`), and inspect locals/memory/decrypted payloads at runtime.
5. **Patch & Save (Authorized Targets)**: Right-click a method -> `Edit Method (C#)` or `Edit IL Instructions`, compile, then `File -> Save Module...` to a new copy.

## Essential Commands & Scripting Cheatsheet

Headless C# project export using `dnSpy.Console.exe` in PowerShell 5.1:

```powershell
New-Item -ItemType Directory -Force -Path ".\dnspy_src" | Out-Null
& "C:\tools\dnSpyEx\dnSpy.Console.exe" -o ".\dnspy_src" ".\sample_copy.exe"
```

Targeted PowerShell search across exported `.cs` sources (e.g., crypto, networking, reflection):

```powershell
Get-ChildItem ".\dnspy_src" -Recurse -Filter "*.cs" |
  Select-String -Pattern "Aes|Rijndael|FromBase64String|Assembly\.Load|HttpClient|WebClient" |
  Select-Object Path, LineNumber, Line
```

Quick `.NET` module inspection in PowerShell (list referenced assemblies without executing):

```powershell
$asm = [System.Reflection.Assembly]::ReflectionOnlyLoadFrom((Resolve-Path ".\sample_copy.exe"))
$asm.GetReferencedAssemblies() | Select-Object Name, Version
```

## Verification Checklist

- Confirm `dnSpy.Console.exe` exited cleanly (`$LASTEXITCODE -eq 0`) and generated `.csproj` + `.cs` files in `.\dnspy_src`.
- Confirm architecture match (`dnSpy-x86.exe` vs `dnSpy.exe`) when live debugging so breakpoints bind (solid red dot, not hollow warning circle).
- If patching a signed strong-name assembly, verify whether strong-name signing or tamper checks break execution.

## Pitfalls & Skill Handoff

- **Legacy `dnSpy` vs `dnSpyEx`**: Original `0x4d4d/dnSpy` is archived and fails on newer .NET 6/7/8/9 assemblies; always prefer **dnSpyEx**.
- **Single-File / NativeAOT Bundles**: `.NET` single-file executables (`Bundle`) pack managed DLLs inside a native host—extract bundled assemblies or inspect via `ilspycmd` / single-file extractor before opening, whereas **NativeAOT** has no IL (hand off to `ghidra` / `ida-pro`).
- **Obfuscation (ConfuserEx / SmartAssembly / Dotfuscator)**: Heavily obfuscated control flow or string encryption may require dynamic dumping in `dnSpy` at `Assembly.Load` or `de4dot` cleanup first.
- **Skill Handoff**: Use `ilspy` (`ilspycmd`) for fast automated CLI decompilation pipelines; use `x64dbg` or `ghidra` for native C/C++ mixed-mode DLLs (`P/Invoke` targets).
