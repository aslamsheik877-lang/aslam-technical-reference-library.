# Aslam Technical Reference Library

A practical, continuously maintained reference library for software development, AI tools, APIs, app architecture, automation, and reusable engineering patterns.

## Purpose

This repository collects curated notes, links, implementation guidance, and original reusable examples from trusted open-source projects. It is designed to help identify the right tool quickly and apply it safely in real projects.

## Repository map

- `repositories/` — reviewed open-source projects, use cases, caveats, and official links.
- `guides/` — setup, implementation, troubleshooting, and reusable professional delivery prompts.
- `snippets/` — original reusable code examples with usage notes.
- `project-mappings/` — references relevant to active projects.
- `reverse-engineering/` — permission-first toolkit and workflows for Android, websites, Windows desktop software, and authorized API analysis.

## Reusable software delivery standard

- [Professional Software Delivery & Handover Master Prompt](guides/professional-software-delivery-handover-master-prompt.txt) — reusable instructions and checklist for production builds, source-code handover, Excel/data automation, security, testing, documentation, deployment, support, ownership, and commercial handover.

## Reverse engineering toolkit

- [Reverse Engineering Toolkit](reverse-engineering/README.md) — curated tools, safe workflows, and platform-specific guides. Windows analysis notes are ready for the laptop lab planned for next month.

## First review set

See [repositories/README.md](repositories/README.md) for the six starting projects:
1. developer-roadmap
2. system-design-primer
3. public-apis
4. NativeBase
5. Chatwoot
6. awesome

## Working rules

- Prefer official documentation and source code; record when a detail was checked.
- Do not copy entire third-party repositories. Keep concise summaries, links, and original examples.
- Check licenses before reusing code.
- Never assume a public API is free or keyless; record authentication, rate limits, and pricing caveats.
- Clearly flag deprecated, archived, or maintenance-mode projects.
- Keep secrets, credentials, private data, and customer information out of this public repository.
- Validate code examples before marking them tested.

## Status

Three structured first-pass reviews are complete:
- [Developer Roadmap](repositories/developer-roadmap.md)
- [System Design Primer](repositories/system-design-primer.md)
- [Public APIs](repositories/public-apis.md)

Three source repositories remain queued for review. These are practical reference notes, not claims that all upstream code or every linked resource has been fully audited.
