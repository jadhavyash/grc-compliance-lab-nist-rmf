# NIST SP 800-53 Rev. 5 — Control Gap Analysis

## Assessment Scope

System: Sample Information System | Impact Level: MODERATE | Date: 2025

## Control Family Coverage

| Family | Controls Assessed | Implemented | Partial | Not Implemented |
|--------|------------------|-------------|---------|-----------------|
| AC — Access Control | 10 | 6 | 3 | 1 |
| AU — Audit & Accountability | 8 | 5 | 2 | 1 |
| CA — Assessment & Authorization | 6 | 3 | 2 | 1 |
| IA — Identification & Auth | 7 | 5 | 1 | 1 |
| IR — Incident Response | 6 | 4 | 1 | 1 |
| SC — System & Comms Protection | 8 | 5 | 2 | 1 |
| SI — System & Info Integrity | 7 | 4 | 2 | 1 |
| **Total** | **52** | **32 (62%)** | **13 (25%)** | **7 (13%)** |

## High-Risk Findings (POA&M Candidates)

| ID | Control | Finding | CVSS-like Score | Recommendation |
|----|---------|---------|-----------------|----------------|
| GAP-001 | AC-6 | Privileged accounts overprovisioned | High | Implement least-privilege review quarterly |
| GAP-002 | AC-11 | No session lock policy enforced | High | Deploy GPO for 15-min screen lock |
| GAP-003 | AU-6 | Logs not reviewed on defined schedule | Medium | Automate log review via SIEM alerting |
| GAP-004 | IR-4 | Incident response plan not tested | Medium | Conduct tabletop exercise |
| GAP-005 | SI-2 | Patch cycle exceeds 30 days | High | Implement automated patching (WSUS/SCCM) |

## References
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final)
- [NIST SP 800-53A Rev. 5 (Assessment Procedures)](https://csrc.nist.gov/publications/detail/sp/800-53a/rev-5/final)
