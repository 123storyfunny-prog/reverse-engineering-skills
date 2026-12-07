---
name: jd-gui
description: >-
  Java bytecode (.jar, .class, .war) decompilation and source export using
  JD-GUI (jd-gui.exe / jd-gui.jar) with javap and CLI fallbacks. Activate when
  inspecting compiled Java archives or classes with JD-GUI.
---

# JD-GUI — Java `.jar` / `.class` Decompilation & Source Export

Standardized workflow for inspecting compiled Java archives (`.jar`, `.war`, `.class`) using JD-GUI, exporting source archives, and falling back to CLI bytecode/decompiler tools when headless automation is required.

## Scope & Authorization Gate

- Inspect only authorized Java applications, owned builds, open-source dependencies, or CTF challenges.
- Never execute untrusted `.jar` files (`java -jar untrusted.jar`); load them passively inside JD-GUI or extract/decompile statically.
- Work on a copy of the `.jar`/`.class` files and export sources into a clean output folder.

## Environment & Detection (Windows)

Check Java runtime (`java`, `javap`, `jar`) and JD-GUI availability in PowerShell 5.1:

```powershell
Get-Command java, javap, jar, jd-gui.exe -ErrorAction SilentlyContinue | Select-Object Name, Source
Get-ChildItem -Path "C:\tools", "C:\Program Files", "$env:USERPROFILE\Downloads" -Filter "jd-gui*" -Recurse -ErrorAction SilentlyContinue | Select-Object FullName
java -version
```

If missing:
- Install JD-GUI from `java-decompiler/jd-gui` on GitHub (Windows `.exe` or cross-platform `.jar`).
- Ensure Java (`jdk` / `jre`) is installed if running `jd-gui-*.jar` or `javap` (`winget install EclipseAdoptium.Temurin.21.JDK`).

## Standard Workflow

1. **Inspect Archive Structure First**: List archive entries with `jar tf` without executing anything to see packages, manifests, and nested libraries.
2. **Load in JD-GUI**: Launch `jd-gui.exe` (or `java -jar jd-gui.jar`) and open the `.jar` or `.class` file.
3. **Export Full Source Archive**: Use `File -> Save All Sources` (`Ctrl+Alt+S`) in JD-GUI to export a `<name>.src.zip`, then unzip it in PowerShell for fast text searching.
4. **Verify Ambiguous Methods with `javap`**: When JD-GUI hits modern Java bytecode quirks (`invokedynamic`, lambdas, Java 17+ records/switch expressions), inspect exact bytecode via `javap -c -p -v`.
5. **CLI Headless Fallback (Optional)**: For automated/headless pipelines where GUI interaction isn't viable, invoke a CLI decompiler (`cfr.jar` or `fernflower.jar`).

## Essential Commands & Scripting Cheatsheet

PowerShell 5.1 commands for safe Java archive triage, launching JD-GUI, and inspecting bytecode:

```powershell
# 1. List all classes and resources inside a JAR safely
jar tf .\app_copy.jar | Select-String "\.class$|MANIFEST\.MF$"

# 2. Launch JD-GUI on a target JAR
Start-Process "C:\tools\jd-gui\jd-gui.exe" -ArgumentList ".\app_copy.jar"
# Or via JAR:
# Start-Process "java" -ArgumentList '-jar "C:\tools\jd-gui\jd-gui-1.6.6.jar" ".\app_copy.jar"'

# 3. Extract JD-GUI's exported .src.zip and search for secrets/endpoints
Expand-Archive -Path ".\app_copy.src.zip" -DestinationPath ".\jd_src" -Force
Get-ChildItem ".\jd_src" -Recurse -Filter "*.java" |
  Select-String -Pattern "SecretKey|Cipher|MessageDigest|jdbc:|http://|https://"

# 4. Disassemble raw JVM bytecode for a single class (authoritative truth)
javap -cp .\app_copy.jar -c -p -v com.example.AuthCheck > .\AuthCheck_bytecode.txt
```

Headless CLI fallback (when automated batch output is needed without clicking GUI menus, using CFR):

```powershell
New-Item -ItemType Directory -Force -Path ".\cfr_src" | Out-Null
java -jar "C:\tools\cfr.jar" .\app_copy.jar --outputdir .\cfr_src
```

## Verification Checklist

- Confirm `jar tf .\app_copy.jar` succeeds and identifies `.class` files (not an Android `.apk` / `.dex`).
- Verify exported `.\jd_src` contains readable `.java` files (`(Get-ChildItem .\jd_src -Recurse -Filter *.java).Count -gt 0`).
- Cross-check any `// INTERNAL ERROR //` decompilation blocks against `javap -c -p` output.

## Pitfalls & Skill Handoff

- **GUI-Only Tool**: Official JD-GUI (`jd-gui`) has no built-in headless CLI export flag—always use `Save All Sources` in GUI or pair with CFR/Fernflower/Vineflower for batch CLI jobs.
- **Modern Java Bytecode (Java 17/21+)**: Older JD-GUI releases (1.6.x) can fail on newer classfile major versions (`61+`) with `INTERNAL ERROR`; verify with `javap` or switch to CFR/Vineflower.
- **Wrong Tool for Android APKs**: JD-GUI cannot read `.dex` or `.apk` files directly—do not waste time converting `dex2jar` when `jadx` handles APKs natively and cleanly.
- **Skill Handoff**: Hand off Android `.apk`/`.dex` targets to `jadx`, APK resource/Smali patching to `apktool`, and runtime hooking to `frida`.
