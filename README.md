# GRC Portfolio — Casey Hillmann, CISSP

**Cybersecurity Governance, Risk & Compliance · IT Risk Management · Third-Party Risk · IT Audit**

This repository holds sample GRC work products: policies, standards, risk assessments, framework gap assessments and mappings, third-party risk tools, and a complete information security audit lifecycle. They show how I approach governance and risk work end to end, from scoping and evidence collection through findings, control recommendations and executive reporting.

> **About these documents:** every item here is a sample work product built for **fictional organizations**: "Cyber Compliance Professionals" as the consulting firm and "Acme International" as the client. They were developed through my **MCSI Certified Expert GRC Practitioner** coursework and independent practice. **No employer or client data is included.**

---

## Contents

| # | Area | What it shows |
|---|------|---------------|
| 01 | [Third-Party Risk Management](#01--third-party-risk-management) | Vendor due diligence, SLAs, sourcing |
| 02 | [Assessments & Frameworks](#02--assessments--frameworks) | PCI DSS and ISO 27001 gap assessments, framework mapping, maturity assessment |
| 03 | [Risk Management](#03--risk-management) | Risk methodology, populated risk register, inherent vs. residual risk, heat maps, BIA |
| 04 | [IT Audit](#04--it-audit) | Full audit lifecycle: charter → scoping → sampling → testing → report |
| 05 | [Policies & Standards](#05--policies--standards) | Access control, data classification, vulnerability management, and incident response governance |
| 06 | [Privacy & Incident Response](#06--privacy--incident-response) | Breach disclosure, IR procedure, DPIA |

---

## 01 · Third-Party Risk Management

| Document | Description |
|---|---|
| [Third-Party Service Review Checklist](01-third-party-risk/Third-Party-Service-Review-Checklist.pdf) | Vendor due diligence checklist covering policies, incident history, detection and response, and audit history, with a compliant / partial / non-compliant rating |
| [Third-Party SLA Template](01-third-party-risk/Third-Party-SLA-Template.pdf) | Service level agreement template defining performance, availability, and response-time obligations between customer and provider |
| [SLA Best Practices](01-third-party-risk/SLA-Best-Practices.pdf) | Guidance on structuring SLAs by service type (support, network, backup and recovery) and choosing measures that drive the right behavior |
| [Request for Proposal (RFP) Template](01-third-party-risk/RFP-Template.pdf) | Vendor selection RFP with scope, schedule, proposal elements, and evaluation criteria |
| [Third-Party Management: Areas of Concern](01-third-party-risk/Study-Third-Party-Management-Risks.pdf) | Analysis of compliance, security, and operational risks introduced by third parties |

## 02 · Assessments & Frameworks

| Document | Description |
|---|---|
| [PCI DSS v4.0 Gap Assessment Workbook](02-assessments-and-frameworks/PCI-DSS-Gap-Assessment-Workbook.xlsx) ([PDF preview](02-assessments-and-frameworks/PCI-DSS-Gap-Assessment-Workbook-Preview.pdf)) | Requirement-by-requirement gap assessment across all 12 PCI DSS requirements, with a summary view |
| [ISO 27001 Gap Assessment Workbook](02-assessments-and-frameworks/ISO-27001-Gap-Assessment-Workbook.xlsx) ([PDF preview](02-assessments-and-frameworks/ISO-27001-Gap-Assessment-Workbook-Preview.pdf)) | Annex A control gap assessment with evidence of compliance, status, and notes |
| [PCI DSS vs. ISO 27001 Comparison](02-assessments-and-frameworks/PCI-DSS-vs-ISO-27001-Comparison.pdf) | Side-by-side analysis of scope, structure, audit process, controls, and cost of compliance |
| [ISO 27001 to COBIT 2019 Mapping](02-assessments-and-frameworks/ISO-27001-to-COBIT-2019-Mapping.pdf) | Cross-framework mapping across all five COBIT domains (EDM, APO, BAI, DSS, MEA), with identified framework gaps |
| [Cybersecurity Maturity Assessment Questionnaire](02-assessments-and-frameworks/Cybersecurity-Maturity-Questionnaire.xlsx) ([PDF preview](02-assessments-and-frameworks/Cybersecurity-Maturity-Questionnaire-Preview.pdf)) | Maturity questionnaire covering asset management, classification, and protective controls |
| [Regulatory Readiness Audit Report](02-assessments-and-frameworks/Regulatory-Readiness-Report.pdf) | Readiness review identifying non-compliance risks (firewall configuration, default credentials, legacy encryption, unsupported systems, access control, logging) |
| [Regulatory Readiness: Control Recommendations](02-assessments-and-frameworks/Regulatory-Readiness-Controls.pdf) | Primary and secondary controls mapped to each control objective and risk |

## 03 · Risk Management

| Document | Description |
|---|---|
| [Risk Management Guide](03-risk-management/Risk-Management-Guide.pdf) | Enterprise risk methodology: identification, analysis, evaluation, treatment, monitoring, and roles |
| [Risk Register & Matrix](03-risk-management/Risk-Matrix.xlsx) ([PDF preview](03-risk-management/Risk-Matrix-Preview.pdf)) | Populated sample risk register with 18 risks (third-party, access, vulnerability, cloud, fraud, PCI) mapped to CIS Controls v8: owners, response strategy, inherent vs. residual ratings, controls, and auto-calculated inherent and residual heat maps |
| [Risk Heat Map](03-risk-management/Risk-Heat-Map.xlsx) ([PDF preview](03-risk-management/Risk-Heat-Map-Preview.pdf)) | Probability × impact scoring with rating thresholds and audit frequency |
| [Business Impact Analysis Template](03-risk-management/Business-Impact-Analysis-Template.xlsx) ([PDF preview](03-risk-management/Business-Impact-Analysis-Template-Preview.pdf)) | BIA workbook covering RTO/RPO, recovery strategy, and impact by process, staff, product, supplier, and strategy |
| [Payroll Process Risk Assessment](03-risk-management/Payroll-Process-Risk-Assessment.pdf) | Process-level risk assessment with risk criteria, appetite, matrix, and process ratings |

## 04 · IT Audit

The information security audit lifecycle, in order, from charter through final reporting:

| Step | Document | Description |
|---|---|---|
| 1 | [Audit Charter](04-it-audit/01-Audit-Charter.pdf) | Purpose, authority, objectives, and responsibilities |
| 2 | [Engagement & Statement of Work](04-it-audit/02-Engagement-Letter-SOW.pdf) | Engagement process, deliverables, timing, and PCI DSS alignment |
| 3 | [Audit Scoping](04-it-audit/03-Audit-Scoping.pdf) | Information sources, key considerations, approach, and challenges |
| 4 | [Evidence Planning](04-it-audit/04-Evidence-Planning.pdf) | Evidence considerations, collection, and reliability verification |
| 5 | [Audit Sampling Methodology](04-it-audit/05-Audit-Sampling.pdf) | Attribute vs. variable and statistical vs. non-statistical sampling, with the rationale for the approach chosen |
| 6 | [Evidence Collection Procedure](04-it-audit/06-Evidence-Collection.pdf) | Data collection process and integrity considerations |
| 7 | [Control Effectiveness Testing](04-it-audit/07-Control-Effectiveness-Testing.pdf) | Compliance and substantive testing approach |
| 8 | [Logical Access Review Checklist](04-it-audit/08-Logical-Access-Review-Checklist.pdf) | Access control audit program: passwords, role-based access, logging, third-party and remote access |
| 9 | [Integrated Audit Report: Payroll](04-it-audit/09-Integrated-Audit-Report-Payroll.pdf) | Business process and IT controls integrated audit with process flow and risk assessment |
| 10 | [Audit Reporting & Executive Summary Guide](04-it-audit/10-Audit-Reporting-Executive-Summary.pdf) | Structuring findings, audit opinions, recommendations, and executive summaries |

## 05 · Policies & Standards

| Document | Description |
|---|---|
| [Access Control Standard](05-policies-and-standards/Access-Control-Standard.pdf) | User access management, password, network, remote, and OS access requirements |
| [Data Classification Policy](05-policies-and-standards/Data-Classification-Policy.pdf) | Classification levels, roles, encryption, and reclassification (NIST 800-53 r5 referenced) |
| [Vulnerability & Patch Management Standard](05-policies-and-standards/Vulnerability-Patch-Management-Standard.pdf) | Risk classification, remediation, configuration, monitoring, and program metrics |
| [Incident Response Policy](05-policies-and-standards/Incident-Response-Policy.pdf) | Incident response governance and responsibilities |

## 06 · Privacy & Incident Response

| Document | Description |
|---|---|
| [Breach Disclosure Guide](06-privacy-and-incident-response/Breach-Disclosure-Guide.pdf) | Roles, regulatory considerations (GDPR, HIPAA, PCI DSS, and Illinois requirements), and when to engage third-party experts |
| [Incident Response Procedure](06-privacy-and-incident-response/Incident-Response-Procedure.pdf) | Preparation, identification, containment, evidence preservation, and recovery steps |
| [DPIA Question Set](06-privacy-and-incident-response/DPIA-Questions.pdf) | Data protection impact assessment covering lawful basis, minimization, retention, and disclosure |

---

## Frameworks & Standards Referenced

`ISO/IEC 27001` · `PCI DSS v4.0` · `COBIT 2019` · `CIS Controls v8` · `NIST SP 800-53 r5` · `NIST CSF` · `GDPR` · `HIPAA`

## About Me

GRC and IT risk leader with 13+ years in IT and cybersecurity. I built enterprise Third-Party Risk Management and Risk-Based Vulnerability Management programs from inception, and I lead control assessments against NIST CSF, CIS Controls v8, and CMMC.

**Certifications:** CISSP · MCSI Certified Expert GRC Practitioner · AWS Certified Cloud Practitioner · CompTIA PenTest+ · CNVP · Security+ · Network+

**Connect:** [linkedin.com/in/caseyhillmann](https://www.linkedin.com/in/caseyhillmann)

---

<sub>© Casey Hillmann. Shared for portfolio and educational purposes. All organizations, people, and data in these documents are fictional.</sub>
