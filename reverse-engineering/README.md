# Reverse Engineering Toolkit

A curated, permission-first toolkit for understanding software behaviour and building independent alternatives with comparable functionality.

## Scope
- Android applications: APK structure, resources, manifests, decompiled code, static analysis.
- Websites and web applications: browser-visible UI, frontend assets, workflows, and authorized network/API behaviour.
- Windows desktop software: executable metadata, DLL dependencies, static analysis, and debugging in an isolated lab.
- Cross-platform workflow: requirements mapping, data-flow diagrams, test cases, and independent implementation.

## Start here
1. [Universal workflow](workflow.md)
2. [Windows desktop analysis](windows-analysis.md)
3. [Android analysis](android-analysis.md)
4. [Website analysis](website-analysis.md)
5. [Network and API inspection](network-api-analysis.md)

## Core upstream projects
| Tool | Main use | Official repository |
|---|---|---|
| Awesome Reverse Engineering | Discover tools and learning resources | https://github.com/alphaSeclab/awesome-reverse-engineering |
| Ghidra | Static analysis and decompilation of compiled binaries | https://github.com/NationalSecurityAgency/ghidra |
| JADX | Decompile Android DEX/APK code for inspection | https://github.com/skylot/jadx |
| Apktool | Decode/rebuild Android resources and Smali | https://github.com/iBotPeaches/Apktool |
| MobSF | Automated mobile application security analysis | https://github.com/MobSF/Mobile-Security-Framework-MobSF |
| Playwright | Browser automation and repeatable web workflow tests | https://github.com/microsoft/playwright |
| mitmproxy | Inspect and debug traffic in authorized test environments | https://github.com/mitmproxy/mitmproxy |
| FLARE-VM | Windows-based reverse-engineering tool environment | https://github.com/mandiant/flare-vm |
| OWASP MASTG | Mobile application security testing guide | https://github.com/OWASP/MASTG |

## Important limitations
- Decompiled output is not the original source project and may be incomplete or obfuscated.
- Client-side inspection cannot reveal server-side source code or private database internals.
- A tool being open source does not mean every target application or dataset is open for analysis.
- Check each upstream project's current license, release activity, installation requirements, and platform compatibility before use.
- Do not upload proprietary binaries, company reports, customer records, credentials, signing keys, or confidential material to public repositories or third-party analysis services.

## Lab target
Use only software you own, have permission to assess, or intentionally vulnerable training applications. For company software, obtain written authorization and use a non-production copy where possible.
