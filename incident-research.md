# Major cyber incidents: defensive lessons

Research alongside Kelinix. This is a defensive planning aid, not an incident investigation, security audit, or guarantee of protection. The examples are historical; the proposed controls are general and are not proof that a particular control would have prevented either incident.

## 1. Colonial Pipeline: ransomware and operational disruption

The U.S. Department of Justice reported that on or about May 7, 2021, a ransomware attack led Colonial Pipeline to take portions of its infrastructure out of operation. Colonial reported access by DarkSide to the FBI. Source: DOJ, June 7, 2021: https://www.justice.gov/archives/opa/pr/department-justice-seizes-23-million-cryptocurrency-paid-ransomware-extortionists-darkside

Defensive response: plan for loss of critical services. CISA recommends offline, encrypted backups of critical data and regular disaster-recovery testing of availability and integrity. Scope the rehearsal with responsible owners, validate restored data, and record results in an approved location. Backups do not undo data theft or replace containment, communications, or an incident response plan. Source: https://www.cisa.gov/stopransomware/ransomware-guide

Optimization proposal: prioritize critical data and services first; rehearse a bounded restore before expanding. Measure elapsed recovery time against an organization-selected target, the scope tested, integrity checks passed, and unresolved dependencies. Compare only comparable observed tests; no savings or performance improvement has been measured here.

## 2. SolarWinds Orion: software supply-chain compromise

CISA reported that an advanced persistent threat compromised the SolarWinds Orion software supply chain and that the incident affected enterprise networks across government, critical infrastructure, and private organizations. Source: CISA, January 7, 2021 (archived): https://www.cisa.gov/news-events/alerts/2021/01/07/supply-chain-compromise

Defensive response: maintain an approved, current inventory of products, components, versions, owners, and critical service dependencies; verify advisories and coordinate response with the responsible teams. A software bill of materials is a nested inventory of software components, while VEX can express whether a product is affected by a known vulnerability. Neither is proof that software is safe or that an inventory is complete. Source: https://www.cisa.gov/topics/information-communications-technology-supply-chain-security/sbom

Optimization proposal: focus first on high-impact services and maintain verified ownership and version information before an incident. Measure time from a verified advisory to identification of known consumers, coverage of owner and version fields, and unresolved dependencies. Treat gaps as unknown, not unaffected. Review inventory freshness and scope when comparing results.

## Project direction and limits

A backup-recovery rehearsal aid and a fictional dependency-triage exercise could make these lessons practical. They would be local educational prototypes, not live monitoring, backup verification, a real SBOM parser, vulnerability detection, or automatic remediation. Use fictional data in exercises; keep real operational details in approved systems. Confirm priorities, recovery procedures and actions with responsible owners.

Companion: dependency-triage-exercise.md is a fictional manual tabletop with an answer key and proposed drill measures. It is not an automated tool or production inventory. No results have been measured.

Companion: backup-recovery-rehearsal-planner.html is a local, categorical discussion aid created with Claude. It repeats self-reported answers and suggests next topics; it does not inspect backups, test restores, prevent incidents or replace a response plan. Backups do not undo data theft.

Local Chrome smoke tests with fictional answers covered blank validation, all unknown, a failed restore, reported yes/passed, stale-result clearing and reset. Further accessibility, browser and branch testing remain. No production outcome or optimization gain has been measured.