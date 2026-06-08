# Step 4: MedXPlus Health AI: Gap Analysis

## Prerequisites

This document builds on:
- `MedXPlusProfile_Projection.md` (company context)
- `MedXPlusHealthRisk_register.xlsx` (risks with scoring)
- `MedXPlusHealthFramework.md` (framework mapping)

## Executive Summary

MedXPlus has strong foundational certifications (HIPAA, ISO 27001, ISO 13485, SOC 2) but **zero AI-specific governance**.

| Gap Area | Severity | Current State | Required State |
|----------|----------|---------------|----------------|
| AI governance program |  Critical | None | NIST AI RMF implemented |
| AI compliance staffing |  Critical | 0 FTEs | 3 FTEs |
| Algorithmic audit |  Critical | No process | Completed before SA launch |
| Cross-border transfers |  Critical | No assessments | POPIA/NDPA TIAs |
| FDA SaMD |  Critical | No submission | 513(g) determination |
| Explainability (XAI) |  Critical | None | SHAP/LIME deployed |
| Nigeria legislation tracking |  High | None | Weekly bill tracker |
| Data localization contingency |  High | None | Kenya/EU fallback plan |

---

## Gap Analysis by Risk ID

### US-AI-001: FDA SaMD Classification Gap

| Field | Current | Required |
|-------|---------|----------|
| Status | No FDA submission | 513(g) submitted |
| Owner | Regulatory | Regulatory |
| Timeline | N/A | 45 days |
| Dependencies | Budget for 513(g) filing (~$10k) | |

**Gap:** MedX Diagnose and MedX Rx may be Class II medical devices. No determination made.

**Action:** File 513(g) request within 45 days.

---

### US-AI-002: International BAA Gap

| Field | Current | Required |
|-------|---------|----------|
| Status | BAAs for US partners only | BAAs with SA + Nigeria partners |
| Owner | Legal | Legal |
| Timeline | N/A | 30 days |
| Dependencies | Partner list from business development | |

**Gap:** Patient data flowing from SA/Nigeria to USA without HIPAA BAAs.

**Action:** Identify all SA/Nigeria partners; execute BAAs within 30 days.

---

### US-AI-003: State AI Law Non-Compliance

| Field | Current | Required |
|-------|---------|----------|
| Status | No tracking | Monthly state law review |
| Owner | GRC | GRC |
| Timeline | N/A | 60 days |
| Dependencies | Legal subscription (e.g., Bloomberg Law) | |

**Gap:** Colorado, Utah, and other states are passing AI laws. No monitoring.

**Action:** Establish state AI law monitoring cadence; assign owner.

---

### ZA-AI-001: POPIA Cross-Border Transfer Violation

| Field | Current | Required |
|-------|---------|----------|
| Status | No transfer assessment | TIA + SCCs completed |
| Owner | Legal + Privacy | Legal + Privacy |
| Timeline | N/A | 30 days |
| Dependencies | SA legal counsel | |

**Gap:** Data from SA to USA without POPIA Section 72 justification.

**Action:** Engage SA counsel; complete Transfer Impact Assessment; implement Standard Contractual Clauses.

---

### ZA-AI-002: No Algorithmic Audit Capability

| Field | Current | Required |
|-------|---------|----------|
| Status | No audit process | Audit completed before SA launch |
| Owner | AI Governance Lead | AI Governance Lead |
| Timeline | N/A | May 2026 |
| Dependencies | Audit firm engagement; budget ($150k-300k – covers MedX Diagnose + MedX Rx across SA + Nigeria, plus remediation support) | |

**Gap:** South Africa requires algorithmic audits for high-risk AI. Nothing done.

**Action:** Engage accredited audit firm by March 2026; complete audit by May 2026.

---

### ZA-AI-003: Lack of Explainability

| Field | Current | Required |
|-------|---------|----------|
| Status | No XAI | SHAP/LIME deployed |
| Owner | Engineering | Engineering |
| Timeline | N/A | May 2026 |
| Dependencies | Engineering resources | |

**Gap:** POPIA Section 18 gives patients right to explanation. No XAI implemented.

**Action:** Deploy SHAP/LIME for MedX Diagnose; document for patient requests.

---

### ZA-AI-004: No Human Rights Impact Assessment

| Field | Current | Required |
|-------|---------|----------|
| Status | No HRIA | HRIA completed |
| Owner | AI Governance Lead | AI Governance Lead |
| Timeline | N/A | 90 days |
| Dependencies | SA AI Policy Framework guidance | |

**Gap:** SA AI Policy Framework recommends HRIA for high-risk AI.

**Action:** Complete HRIA using SA framework guidelines.

