# GRC Compliance Lab — NIST 800-53 RMF Assessment

**Simulated RMF assessment cycle: System Security Plan (SSP), Security Assessment Report (SAR), POA&M tracking, and Authorization to Operate (ATO) evidence package aligned with NIST SP 800-53 Rev. 5 and FedRAMP.**

![NIST 800-53](https://img.shields.io/badge/NIST_SP_800--53_Rev.5-1565C0?style=flat)
![FedRAMP](https://img.shields.io/badge/FedRAMP-Aligned-003087?style=flat)
![RMF](https://img.shields.io/badge/RMF-6_Steps-0D47A1?style=flat)

## RMF Workflow Simulated

```
Step 1: CATEGORIZE    →  System categorized as MODERATE impact
Step 2: SELECT        →  Controls selected from NIST 800-53 baselines
Step 3: IMPLEMENT     →  Implementation status documented in SSP
Step 4: ASSESS        →  Control testing + evidence collection → SAR
Step 5: AUTHORIZE     →  POA&M + risk acceptance → ATO package
Step 6: MONITOR       →  ConMon plan + continuous monitoring procedures
```

## Repo Structure

```
grc-compliance-lab-nist-rmf/
├── templates/
│   ├── SSP-template.xlsx          # System Security Plan (50+ controls)
│   ├── SAR-template.xlsx          # Security Assessment Report
│   ├── POA&M-tracker.xlsx         # Plan of Action & Milestones
│   └── ConMon-plan.xlsx           # Continuous Monitoring Plan
├── control-gap-analysis/
│   ├── nist-800-53-mapping.md     # Control family coverage
│   └── gap-findings-sample.xlsx   # Sample control deficiencies
├── sample-ato-package/
│   ├── ATO-letter-template.docx
│   └── risk-acceptance-memo.docx
└── README.md
```

## Controls Assessed (Sample — AC Family)

| Control | Name | Status | Finding | Risk |
|---------|------|--------|---------|------|
| AC-1 | Access Control Policy | Implemented | None | — |
| AC-2 | Account Management | Partially Implemented | No automated review cycle | Medium |
| AC-3 | Access Enforcement | Implemented | None | — |
| AC-6 | Least Privilege | Partially Implemented | Admin accounts overprovisioned | High |
| AC-11 | Session Lock | Not Implemented | No screen lock policy enforced | High |
| AC-17 | Remote Access | Implemented | None | — |

*Full assessment covers 50+ controls across AC, AU, CA, IA, IR, SC, SI control families.*

## POA&M Sample Entry

| ID | Control | Finding | Severity | Responsible | Due Date | Status |
|----|---------|---------|----------|-------------|----------|--------|
| POA-001 | AC-6 | Admin accounts have excessive privileges across 12 systems | High | IT Security Team | 2025-03-31 | In Progress |
| POA-002 | AC-11 | Session lock not enforced on 8 workstations | High | Desktop Engineering | 2025-02-28 | Open |
| POA-003 | AC-2 | No quarterly account review process | Medium | IAM Team | 2025-04-30 | Open |

## How to Use the Templates

1. **SSP Template** — Fill in system name, boundary, data types, and implementation status for each control
2. **SAR Template** — Document test methods, evidence collected, and findings for each assessed control
3. **POA&M Tracker** — Log each finding with severity, responsible party, and milestone dates
4. **ConMon Plan** — Define monitoring frequencies and tools for each control family

## Key References

- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final)
- [NIST SP 800-37 Rev. 2 (RMF)](https://csrc.nist.gov/publications/detail/sp/800-37/rev-2/final)
- [FedRAMP SSP Template](https://www.fedramp.gov/documents-templates/)
- [CISA SCuBA Secure Configuration Baselines](https://www.cisa.gov/scuba)
