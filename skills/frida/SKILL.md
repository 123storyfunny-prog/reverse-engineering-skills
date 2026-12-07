---
name: frida
description: >-
  Dynamic binary instrumentation, runtime hooking, API tracing, and SSL/root
  inspection on Android, iOS, and Windows using Frida (frida, frida-ps,
  frida-trace, frida-server). Activate for runtime hooks or Frida JS scripts.
---

# Frida — Dynamic Instrumentation & Runtime Hooking

Standardized workflow for enumerating targets, matching `frida` client/server versions, spawning or attaching to processes, and writing Java/Native Frida JavaScript hooks on Windows and mobile lab devices.

## Scope & Authorization Gate

- Instrument only authorized applications, owned builds, bug-bounty scoped apps, or CTF challenges inside a controlled lab device/emulator/VM.
- Frida injects executable JS into live processes—never attach to unauthorized targets or production systems.
- Always keep hook scripts non-destructive and log cleanly to stdout/files inside the working folder.

## Environment & Detection (Windows)

Check `frida-tools`, client version, connected USB devices, and ADB availability in PowerShell 5.1:

```powershell
Get-Command frida, frida-ps, frida-trace, adb -ErrorAction SilentlyContinue | Select-Object Name, Source
frida --version
frida-ps -Ua   # List running applications on USB device (Android/iOS)
frida-ps -a    # List local Windows processes
```

If missing:

```powershell
python -m pip install frida-tools
```

Check remote `frida-server` version on Android (must **exact-match** host `frida --version`):

```powershell
adb shell "/data/local/tmp/frida-server --version"
```

## Standard Workflow

1. **Verify Exact Client/Server Version Match**: Confirm host `frida --version` matches device `frida-server --version` (major.minor.patch).
2. **Enumerate Target Package / PID**: Run `frida-ps -Ua` (USB apps) or `frida-ps -Uai` (installed apps) to obtain exact package identifier or process name.
3. **Trace APIs Quickly (`frida-trace`)**: Use `frida-trace` to auto-generate handler stubs for native exports or Objective-C/Java methods before writing custom hooks.
4. **Spawn vs Attach**:
   - Use **Spawn (`-f <pkg>`)** to hook early startup checks (root detection, anti-tamper, JNI `RegisterNatives`, crypto init).
   - Use **Attach (`-n <name>` / `-p <pid>`)** when the target is already running past initialization.
5. **Run Custom Hook Script (`-l hook.js`)**: Combine `Java.perform(...)` (managed Android) and `Interceptor.attach(...)` (native `.so` / Windows DLL).

## Essential Commands & Scripting Cheatsheet

PowerShell 5.1 CLI commands for spawning, attaching, and tracing:

```powershell
# Spawn Android app from start with custom script (no-pause auto-resumes or omit for manual %resume)
frida -U -f com.example.target -l .\hooks\inspect.js

# Attach to already-running USB app by name
frida -U -n "TargetApp" -l .\hooks\inspect.js

# Attach to local Windows process and trace WinAPI export
frida-trace -n "sample_copy.exe" -i "kernel32.dll!CreateFileW" -i "crypt32.dll!Crypt*"

# Trace Android Java method or native .so function
frida-trace -U -f com.example.target -j "com.example.target.Auth*!*"
frida-trace -U -f com.example.target -i "libnative.so!verify*"
```

Complete dual-mode Frida hook template (`inspect.js` — handles Android Java hooks + native `Interceptor.attach`):

```javascript
'use strict';

// 1. Android Java / Kotlin class hook (safe guard when Java VM is present)
if (typeof Java !== 'undefined' && Java.available) {
  Java.perform(function () {
    console.log('[*] Java VM attached');
    try {
      const TargetClass = Java.use('com.example.target.CryptoHelper');
      TargetClass.verifyToken.implementation = function (token) {
        console.log('[Java] CryptoHelper.verifyToken arg:', token);
        const result = this.verifyToken(token);
        console.log('[Java] CryptoHelper.verifyToken ret:', result);
        return result;
      };
    } catch (err) {
      console.log('[!] Java hook skipped/error:', err.message);
    }
  });
}

// 2. Native C/C++ export hook (works on Android .so, iOS dylib, or Windows DLL)
function hookNativeExport(moduleName, exportName) {
  const addr = Module.findExportByName(moduleName, exportName);
  if (!addr) {
    console.log('[-] Export not found:', moduleName, exportName);
    return;
  }
  console.log('[+] Hooking', moduleName + '!' + exportName, '@', addr);
  Interceptor.attach(addr, {
    onEnter: function (args) {
      this.arg0 = args[0];
      console.log('[Native enter]', exportName, 'arg0=', args[0]);
    },
    onLeave: function (retval) {
      console.log('[Native leave]', exportName, 'ret=', retval);
    }
  });
}

// Example: wait briefly or hook immediate module
setImmediate(function () {
  hookNativeExport(null, 'strcmp');
});
```

## Verification Checklist

- Confirm `frida --version` equals device `frida-server --version` (no `Incompatible version` error).
- Confirm `frida-ps -Ua` lists the target device and package before running `-f`.
- Verify hook script outputs expected `[+] Hooking ...` / `[Java]` / `[Native]` lines without crashing the target process.

## Pitfalls & Skill Handoff

- **Version Mismatch Crash**: Even a patch-level mismatch (`16.5.2` vs `16.5.9`) between `frida-tools` and `frida-server` causes protocol timeouts or crashes—always match exact versions.
- **Early Native Library Timing (`dlopen`)**: Native `.so` libraries loaded lazily via `System.loadLibrary` do not exist at process spawn; hook `android_dlopen_ext` / `dlopen` and attach your `Interceptor` in `onLeave` once the `.so` finishes loading.
- **Obfuscated / R8 Class Names**: Never guess obfuscated Java class names—check un-deobfuscated names in `jadx` or `apktool` first.
- **Skill Handoff**: Hand off interactive one-command mobile exploration (SSL pinning, root bypass, keychain/memory dumps) to `objection`, static APK mapping to `jadx`, and non-rooted APK Gadget injection to `apktool` / `objection`.
