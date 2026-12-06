# Android Application Analysis

## Tools
- JADX: https://github.com/skylot/jadx — inspect decompiled Java/Kotlin-like output from DEX/APK files.
- Apktool: https://github.com/iBotPeaches/Apktool — decode resources and Smali; rebuild capability is not permission to modify third-party apps.
- MobSF: https://github.com/MobSF/Mobile-Security-Framework-MobSF — automated static/dynamic mobile app analysis.
- OWASP MASTG: https://github.com/OWASP/MASTG — structured mobile security testing guide.

## Workflow
1. Obtain the APK from an authorized source and confirm permission to analyze it.
2. Record package name, version, signing certificate information, and hash.
3. Inspect the manifest, permissions, exported components, resources, and app configuration.
4. Use JADX to understand readable code paths; remember obfuscation and compiler transformations can make output incomplete.
5. Use Apktool for resource and Smali inspection where relevant.
6. Use MobSF only with approved test builds and non-sensitive data.
7. Document screens, features, data formats, and expected behaviour.
8. Build a separate implementation using original code and licensed components.

Never publish proprietary APKs, signing keys, tokens, personal data, or extracted secrets.
