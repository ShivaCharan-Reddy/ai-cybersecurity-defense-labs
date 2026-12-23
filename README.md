# AI Cybersecurity Defense Labs

Defensive research and local educational tools developed alongside Kelinix. Claude assisted with the backup planner; the tools do not run AI or modify systems. They are not integrated with the Kelinix PoC.

## Projects

[Incident research](incident-research.md) covers two public incidents, defensive lessons and proposed optimization measures.

[Dependency triage exercise](dependency-triage-exercise.md) is a fictional manual tabletop, not a scanner or SBOM.

[Backup recovery rehearsal planner](backup-recovery-rehearsal-planner.html) is a Claude-assisted discussion aid based on self-reported answers. It does not verify backups or test restores.

`mfa-planner.html` asks about account priority, current MFA and the strongest available method. It offers a rule-based planning prompt and warns about inconsistent choices. It does not inspect settings or enable MFA.

`incident-tabletop.html` presents a fictional alert and discussion prompts for preparation, response, recovery and lessons learned. Checkboxes are temporary markers, not evidence of completion.

`sha256-checker.html` computes a selected file's SHA-256 digest locally and optionally compares it with a supplied value. The file is read into memory, with a 64 MiB limit. A match only compares bytes to the supplied digest. It does not establish authenticity or safety, scan for malware or verify a signature. Obtain the expected digest through a trusted independent channel.

## Use and limitations

Open an HTML file locally in a modern browser. No installation or server is needed. Do not enter names, passwords, secrets or real incident details into the discussion aids. Store actual notes separately in an approved location. Only select files you are authorized to access. Following a reference link opens an external site.

These prototypes are educational aids, not an audit, certification, incident response plan or guarantee of protection. Confirm account settings, recovery procedures, authority and obligations with the responsible people before acting.

## Evidence and testing

The MFA guidance is informed by CISA Cross-Sector Cybersecurity Performance Goals 2.0, section 3.F: https://www.cisa.gov/sites/default/files/2025-12/CPG_Report_2.0_508c.pdf
The tabletop is informed by NIST SP 800-61 Revision 3: https://doi.org/10.6028/NIST.SP.800-61r3

Manual Chrome smoke checks on this Mac: the planner showed a blank-field prompt, a high-risk/no-MFA recommendation when phishing-resistant MFA was available, and a conflict warning for current app-based MFA with SMS-only availability. Reload cleared choices in that test. The tabletop rendered and a checkbox toggled through its label.

The hash checker rejected a missing file and an invalid expected value. A three-byte file containing `abc` produced the known SHA-256 value `ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad`; matching and changed expected values produced match and mismatch messages. `test-abc.txt` is the fixture.

These are limited smoke tests, not comprehensive branch, large-file, accessibility, security or cross-browser tests.
