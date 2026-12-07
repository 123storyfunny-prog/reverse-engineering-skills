---
name: ilspy
description: >-
  Open-source .NET (C#/IL) assembly decompilation via ILSpy GUI and headless CLI
  (ilspycmd). Activate when batch-decompiling .NET DLLs/EXEs, NuGet packages, or
  inspecting IL/C# types from the command line.
---

# ILSpy — Open-Source .NET & `ilspycmd` Headless Decompilation

Standardized workflow for fast, reproducible C# and IL decompilation of `.NET` assemblies using `ILSpy.exe` and the cross-platform `ilspycmd` CLI tool on Windows.

## Scope & Authorization Gate

- Decompile only authorized `.NET` assemblies, owned builds, open-source packages, or CTF challenges.
- `ilspycmd` performs static metadata/IL decompilation without executing target code; never run untrusted binaries directly on the host.
- Export decompiled sources into a separate output directory (`.\ilspy_out`) and never overwrite original binaries.

## Environment & Detection (Windows)

Check `dotnet` SDK, `ilspycmd` global tool, and `ILSpy.exe` in PowerShell 5.1:

```powershell
Get-Command dotnet, ilspycmd, ILSpy.exe -ErrorAction SilentlyContinue | Select-Object Name, Source
ilspycmd --version
```

If `ilspycmd` is missing (requires .NET SDK):

```powershell
dotnet tool install -g ilspycmd
# Optional GUI via Winget:
winget install icsharpcode.ILSpy
```

## Standard Workflow

1. **Verify .NET Assembly & Dependencies**: Locate target `.dll` / `.exe` and keep companion dependency `.dll`s in the same directory (or pass `-r <ref_dir>`) so `ilspycmd` resolves types cleanly.
2. **List Types First (Large Assemblies)**: Use `ilspycmd -l` to inspect namespaces and classes before dumping thousands of files.
3. **Batch Export Full C# Project**: Run `ilspycmd -p -o <out_dir> <assembly>` to generate a build-ready `.csproj` + organized `.cs` tree.
4. **Targeted Inspection (C# or Raw IL)**: Use `-t <FullTypeName>` for a single class or `-il` when compiler-optimized constructs look ambiguous in C#.
5. **Search & Audit**: Search exported `.cs` sources with PowerShell `Select-String` and hand off any live debugging/patching needs to `dnspy`.

## Essential Commands & Scripting Cheatsheet

Essential `ilspycmd` CLI commands in PowerShell 5.1:

```powershell
# 1. List classes, interfaces, structs, and enums in an assembly
ilspycmd -l class,interface,struct .\sample_copy.dll

# 2. Decompile full assembly into a C# project (.csproj + .cs files)
New-Item -ItemType Directory -Force -Path ".\ilspy_out" | Out-Null
ilspycmd -p -o .\ilspy_out .\sample_copy.dll

# 3. Decompile a single specific type to stdout or file
ilspycmd -t MyNamespace.AuthValidator .\sample_copy.dll > .\AuthValidator.cs

# 4. Inspect raw IL instructions instead of C# (useful for obfuscated/async code)
ilspycmd -il -t MyNamespace.AuthValidator .\sample_copy.dll

# 5. Specify extra reference search path and C# language version
ilspycmd -r .\lib_deps -lv CSharp11_0 -p -o .\ilspy_out .\sample_copy.dll
```

Batch decompile all `.dll` / `.exe` managed files in a folder (`decompile_all.ps1` snippet):

```powershell
$outRoot = ".\ilspy_batch"
Get-ChildItem ".\target_bin" -Include *.dll, *.exe -Recurse | ForEach-Object {
    try {
        [void][System.Reflection.AssemblyName]::GetAssemblyName($_.FullName)
        $dest = Join-Path $outRoot $_.BaseName
        New-Item -ItemType Directory -Force -Path $dest | Out-Null
        ilspycmd -r $_.DirectoryName -p -o $dest $_.FullName
        Write-Host "[+] Decompiled $($_.Name) -> $dest"
    } catch {
        Write-Host "[-] Skipped native/non-CLR file: $($_.Name)"
    }
}
```

## Verification Checklist

- Confirm `ilspycmd --version` works and decompilation returns `$LASTEXITCODE -eq 0`.
- Verify `.csproj` and `.cs` files exist in `.\ilspy_out` (`(Get-ChildItem .\ilspy_out -Recurse -Filter *.cs).Count -gt 0`).
- Spot-check decompiled files for `// error` or unresolved external assembly comments; if present, re-run with `-r <dependency_dir>`.

## Pitfalls & Skill Handoff

- **Missing `.NET` Desktop/Framework Reference Assemblies**: Decompiling without `-r` can leave base/third-party types unresolved; pass `-r` pointing to the app's own folder.
- **No Interactive Debugger or IL Editor**: Unlike `dnspy`, ILSpy is read-only static decompilation—it cannot set breakpoints or save patched modules.
- **NativeAOT / Mixed-Mode C++**: `ilspycmd` rejects native binaries (`PE file does not contain any managed metadata`); check `GetAssemblyName` first.
- **Skill Handoff**: Hand off interactive debugging and IL/C# patching to `dnspy`, and native/PInvoke `.dll` binaries to `ghidra` or `ida-pro`.
