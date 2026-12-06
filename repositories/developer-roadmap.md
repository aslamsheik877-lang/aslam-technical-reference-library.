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
