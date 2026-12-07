---
name: apktool
description: >-
  Android APK decoding, Smali disassembly, resource/manifest editing, and APK
  rebuilding/signing using apktool, zipalign, and apksigner. Activate when
  unpacking resources, modifying AndroidManifest.xml/Smali, or repacking APKs.
---

# Apktool — APK Resource Decoding, Smali & Repacking

Standardized workflow for decoding Android APKs into resources + Smali bytecode, applying authorized modifications (e.g., `networkSecurityConfig`, Frida Gadget injection, Smali patches), rebuilding, aligning, and signing APKs on Windows.

## Scope & Authorization Gate

- Decode, modify, or repack only authorized APKs, owned builds, bug-bounty scoped targets, or CTF challenges.
- Never deploy tampered APKs to unauthorized devices or store channels.
- Always work on a copy of the original `.apk` (`.\app_copy.apk`) and sign lab builds strictly with a disposable debug/lab keystore.

## Environment & Detection (Windows)

Check `apktool`, Android SDK Build-Tools (`zipalign`, `apksigner`), and `keytool` in PowerShell 5.1:

```powershell
Get-Command apktool, apktool.bat, zipalign, apksigner, keytool, adb -ErrorAction SilentlyContinue | Select-Object Name, Source
apktool --version
```

If missing:
- Install `apktool` via Scoop (`scoop install apktool`) or download `apktool.bat` + `apktool.jar` from `iBotPeaches/Apktool` (`apktool.org`).
- Install Android Build-Tools (`zipalign.exe`, `apksigner.bat`) via Android Studio SDK Manager or `sdkmanager "build-tools;34.0.0"` and add `<AndroidSdk>\build-tools\<version>` to `PATH`.

## Standard Workflow

1. **Decode APK (`apktool d`)**: Disassemble DEX to `smali*/` and decode binary XML/resources into readable `res/` and `AndroidManifest.xml`. (Use `-r` to skip resources or `-s` to skip DEX if you only need one side.)
2. **Inspect & Edit**: Read/patch `AndroidManifest.xml` (e.g., `android:networkSecurityConfig`), `res/xml/`, or `smali*/` files cleanly.
3. **Rebuild (`apktool b`)**: Compile modified Smali and resources back into an unsigned APK (`--use-aapt2` if modern resource compilation fails).
4. **Zipalign & Sign**: Run `zipalign -p -f -v 4` **before** `apksigner sign` (v2/v3 APK signature scheme requires alignment first!).
5. **Verify & Install**: Run `apksigner verify --verbose` and test in an authorized lab emulator/device (`adb install -r`).

## Essential Commands & Scripting Cheatsheet

End-to-end decode -> rebuild -> align -> sign -> verify pipeline in PowerShell 5.1:

```powershell
# 1. Decode APK cleanly into working folder
apktool d -f .\app_copy.apk -o .\apk_decoded

# 2. (Optional fast flags)
# apktool d -f -s .\app_copy.apk -o .\apk_res_only   # Keep classes.dex intact, decode resources only
# apktool d -f -r .\app_copy.apk -o .\apk_smali_only # Keep resources raw, decode Smali only

# 3. Rebuild unsigned APK
apktool b .\apk_decoded -o .\app_unsigned.apk
# If aapt1 resource errors occur on modern APKs, try:
# apktool b --use-aapt2 .\apk_decoded -o .\app_unsigned.apk

# 4. Align (MUST happen BEFORE apksigner for v2/v3 signing)
zipalign -p -f -v 4 .\app_unsigned.apk .\app_aligned.apk

# 5. Create disposable lab keystore (once) and sign
if (-not (Test-Path ".\lab_debug.keystore")) {
    keytool -genkey -v -keystore .\lab_debug.keystore -alias labkey `
      -keyalg RSA -keysize 2048 -validity 3650 `
      -storepass android -keypass android -dname "CN=Lab,O=Test,C=US"
}
apksigner sign --ks .\lab_debug.keystore --ks-key-alias labkey `
  --ks-pass pass:android --key-pass pass:android `
  --out .\app_signed.apk .\app_aligned.apk

# 6. Verify signature
apksigner verify --verbose .\app_signed.apk
```

## Verification Checklist

- Confirm `apktool d` and `apktool b` both exit with `$LASTEXITCODE -eq 0`.
- Confirm `zipalign -c -v 4 .\app_signed.apk` reports `Verification succesful` and `apksigner verify --verbose .\app_signed.apk` outputs `Verified using v1/v2/v3 scheme: true`.
- If Split APKs (`.apks` / `.xapk` / `base.apk` + `split_config.*.apk`) are involved, confirm all splits are signed with the same lab key before `adb install-multiple`.

## Pitfalls & Skill Handoff

- **Signing Order Bug**: Running `zipalign` **after** `apksigner` invalidates v2/v3 signatures—always run `zipalign` first, then `apksigner`.
- **Legacy `jarsigner` Trap**: Android 11+ (API 30+) rejects APKs signed only with v1 `jarsigner`; always use `apksigner` (supports v2/v3).
- **Resource Rebuild Failures**: Try `apktool empty-framework-dir --force` if stale framework resources conflict, or toggle `--use-aapt2`.
- **Skill Handoff**: Hand off readable Java source inspection to `jadx`, non-rooted automated Frida Gadget patching to `objection` (`objection patchapk`), and runtime hooking to `frida`.
