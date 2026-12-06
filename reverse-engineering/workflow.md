# Universal Reverse Engineering Workflow

## Objective
Understand externally observable features and technical behaviour well enough to design and implement an independent, compatible solution. Do not assume that reverse engineering will recover original source code.

## Phase 1 — Authorization and scope
- Identify the owner and obtain permission for the exact application, version, environment, and activities.
- Define what is in scope: UI, workflows, file formats, APIs, local storage, integrations, or performance.
- Exclude production data, customer information, credentials, payment details, and protected company systems unless explicitly authorized.
- Prefer a test account, test data, and an isolated copy.

## Phase 2 — Observe before inspecting internals
- Capture screens and navigation paths using approved test data.
- Record user roles, inputs, outputs, validation messages, calculations, and report formats.
- Create a feature inventory and step-by-step workflow diagrams.
- Record app version, OS version, dependencies, and reproducible conditions.

## Phase 3 — Inspect the relevant layer
- Android: manifest, resources, DEX/decompiled code, local storage, permissions.
- Website: DOM, CSS, loaded scripts, browser storage, and visible network requests.
- Windows: PE metadata, imported DLLs, file dependencies, logs, and controlled runtime behaviour.
- APIs: request/response schemas and error behaviour only where authorized.

## Phase 4 — Model the system
Create:
- Screen and feature map.
- User-role and permission matrix.
- Data dictionary and entity relationship diagram.
- Input/output and validation rules.
- Calculation rules with examples.
- Integration and data-flow diagram.
- Report/export format specification.

## Phase 5 — Build independently
- Implement from the observed requirements, not copied proprietary source code.
- Use original code and properly licensed dependencies.
- Keep secrets on a secure backend, never in a public repository or mobile/web bundle.
- Document compatibility assumptions and unsupported behaviours.

## Phase 6 — Verify
- Create repeatable test cases from observed workflows.
- Compare outputs using synthetic or authorized test data.
- Test invalid inputs, rounding, date boundaries, permissions, offline behaviour, and export/import.
- Record known gaps and evidence for each passed test.

## Deliverables
1. Scope and authorization record.
2. Feature inventory and workflow diagrams.
3. Data dictionary and interface specifications.
4. Independent implementation.
5. Test plan and results.
6. Dependency/license inventory.
7. Deployment, user, and maintenance documentation.

## Stop conditions
Stop if the work requires bypassing access controls, extracting credentials, accessing another party's data without permission, disabling security controls, or interfering with a production service.
