---
name: objection
description: >-
  Runtime mobile exploration, automated hooking, SSL pinning/root checks, and
  non-rooted Frida Gadget APK patching powered by Frida (objection). Activate
  when exploring Android/iOS runtime memory, classes, keystores, or patching APKs.
---

# Objection — Frida-Powered Mobile Runtime Exploration

Standardized workflow for interactive mobile application assessment on Android and iOS using `objection` (built on Frida), plus `patchapk` for non-rooted lab devices.

## Scope & Authorization Gate

- Run `objection` only against authorized Android/iOS apps, owned builds, bug-bounty scoped targets, or CTF challenges on lab devices/emulators.
- Do not install patched APKs or disable security controls on production user devices.
- Always back up original `.apk`/`.ipa` artifacts before running `objection patchapk`.

## Environment & Detection (Windows)

Check `objection`, `frida`, `adb`, and APK build tools (`apktool`, `zipalign`, `apksigner` required for `patchapk`) in PowerShell 5.1:

```powershell
Get-Command objection, frida, frida-ps, adb -ErrorAction SilentlyContinue | Select-Object Name, Source
objection version
frida --version
```

If missing:

```powershell
python -m pip install objection
```

## Standard Workflow

1. **Prepare Device & Frida Target**: Start matching `frida-server` on a rooted/jailbroken lab device (or connect to an app already patched with Frida Gadget).
2. **Start Interactive Session (`explore`)**: Attach or spawn with `objection -g <package_id> explore` (or `-N` for non-USB network host).
3. **Inspect Environment & Storage**: Run `env`, dump Android keystores/SharedPreferences or iOS Keychain/NSUserDefaults, and inspect loaded modules.
4. **Explore & Watch Classes/Methods**: List classes (`android hooking list classes`), list methods, and watch invocations (`android hooking watch class_method ... --dump-args --dump-return`) to validate static findings.
5. **Test Runtime Defenses or Patch Non-Rooted APK**: Toggle `android sslpinning disable` / `android root disable` in authorized testing, or run `objection patchapk` on a lab copy if no rooted device is available.

## Essential Commands & Scripting Cheatsheet

Launch `objection` from PowerShell 5.1 (interactive or non-interactive startup command):

```powershell
# Interactive attach/spawn by package identifier
objection -g com.example.target explore

# Run one-shot startup command non-interactively (useful for scripted checks)
objection -g com.example.target explore --startup-command "android hooking list classes"

# Patch a copy of an APK with Frida Gadget for a non-rooted lab device
# (Requires apktool, zipalign, apksigner/jarsigner & matching Gadget download)
objection patchapk --source .\app_copy.apk
```

Essential commands inside the `objection` REPL:

```text
# General / Memory
env
memory list modules
memory search "41 42 43 44" --string
jobs list

# Android Exploration & Hooking
android hooking list classes
android hooking search classes Auth
android hooking list class_methods com.example.target.AuthManager
android hooking watch class_method com.example.target.AuthManager.login --dump-args --dump-return --dump-backtrace
android hooking set return_value com.example.target.AuthManager.isPremium true
android keystore list
android intent launch_activity com.example.target.DebugActivity
android sslpinning disable
android root disable

# iOS Exploration & Hooking
ios info binary
ios keychain dump
ios nsuserdefaults get
ios hooking list classes
ios hooking watch method "-[AuthManager validate]" --dump-args --dump-return
ios sslpinning disable
```

## Verification Checklist

- Confirm `objection version` and `frida --version` run cleanly without Python dependency conflicts.
- Confirm `env` inside `objection` prints app sandbox directories (`filesDirectory`, `cacheDirectory`, etc.).
- When watching a method, confirm `jobs list` shows the active hook job and triggering the UI feature logs arguments/returns.
- If using `patchapk`, verify the output `*.objection.apk` installs and connects over USB (`frida-ps -U` shows `Gadget`).

## Pitfalls & Skill Handoff

- **Frida 16+ / Python Version Compatibility**: Some older `objection` releases lag behind bleeding-edge `frida` or Python 3.12+ changes (`pkg_resources` / `setuptools`); if `objection` fails to import, install `setuptools` or pin compatible `frida`/`objection` versions in a dedicated `venv`.
- **`patchapk` Limitations**: `objection patchapk` relies on `apktool` + signing tools and can fail on Split APKs (`.apks`) or apps with strict APK signature/integrity checks; decode and merge/patch manually via `apktool` when needed.
- **Custom SSL Pinning**: `android sslpinning disable` covers standard `TrustManager`, OkHttp, and WebView hooks, not custom native BoringSSL/Cronet pins—write a targeted native hook in `frida` for custom `.so` pinning.
- **Skill Handoff**: Hand off custom Java/native JS hooks to `frida`, static class/method discovery to `jadx`, and manual Smali/Split-APK repacking to `apktool`.
