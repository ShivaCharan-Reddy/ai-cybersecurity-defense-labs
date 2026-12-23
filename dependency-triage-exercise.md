# Fictional dependency-triage exercise

A manual tabletop inspired by the SolarWinds supply-chain incident. All names, versions and the advisory below are fictional. This is not an SBOM, VEX, vulnerability scanner, incident investigation or proof of safety. Do not enter real inventory or sensitive details here.

## Scenario
A fictional advisory says only component CedarKit 2.1 is affected. The exercise inventory states:
- Dispatch: critical service; CedarKit 2.1; owner Team A.
- Portal: standard service; CedarKit 2.1; owner Team B.
- Reports: critical service; CedarKit version unknown; owner unknown.
- Archive: standard service; CedarKit 3.0; owner Team C.

## Exercise
1. Identify known matches and unknowns. Do not treat missing version or ownership as unaffected.
2. In this fictional scenario, route the critical known match first, then the standard known match. Assign someone to resolve the critical unknown in parallel. Discuss whether real priorities would change with exposure, dependencies and business impact.
3. Verify the advisory and inventory in approved systems with responsible owners before any real action. Coordinate response and validate changes; no action is performed by this exercise.

## Answer key
Dispatch and Portal match the fictional advisory. Reports is unknown, not a confirmed match or clear. Archive is not a match to this fictional version rule, but that does not prove it is safe. Team A and Team B are the listed contacts; Reports needs an owner and version confirmed. A match is a triage lead, not evidence of compromise.

## Optimization experiment
On repeated, comparable fictional drills, record time from advisory to identification of known consumers, number of seeded matches found, false matches, and unresolved owner/version gaps. Compare a baseline with a current inventory and clear ownership. Review freshness and scope before interpreting results. These are proposed measures, not measured savings or production efficacy.

## Context and limits
CISA describes an SBOM as a nested inventory of software components and VEX as a statement about whether a product is affected by a known vulnerability: https://www.cisa.gov/topics/information-communications-technology-supply-chain-security/sbom
A real inventory can be incomplete or stale; transitive dependencies, deployments, version ranges and applicability need expert review. This toy exercise does not parse an SBOM, establish applicability or remediate anything.