---

### ZA-AI-005: Information Regulator Enforcement

| Field | Current | Required |
|-------|---------|----------|
| Status | Partial HIPAA compliance | POPIA gap analysis completed |
| Owner | Legal | Legal + Privacy |
| Timeline | N/A | 60 days |
| Dependencies | SA legal counsel | |

**Gap:** POPIA applies to AI processing patient data. No AI-specific POPIA analysis.

**Action:** Complete POPIA gap analysis for AI systems.

---

### NG-AI-001: NDPA Cross-Border Transfer Violation

| Field | Current | Required |
|-------|---------|----------|
| Status | No transfer assessment | TIA + safeguards completed |
| Owner | Legal + Privacy | Legal + Privacy |
| Timeline | N/A | 30 days |
| Dependencies | Nigeria legal counsel | |

**Gap:** Data from Nigeria to USA without NDPA Section 46 justification.

**Action:** Engage Nigeria counsel; complete Transfer Impact Assessment; implement safeguards.

---

### NG-AI-002: Digital Economy Bill Non-Compliance

| Field | Current | Required |
|-------|---------|----------|
| Status | None (bill pending) | Design for compliance |
| Owner | GRC | GRC + Engineering |
| Timeline | Ongoing | Monitor; preemptively design |
| Dependencies | Bill status | |

**Gap:** Bill expected 2026. May require transparency and human oversight.

**Action:** Track bill weekly; design architecture to accommodate expected requirements.

---

### NG-AI-003: Data Localization Conflict

| Field | Current | Required |
|-------|---------|----------|
| Status | Data stored in USA | Contingency plan |
| Owner | GRC + Engineering | GRC + Engineering |
| Timeline | N/A | 60 days (plan); if bill passes, 90 days to implement |
| Dependencies | Bill passage | |

**Gap:** Digital Sovereignty Bill would require local data storage – conflicts with US HQ.

**Action:** Develop contingency plan (Kenya data center or AWS Africa region).

---

### NG-AI-004: 2% Revenue Penalty Exposure

| Field | Current | Required |
|-------|---------|----------|
| Status | No contingency fund | Fund set aside |
| Owner | Finance | Finance |
| Timeline | N/A | 90 days |
| Dependencies | Nigeria revenue forecast | |

**Gap:** Digital Economy Bill penalties up to 2% of annual revenue.

**Action:** Set aside contingency fund (2% of projected Nigeria revenue).

---

### NG-AI-005: NITDA Registration Gap

| Field | Current | Required |
|-------|---------|----------|
| Status | No registration process | Register when framework finalized |
| Owner | Legal | Legal |
| Timeline | N/A | Upon NITDA framework release |
| Dependencies | NITDA finalizing requirements | |

**Gap:** NITDA registration required. No process yet.

**Action:** Monitor NITDA; register within 30 days of framework release.

---

### NG-AI-006: 30% Local R&D Requirement

| Field | Current | Required |
|-------|---------|----------|
| Status | R&D in USA/Kenya | Evaluation of local options |
| Owner | CTO | CTO |
| Timeline | N/A | 90 days |
| Dependencies | Bill passage | |

**Gap:** Digital Sovereignty Bill proposes 30% local R&D for AI on Nigerian data.

**Action:** Evaluate local partnership or R&D office options.

---

### X-AI-001: No AI Governance Program

| Field | Current | Required |
|-------|---------|----------|
| Status | None | NIST AI RMF implemented |
| Owner | CPO/CTO | AI Governance Lead |
| Timeline | N/A | 60 days (hire); 120 days (program) |
| Dependencies | Budget approval | |

**Gap:** 2,120 employees. Zero AI governance program.

**Action:** Hire AI Governance Lead; implement NIST AI RMF.

---

### X-AI-002: Pending Legislation Uncertainty

| Field | Current | Required |
|-------|---------|----------|
| Status | No monitoring | Weekly tracking dashboard |
| Owner | GRC | GRC |
| Timeline | N/A | 30 days |
| Dependencies | Legal research tools | |

**Gap:** Nigeria bills could change requirements overnight.

**Action:** Establish legislative tracking dashboard with 30-day reviews.

---

### X-AI-003: Inconsistent Compliance Approach

| Field | Current | Required |
|-------|---------|----------|
| Status | No unified policy | Single policy with jurisdiction appendices |
| Owner | AI Governance Lead | AI Governance Lead |
| Timeline | N/A | 90 days |
| Dependencies | AI Governance Lead hired | |

**Gap:** USA, SA, Nigeria have different rules. No unified approach.

**Action:** Create single AI governance policy with jurisdiction-specific appendices.

---

