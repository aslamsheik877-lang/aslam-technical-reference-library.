# System Design Primer — Research Notes

- Upstream: https://github.com/donnemartin/system-design-primer
- Default branch checked: `master`
- Review date: 2026-12-06
- Source material inspected: English README, LICENSE.txt, CONTRIBUTING.md, and the Pastebin, Twitter timeline/search, and AWS scaling solution guides.
- Review level: structured first-pass review of the guide and selected examples; not a line-by-line audit of every topic or solution.

## What this project is

An educational, community-maintained collection for learning large-scale system design and preparing for system-design interviews. It is primarily a learning/reference resource, not a software framework, deployable backend, or ready-made architecture.

Useful upstream entry points:
- Main guide and topic index: https://github.com/donnemartin/system-design-primer
- Contribution guidance: https://github.com/donnemartin/system-design-primer/blob/master/CONTRIBUTING.md
- Pastebin design exercise: https://github.com/donnemartin/system-design-primer/blob/master/solutions/system_design/pastebin/README.md
- Twitter timeline/search exercise: https://github.com/donnemartin/system-design-primer/blob/master/solutions/system_design/twitter/README.md
- AWS scaling exercise: https://github.com/donnemartin/system-design-primer/blob/master/solutions/system_design/scaling_aws/README.md

## Main topics covered

The README's topic index includes:
- Performance vs scalability; latency vs throughput.
- Availability, consistency, CAP theorem, and consistency models.
- Failover and replication.
- DNS, CDNs, load balancers, reverse proxies, application layers, microservices, and service discovery.
- Relational databases and NoSQL models; replication, federation, sharding, denormalization, SQL tuning.
- Caching at client, CDN, web, database, and application layers; cache-aside, write-through, write-behind, refresh-ahead.
- Asynchronous processing, message/task queues, and back pressure.
- TCP, UDP, RPC, REST, and a security section.
- Capacity estimation, real-world architecture references, and interview exercises.

The guide repeatedly emphasizes trade-offs: there is rarely one universally best design.

## Reusable design method

The interview approach in the README can also be used for real project planning:
1. Define user journeys, functional requirements, constraints, assumptions, and out-of-scope items.
2. Estimate workload: users, reads/writes, data size, read/write ratio, request rate, and growth.
3. Draw the high-level components and their connections.
4. Design the core data model, APIs, and processing paths.
5. Identify bottlenecks with evidence; scale only where needed.
6. Compare alternatives and explain the operational, cost, reliability, and complexity trade-offs.

For production work, add explicit threat modelling, privacy/data-retention requirements, observability, backup/restore, migrations, and recovery objectives where the project needs them.

## Practical patterns from selected solutions

### Pastebin example
The exercise decomposes create/read flows into client, web/reverse-proxy, write/read APIs, metadata database, and object storage. It illustrates unique identifiers, database indexes, REST endpoints, expiration handling, and asynchronous log aggregation for analytics.

Reusable lesson: separate metadata lookup from large file/blob storage when the workload justifies it; define read and write paths separately; estimate storage and request volume before choosing infrastructure.

Caution: its sample hash/short-link strategy is an educational sketch, not production-ready identifier generation. A real service needs collision-safe allocation, abuse controls, authorization/privacy decisions, validation, rate limits, and secure expiration/deletion semantics.

### Twitter timeline/search example
The exercise separates tweet writes, user graph lookup, fan-out, timeline reads, search indexing, media storage, and notifications. It uses a queue for asynchronous notification delivery and discusses memory-cache-backed timelines.

Reusable lesson: asynchronous jobs and precomputed read models can improve read latency, but introduce delivery guarantees, retries, duplicate handling, ordering, cache invalidation, and eventual-consistency decisions.

Caution: celebrity/high-follower accounts and uneven traffic make naive fan-out expensive. The example's scale assumptions are illustrative, not current platform measurements.

### AWS scaling example
The exercise starts with a simple single-box setup, then evolves it based on load testing and profiling: separate object storage and database, add horizontal application capacity and load balancing, and improve availability/security as needs grow.

Reusable lesson: benchmark and profile first; scale vertically or horizontally based on measured bottlenecks; isolate components only when the benefit justifies operational complexity and cost.

Caution: AWS service names, configurations, prices, and product capabilities can change. Check current AWS documentation before implementation. The guide itself notes that the general scaling principles apply beyond AWS.

## How this can help our projects

### Car Run Management
- Start by documenting the real workflows: add case, record shortage/payment, calculate remaining amount/status, search/edit cases, and export the company workbook.
- Treat the company Excel layout and its required fields as explicit integration constraints.
- Keep calculations and validation in one reliable business-logic layer so dashboard, case list, and exported workbook agree.
- Separate local data persistence, import parsing, and export generation. Test imports/exports with copies of the actual workbook and edge cases.
- Do not introduce microservices, queues, cloud databases, or load balancers without a demonstrated need. A simple mobile app with reliable local persistence and verified export may be the correct architecture for the current scope.
- Define backup/recovery and conflict behaviour before adding multi-device sync; a file saved on one phone is not automatically a safe backup.

### AI agent / web application projects
- Separate the user interface, API boundary, model/provider adapter, business logic, and persistence.
- Keep API keys server-side; never embed provider secrets in a mobile/web client or public repository.
- Add timeouts, bounded retries, rate limits, input validation, and usage/cost monitoring around external model/API calls.
- Use background jobs only for genuinely long-running tasks; make retries idempotent and expose job status.
- Choose SQL/NoSQL and caching based on data shape and measured access patterns, not popularity.

These are application recommendations derived from the general principles; they are not claims that the upstream project specifically implements these products.

## Dependencies and implementation status

- This is primarily a Markdown learning resource with linked diagrams, exercises, and downloadable Anki decks.
- No application runtime dependency or package-install step is required to use the core guide.
- The repository includes EPUB-generation material and interview solution assets, but those are optional learning/distribution resources rather than dependencies for applying the concepts.
- The selected design exercises are worked examples and discussion prompts, not tested, production-ready templates.

## License and reuse rules

The upstream `LICENSE.txt` states **Creative Commons Attribution 4.0 International (CC BY 4.0)** and identifies copyright 2017 Donne Martin for the repository's code and resources.
- Attribution is required when reusing licensed material.
- Indicate if changes were made when adapting material.
- Do not imply the original author endorses our use.
- Keep our notes primarily as original summaries, practical analysis, and links; do not mirror the upstream guide or copy large sections/diagrams.
- Verify the license and attribution requirements for any separately linked third-party material before reusing it; the upstream repository also links external resources.

License source: https://github.com/donnemartin/system-design-primer/blob/master/LICENSE.txt

## Limitations and freshness warnings

- The project is an educational primer, not a substitute for current vendor documentation or architecture review.
- Some examples contain old assumptions, legacy API shapes, historical traffic estimates, and provider-specific service references. Revalidate all figures, service names, pricing, security guidance, and code before production use.
- CAP and consistency explanations are simplified teaching models; use the actual guarantees of the chosen database, network, and application workflow when making decisions.
- The selected solution files were inspected as examples; this review does not certify every linked resource, diagram, exercise, or code fragment.
- No dependencies or code from this repository were installed or executed during this review.

## Review checklist for future adoption

- [ ] Confirm current upstream revision and license.
- [ ] Translate requirements into concrete workload and reliability targets.
- [ ] Compare at least two viable designs and document trade-offs.
- [ ] Check current official vendor docs, costs, quotas, and security defaults.
- [ ] Load-test/prototype critical paths and measure bottlenecks.
- [ ] Validate failure handling, backups, migrations, and observability.
