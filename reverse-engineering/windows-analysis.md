# Windows Desktop Software Analysis

## Recommended starting tools
- Ghidra: https://github.com/NationalSecurityAgency/ghidra — static analysis and decompilation of supported compiled binaries.
- FLARE-VM: https://github.com/mandiant/flare-vm — curated Windows reverse-engineering environment. Review installation and security guidance before use.
- x64dbg: https://github.com/x64dbg/x64dbg — debugger for authorized Windows executable analysis.
- Dependencies: https://github.com/lucasg/Dependencies — inspect PE imports and DLL dependencies.
- PE-bear: https://github.com/hasherezade/pe-bear — inspect Portable Executable metadata.

## Suggested laptop lab
- A supported Windows 10/11 computer with adequate RAM and free disk space.
- A separate Windows virtual machine is preferable for unknown or legacy software.
- Take a VM snapshot before installing the target.
- Keep the lab isolated from company production networks and real customer data.
- Install tools only from official project releases and verify publisher/checksums where provided.

## Safe analysis sequence
1. Confirm written authorization and exact software version.
2. Record file names, versions, digital signatures, hashes, and installation paths.
3. Inspect executable metadata and imported DLL names.
4. Review available logs, configuration formats, and documented export files.
5. Observe normal workflows using a test environment and synthetic data.
6. Use Ghidra for static analysis of authorized binaries; use a debugger only when needed and permitted.
7. Document findings as behaviour and requirements, not as copied proprietary implementation.

## Legacy software notes
Older applications may depend on outdated Windows components, 32-bit runtimes, database drivers, or network protocols. Do not change the live company computer to make an analysis tool work. Use an isolated VM or a vendor-approved test machine.

## ProMax investigation checklist
For a company-authorized ProMax review, first document:
- Version/build and supported Windows version.
- Visible modules and user roles.
- Daily report sections and export formats.
- Inputs, outputs, totals, rounding, and report date behaviour.
- Whether documented CSV/Excel/PDF exports exist.
- Approved integration methods and vendor/IT contact.

Do not inspect or extract company credentials, customer/payment data, protected databases, or production network traffic without explicit written authorization. Do not modify or patch the live ProMax installation.