### X-AI-004: Cross-Border Data Flow Disruption

| Field | Current | Required |
|-------|---------|----------|
| Status | No contingency plan | Alternative location playbook |
| Owner | GRC + Engineering | GRC + Engineering |
| Timeline | N/A | 60 days |
| Dependencies | Kenya/EU legal assessment | |

**Gap:** If Nigeria passes data localization, operations stop.

**Action:** Develop alternative data processing locations (Kenya or EU).

---

### X-AI-005: No AI Compliance Staff

| Field | Current | Required |
|-------|---------|----------|
| Status | 0 FTEs | 3 FTEs |
| Owner | CPO/CTO/HR | CPO/CTO/HR |
| Timeline | N/A | 60 days |
| Dependencies | Budget approval (~$370k/year fully loaded – salaries, benefits, tools, travel) | |

**Gap:** Single most critical risk. No one owns AI compliance.

**Action:** Hire AI Governance Lead + 2 compliance analysts within 60 days.

---

## Summary: Gap Closure Status

| Risk ID | Gap | Severity | Timeline | Owner | Status |
|---------|-----|----------|----------|-------|--------|
| US-AI-001 | FDA submission | Critical | 45 days | Regulatory |  Open |
| US-AI-002 | BAAs | Critical | 30 days | Legal |  Open |
| US-AI-003 | State law tracking | Low | 60 days | GRC |  Open |
| ZA-AI-001 | POPIA TIA | Critical | 30 days | Legal |  Open |
| ZA-AI-002 | Algorithmic audit | Critical | May 2026 | AI Lead | Open |
| ZA-AI-003 | XAI | Critical | May 2026 | Engineering | Open |
| ZA-AI-004 | HRIA | High | 90 days | AI Lead |  Open |
| ZA-AI-005 | POPIA gap analysis | Medium | 60 days | Legal |  Open |
| NG-AI-001 | NDPA TIA | Critical | 30 days | Legal |  Open |
| NG-AI-002 | Bill prep | High | Ongoing | GRC |  Open |
| NG-AI-003 | Data localization plan | High | 60 days | GRC/Eng |  Open |
| NG-AI-004 | Penalty fund | High | 90 days | Finance |  Open |
| NG-AI-005 | NITDA registration | Medium | Upon release | Legal |  Open |
| NG-AI-006 | Local R&D eval | Medium | 90 days | CTO |  Open |
| X-AI-001 | AI governance program | Critical | 60-120 days | CPO/CTO |  Open |
| X-AI-002 | Legislative tracking | High | 30 days | GRC |  Open |
| X-AI-003 | Unified policy | High | 90 days | AI Lead | Open |
| X-AI-004 | Cross-border contingency | High | 60 days | GRC/Eng |  Open |
| X-AI-005 | AI compliance staff | Critical | 60 days | CPO/HR |  Open |

---

## Priority Action Summary

### Immediate (Next 7 Days)

| # | Action | Owner |
|---|--------|-------|
| 1 | Approve budget for AI compliance staff (3 FTEs, $370k/year) | CEO/CFO |
| 2 | Post job description for AI Governance Lead | CPO/HR |
| 3 | Engage SA and Nigeria legal counsel | Legal Lead |

### Short-Term (30 Days)

| # | Action | Owner |
|---|--------|-------|
| 4 | Execute BAAs with SA/Nigeria partners | Legal |
| 5 | Complete POPIA transfer impact assessment | Legal + Privacy |
| 6 | Complete NDPA transfer impact assessment | Legal + Privacy |
| 7 | Establish Nigeria legislative tracking dashboard | GRC |

### Medium-Term (90 Days)

| # | Action | Owner |
|---|--------|-------|
| 8 | File FDA 513(g) for MedX Diagnose/Rx | Regulatory |
| 9 | Complete POPIA gap analysis for AI | Legal |
| 10 | Complete HRIA | AI Governance Lead |
| 11 | Develop Nigeria data localization contingency plan | GRC + Engineering |
| 12 | Set aside 2% penalty contingency fund | Finance |
| 13 | Evaluate local R&D options (Nigeria) | CTO |
| 14 | Create unified AI governance policy | AI Governance Lead |


### Pre-Launch (May 2026)

| # | Action | Owner |
|---|--------|-------|
| 15 | Complete algorithmic audit | Audit firm + AI Lead |
| 16 | Deploy XAI (SHAP/LIME) | Engineering |
| 17 | Register with NITDA (if framework ready) | Legal |

---

## Bottom Line

>**19 risks. 0 closed. 8 critical. Target: May 2026 (algorithmic audit + XAI). Start now.**

*Gap Analysis*
