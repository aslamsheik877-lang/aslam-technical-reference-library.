# Developer Roadmap — Research Notes

**Upstream:** https://github.com/nilbuild/developer-roadmap  
**Website:** https://roadmap.sh/  
**Checked:** 2026-12-06  
**Source reviewed:** `master:readme.md`  
**Review level:** First-pass source review of README; not a full code audit.

## What it is
The repository contains the content behind roadmap.sh: community-driven, interactive roadmaps, articles, best practices, and knowledge-check questions for developers. Roadmap topic files are connected to website nodes using identifiers in their filenames.

## Useful resources for our projects
- React Native: https://roadmap.sh/react-native
- JavaScript: https://roadmap.sh/javascript
- TypeScript: https://roadmap.sh/typescript
- React: https://roadmap.sh/react
- Next.js: https://roadmap.sh/nextjs
- API Design: https://roadmap.sh/api-design
- AI Engineer: https://roadmap.sh/ai-engineer
- AI Agents: https://roadmap.sh/ai-agents
- SQL: https://roadmap.sh/sql
- PostgreSQL: https://roadmap.sh/postgresql-dba
- Best practices: https://roadmap.sh/best-practices (backend/frontend performance, code review, API security, AWS)
- Knowledge checks: https://roadmap.sh/questions (JavaScript, Node.js, React, backend, frontend)

## Verified repository facts
- The repository is the content source behind roadmap.sh.
- Content files follow `roadmaps/<roadmap-slug>/content/<topic-slug>@<node-id>.md`.
- The node ID connects the topic file to its roadmap node; filenames must be preserved.
- Merged content changes are synced to the website.
- The README points to `scripts/readme.md` for sync tooling and `contributing.md` for contribution guidance.
- The README's current clone URL is `nilbuild/developer-roadmap`; the earlier `kamranahmedse/developer-roadmap` reference now resolves to the maintained nilbuild repository.

## Practical use
1. Treat roadmap.sh as a learning/checklist resource, not a runtime dependency.
2. For Car Run Management, consult React Native, JavaScript/TypeScript, API design, data modelling, and frontend performance/security material where relevant to the app's actual stack.
3. For the AI-agent project, consult AI Engineer, AI Agents, API Design, TypeScript, and Next.js material.
4. Select only topics that match real requirements; a roadmap is not a mandate to implement every technology.

## Limitations / not yet verified
- Exact current dependency versions and compatibility.
- Whether every individual roadmap topic is current.
- Full internal architecture, tests, deployment setup, or security posture.
- License terms for downstream redistribution; inspect the upstream license before copying any content or code.

## Source links
- Repository: https://github.com/nilbuild/developer-roadmap
- README: https://github.com/nilbuild/developer-roadmap/blob/master/readme.md
- Roadmaps: https://roadmap.sh/roadmaps
- Best practices: https://roadmap.sh/best-practices
- Contribution guide: https://github.com/nilbuild/developer-roadmap/blob/master/contributing.md
- License: https://github.com/nilbuild/developer-roadmap/blob/master/license

## Deeper source inspection (2026-12-06)

### Contribution and content rules
- New roadmaps can be proposed through an issue using a textual roadmap or an interactive roadmap editor link.
- For existing roadmaps, typo fixes are made in roadmap Markdown and submitted as a pull request; suggestions to add/remove nodes or change node titles should be opened as issues.
- Topic copy is intentionally concise (roughly one paragraph), English-only, and limited to eight links per topic.
- Resource links use typed prefixes such as `@official@`, `@opensource@`, `@article@`, `@course@`, `@podcast@`, `@video@`, and `@book@`.
- Maintainers ask contributors to evaluate resources personally, avoid self-promotion, and prioritize relevant skills rather than adding every available technology.

### Build / runtime implications
- The contribution guide explicitly says this repository holds roadmap content only; there is no application to run for ordinary content contributions.
- The package manifest is named `roadmap.sh`, marked `private: true`, uses ES modules, and declares TypeScript/tsx/Prettier development tooling.
- The listed scripts format files and synchronize content between the repository and the roadmap database; sync commands require a GitHub sync secret. These are maintainer operations, not features to embed in our apps.
- Sync scripts are orchestrated by GitHub Actions. The repo-to-database script processes Markdown files under a roadmap `content/` directory and maps typed resource prefixes.

### Critical licensing restriction
The upstream `license` file states that project text, images, and files are protected by copyright; personal use is allowed, but republication or reuse outside the repository is restricted without prior consent. Therefore this library stores summaries, factual notes, and links only. Do **not** copy roadmap topic text, images, or project files into our own apps, documentation, or public library.

### Implementation decision
Use roadmap.sh as a linked learning index and checklist only. Do not install it as an app dependency, run its database-sync scripts, or reproduce its roadmap content. For any implementation, write original code and consult separately licensed official documentation.

### Additional source links
- Package manifest: https://github.com/nilbuild/developer-roadmap/blob/master/package.json
- Contribution guide: https://github.com/nilbuild/developer-roadmap/blob/master/contributing.md
- Sync scripts guide: https://github.com/nilbuild/developer-roadmap/blob/master/scripts/readme.md
- Upstream license: https://github.com/nilbuild/developer-roadmap/blob/master/license
