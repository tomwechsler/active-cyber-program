# ACP Control Mapping

This document maps the controls of the **Active Cyber Program (ACP)** to the following frameworks and regulations:

| Reference          | Version                                                                 |
| ------------------ | ----------------------------------------------------------------------- |
| **NIS2**           | Directive (EU) 2022/2555, in particular Articles 20, 21 and 23          |
| **ISO/IEC 27001**  | ISO/IEC 27001:2022 including Amendment 1:2024, clauses 4–10 and Annex A |
| **NIST CSF 2.0**   | NIST Cybersecurity Framework 2.0 (NIST CSWP 29, February 2024)          |
| **NIST AI RMF**    | NIST AI Risk Management Framework 1.0 (NIST AI 100-1, January 2023)     |
| **DORA**           | Regulation (EU) 2022/2554 (Digital Operational Resilience Act), see the DORA overview below |
| **ISO/IEC 42001**  | ISO/IEC 42001:2023, AI management system, clauses and Annex A control groups (Domain 11 only) |
| **OWASP**          | OWASP GenAI LLM Top 10 2026 and OWASP Top 10 for Agentic Applications 2026, see the AI security overview below |
| **ISO/IEC 27090**  | ISO/IEC 27090:2026, security threats and compromises to AI systems (reference, see the AI security overview below) |

The mapping helps organizations to:

* reuse ACP assessment results for NIS2, ISO/IEC 27001 or NIST CSF activities
* explain ACP results to customers, auditors and authorities
* identify topics that ACP does not cover and that must be addressed separately

---

# Important Notes

* The mapping shows **thematic relationships**. A referenced requirement may be covered only partially by the ACP control.
* An ACP Certification **does not** constitute NIS2 compliance, DORA compliance, an ISO/IEC 27001 or ISO/IEC 42001 certification, or conformity with the NIST CSF or the NIST AI RMF.
* NIS2 is implemented through national law in the EU member states, for example in Germany by the NIS-2-Umsetzungsgesetz (in force since 6 December 2025) and in Austria by the NISG 2026 (in force since 1 October 2026). National requirements and implementing acts, such as Commission Implementing Regulation (EU) 2024/2690 for certain digital service providers, may contain additional or more detailed requirements.
* DORA is not shown in the domain tables because its articles are broader than individual controls. The [DORA overview](#dora-overview) lists the ACP controls for each DORA article.
* Control IDs refer to the ACP assessment checklist (`assessment/assessment-checklist.md`). Titles of the referenced requirements are listed in the reference index at the end of this document.
* Amendment 1:2024 to ISO/IEC 27001:2022 adds climate change as a topic to clauses 4.1 and 4.2. The clause and control numbers used in this mapping remain unchanged.
* On 9 December 2026, NIST published the initial public draft of the first revision of the AI RMF, renamed Super Intelligence Risk Management Framework (SI RMF) 2.0 ([NIST page](https://www.nist.gov/itl/ai-risk-management-framework)). Comments are open until 8 February 2027. Until the final version is published, ACP refers to AI RMF 1.0 and will then review the mapping of Domain 11.

## Notation

| Notation       | Meaning                                                           |
| -------------- | ----------------------------------------------------------------- |
| Art. 21(2)(a)  | NIS2 Article 21, paragraph 2, point (a)                           |
| Cl. 6.1.2      | ISO/IEC 27001:2022 clause 6.1.2                                   |
| A.5.9          | ISO/IEC 27001:2022 Annex A control 5.9                            |
| GV.RR-02       | NIST CSF 2.0 subcategory                                          |
| GOVERN 1.6     | NIST AI RMF subcategory (GOVERN 1 = category)                     |

## Sources and Copyright

* **ISO/IEC standards** are protected by the copyright of ISO and IEC. This document refers only to clause and control numbers and their titles and describes the relationships in its own words. It does not reproduce the text of the standards. The standards can be obtained from ISO or from national standards bodies such as SNV, DIN or Austrian Standards.
* **NIST publications** (NIST CSWP 29, NIST AI 100-1) are public information. Titles are quoted with their source.
* **Legal texts and official publications** (NIS2, DORA, Cyber Resilience Act, Swiss Information Security Act, FINMA Circular 2023/1, ICT minimum standard, BACS CSRM and CyRA, joint guidance of national cyber security agencies) are referenced by article or title.
* The **OWASP GenAI LLM Top 10 2026** and the **OWASP Top 10 for Agentic Applications 2026** are published by the [OWASP GenAI Security Project](https://genai.owasp.org/) under the [Creative Commons Attribution-ShareAlike 4.0 license (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/). This document uses only the identifiers and names of the risks. The coverage assessments are ACP's own.
* Names of standards and organizations are used only to identify the referenced documents.

---

# Domain 1 – Business & Security Governance

| ACP  | Control | NIS2 | ISO/IEC 27001:2022 | NIST CSF 2.0 |
| ---- | ------- | ---- | ------------------ | ------------ |
| 1.1 | A cybersecurity strategy is documented | Art. 20(1), Art. 21(2)(a) | Cl. 5.1, 5.2, 6.2; A.5.31 | GV.OC-01, GV.OC-03, GV.RM-01 |
| 1.2 | Cybersecurity objectives are defined and aligned with business goals | Art. 20(1) | Cl. 6.2 | GV.OC-01, GV.OC-04, GV.RM-01 |
| 1.3 | Security responsibilities are assigned within the organization | Art. 20(1) | Cl. 5.3; A.5.2 | GV.RR-01, GV.RR-02, GV.SC-02 |
| 1.4 | Security topics are discussed at management level | Art. 20(1) | Cl. 5.1, 9.3 | GV.RR-01, GV.OV-01 |
| 1.5 | Security initiatives are planned and tracked | Art. 21(1) | Cl. 6.2, 8.1 | GV.RR-03, ID.RA-06 |
| 1.6 | Security reporting to leadership exists | Art. 20(1) | Cl. 9.3 | GV.OV-01, GV.OV-03 |

---

# Domain 2 – Risk Management

| ACP  | Control | NIS2 | ISO/IEC 27001:2022 | NIST CSF 2.0 |
| ---- | ------- | ---- | ------------------ | ------------ |
| 2.1 | Cybersecurity risks are formally identified | Art. 21(2)(a) | Cl. 6.1.2, 8.2; A.5.8 | ID.RA-03, ID.RA-07 |
| 2.2 | A risk register exists | Art. 21(2)(a) | Cl. 6.1.2, 8.2 | GV.RM-06 |
| 2.3 | Risks are evaluated based on impact and likelihood | Art. 21(2)(a) | Cl. 6.1.2 | GV.RM-02, ID.RA-04, ID.RA-05 |
| 2.4 | Risk mitigation measures are defined | Art. 21(1), Art. 21(2)(a) | Cl. 6.1.3, 8.3 | ID.RA-06 |
| 2.5 | Risk reviews are conducted periodically | Art. 21(2)(a), Art. 21(2)(f) | Cl. 8.2 | GV.OV-02, ID.RA-05 |
| 2.6 | Supply chain risks are assessed and security requirements are agreed with critical suppliers | Art. 21(2)(d), Art. 21(3) | A.5.19, A.5.20, A.5.21, A.5.22 | GV.SC-04, GV.SC-05, GV.SC-07, GV.SC-10 |

For third-party AI services, see also NIST AI RMF GOVERN 6 and MANAGE 3.

---

# Domain 3 – Security Policies & Processes

| ACP  | Control | NIS2 | ISO/IEC 27001:2022 | NIST CSF 2.0 |
| ---- | ------- | ---- | ------------------ | ------------ |
| 3.1 | An information security policy exists | Art. 21(2)(a) | Cl. 5.2; A.5.1 | GV.PO-01, GV.PO-02 |
| 3.2 | Acceptable use policies are defined | Art. 21(2)(g) | A.5.10, A.6.7 | GV.PO-01 |
| 3.3 | Backup policies are documented | Art. 21(2)(c) | A.8.13 | PR.DS-11 |
| 3.4 | Patch management procedures exist | Art. 21(2)(e) | A.8.8 | PR.PS-02 |
| 3.5 | Incident response procedures are defined | Art. 21(2)(b) | A.5.24, A.5.26, A.5.28 | GV.SC-08, ID.IM-04, RS.AN-07, RS.MI-01 |
| 3.6 | Security responsibilities are agreed with employees, and security procedures are communicated to them | Art. 21(2)(g), Art. 21(2)(i) | Cl. 7.3, 7.4; A.6.1, A.6.2, A.6.3, A.6.6 | PR.AT-01, GV.RR-04 |
| 3.7 | Payment approvals and changes to bank details are protected against fraud (four-eyes principle, verification through a known contact) | Art. 21(2)(g) | A.5.3, A.6.3 | PR.AA-05, PR.AT-01 |

---

# Domain 4 – Identity & Access Management

| ACP  | Control | NIS2 | ISO/IEC 27001:2022 | NIST CSF 2.0 |
| ---- | ------- | ---- | ------------------ | ------------ |
| 4.1 | User account management is controlled | Art. 21(2)(i) | A.5.16, A.5.17, A.5.18 | PR.AA-01, PR.AA-02 |
| 4.2 | Role-based access control is implemented | Art. 21(2)(i) | A.5.15, A.5.18, A.8.3 | PR.AA-05 |
| 4.3 | Multi-factor authentication is enforced for all logins reachable from the internet and for administrative accounts **[KO]** | Art. 21(2)(j) | A.5.17, A.8.5 | PR.AA-03 |
| 4.4 | Privileged accounts are restricted and monitored **[KO]** | Art. 21(2)(i) | A.5.17, A.8.2, A.8.18 | PR.AA-05, DE.CM-03 |
| 4.5 | Access rights are reviewed periodically | Art. 21(2)(i) | A.5.18 | PR.AA-05 |
| 4.6 | User accounts are removed when employees leave | Art. 21(2)(i) | A.5.11, A.5.18, A.6.5 | PR.AA-01, PR.AA-05 |

---

# Domain 5 – Infrastructure Security

| ACP  | Control | NIS2 | ISO/IEC 27001:2022 | NIST CSF 2.0 |
| ---- | ------- | ---- | ------------------ | ------------ |
| 5.1 | An inventory of systems and servers exists | Art. 21(2)(i) | A.5.9 | ID.AM-01, ID.AM-02, ID.AM-04 |
| 5.2 | Secure configuration standards are defined | Art. 21(2)(e) | A.8.9 | PR.PS-01 |
| 5.3 | Systems are regularly patched and updated **[KO]** | Art. 21(2)(e) | A.8.8 | ID.RA-01, PR.PS-02 |
| 5.4 | Administrative access to systems is restricted | Art. 21(2)(i) | A.7.2, A.7.3, A.7.8, A.8.2, A.8.18 | PR.AA-05, PR.AA-06, PR.IR-01 |
| 5.5 | System and software changes are documented and approved, following secure development practices where software is developed or commissioned | Art. 21(2)(e) | A.8.25, A.8.32 | ID.RA-07, PR.PS-01, PR.PS-06 |
| 5.6 | Cloud infrastructure follows secure configuration practices | Art. 21(2)(d), Art. 21(2)(e) | A.5.23 | PR.PS-01 |
| 5.7 | Internet-facing systems are known, limited to what is needed and patched with priority | Art. 21(2)(e) | A.5.9, A.8.8, A.8.20 | ID.AM-02, ID.RA-01, PR.IR-01 |

---

# Domain 6 – Endpoint Security

| ACP  | Control | NIS2 | ISO/IEC 27001:2022 | NIST CSF 2.0 |
| ---- | ------- | ---- | ------------------ | ------------ |
| 6.1 | Endpoint protection software is deployed | Art. 21(2)(g) | A.8.7, A.8.23 | DE.CM-09 |
| 6.2 | Devices are centrally managed | Art. 21(2)(g) | A.8.1 | PR.PS-01, PR.PS-05 |
| 6.3 | Disk encryption is enabled on endpoints | Art. 21(2)(h) | A.8.1, A.8.24 | PR.DS-01 |
| 6.4 | Endpoint updates are automatically deployed | Art. 21(2)(e), Art. 21(2)(g) | A.8.8 | PR.PS-02 |
| 6.5 | Mobile devices are managed securely | Art. 21(2)(g) | A.6.7, A.8.1 | PR.PS-01 |
| 6.6 | Lost or stolen devices can be remotely controlled or wiped | Art. 21(2)(g) | A.7.9, A.7.14, A.8.1, A.8.10 | PR.DS-01, PR.PS-03 |

---

# Domain 7 – Network Security

| ACP  | Control | NIS2 | ISO/IEC 27001:2022 | NIST CSF 2.0 |
| ---- | ------- | ---- | ------------------ | ------------ |
| 7.1 | Network firewalls are implemented | Art. 21(2)(a) | A.8.20 | PR.IR-01 |
| 7.2 | Network segmentation is used where appropriate | Art. 21(2)(a) | A.8.22 | PR.IR-01 |
| 7.3 | Secure remote access (e.g., VPN or Zero Trust Network Access) is implemented | Art. 21(2)(i), Art. 21(2)(j) | A.6.7, A.8.20 | PR.AA-03, PR.IR-01 |
| 7.4 | Network traffic monitoring is performed | Art. 21(2)(b) | A.8.16 | DE.CM-01 |
| 7.5 | Wireless networks are securely configured | Art. 21(2)(a) | A.8.20, A.8.21 | PR.IR-01 |
| 7.6 | Network access is restricted to authorized devices | Art. 21(2)(i) | A.8.20 | PR.AA-03, PR.IR-01 |
| 7.7 | Email is protected against phishing, sender spoofing and malware | Art. 21(2)(g) | A.5.14, A.8.7 | PR.DS-02, DE.CM-09 |

---

# Domain 8 – Data Protection, Backup & Recovery

| ACP  | Control | NIS2 | ISO/IEC 27001:2022 | NIST CSF 2.0 |
| ---- | ------- | ---- | ------------------ | ------------ |
| 8.1 | Sensitive data is identified and classified | Art. 21(2)(i) | A.5.12, A.5.13 | ID.AM-05, ID.AM-07 |
| 8.2 | Encryption is used to protect sensitive data based on a defined cryptography policy | Art. 21(2)(h) | A.8.24 | PR.DS-01, PR.DS-02 |
| 8.3 | Secure file transfer mechanisms are used | Art. 21(2)(h) | A.5.14 | PR.DS-02 |
| 8.4 | Backup procedures are implemented and tested **[KO]** | Art. 21(2)(c) | A.8.13 | PR.DS-11, RC.RP-03 |
| 8.5 | Backup data is protected from unauthorized access and tampering **[KO]** | Art. 21(2)(c) | A.8.13 | PR.DS-11 |
| 8.6 | Files exchanged or archived outside protected systems are encrypted using current algorithms (e.g., AES-256) | Art. 21(2)(h) | A.5.14, A.8.24 | PR.DS-01, PR.DS-02 |
| 8.7 | Business continuity and disaster recovery plans are documented and tested | Art. 21(2)(c) | A.5.29, A.5.30, A.7.11, A.8.14 | ID.IM-04, PR.IR-03, RC.RP-01, RC.RP-05 |
| 8.8 | Crisis management and emergency communication are defined | Art. 21(2)(c), Art. 21(2)(j) | A.5.24, A.5.29 | RS.CO-03, RC.CO-03 |

---

# Domain 9 – Monitoring & Incident Response

| ACP  | Control | NIS2 | ISO/IEC 27001:2022 | NIST CSF 2.0 |
| ---- | ------- | ---- | ------------------ | ------------ |
| 9.1 | Security logs are collected | Art. 21(2)(b) | A.8.15, A.8.17 | PR.PS-04 |
| 9.2 | Log monitoring is performed | Art. 21(2)(b) | A.8.16 | DE.CM-01, DE.CM-09, DE.AE-03 |
| 9.3 | Security alerts are reviewed regularly | Art. 21(2)(b) | A.5.25, A.8.16 | DE.AE-02, DE.AE-06 |
| 9.4 | Incident response procedures are documented and operational **[KO]** | Art. 21(2)(b) | A.5.24, A.5.26 | ID.IM-04, RS.MA-01 |
| 9.5 | Security incidents are recorded and investigated | Art. 21(2)(b) | A.5.25, A.5.27, A.5.28 | RS.MA-02, RS.AN-03 |
| 9.6 | Incident escalation and reporting paths, including regulatory reporting obligations, are defined | Art. 21(2)(b), Art. 23 | A.5.5, A.5.24, A.5.25, A.6.8 | DE.AE-08, RS.MA-04, RS.CO-02 |

---

# Domain 10 – Continuous Improvement

| ACP  | Control | NIS2 | ISO/IEC 27001:2022 | NIST CSF 2.0 |
| ---- | ------- | ---- | ------------------ | ------------ |
| 10.1 | Security reviews are conducted periodically | Art. 21(2)(f) | Cl. 9.1, 9.3 | ID.IM-01 |
| 10.2 | Security audits or assessments are performed | Art. 21(2)(f) | Cl. 9.2; A.5.35, A.5.36 | ID.IM-01 |
| 10.3 | Vulnerabilities are identified through regular assessments, and reported vulnerabilities are handled | Art. 21(2)(e), Art. 21(2)(f) | A.8.8 | ID.RA-01, ID.RA-08, ID.IM-02 |
| 10.4 | Improvement actions are tracked | Art. 21(2)(f) | Cl. 10.1, 10.2 | ID.IM-01, ID.IM-03 |
| 10.5 | Security awareness training is provided to employees and management | Art. 20(2), Art. 21(2)(g) | Cl. 7.2, 7.3; A.6.3 | PR.AT-01, PR.AT-02 |
| 10.6 | Security metrics or KPIs are evaluated | Art. 21(2)(f) | Cl. 9.1 | GV.OV-03 |

---

# Domain 11 – AI Security

ISO/IEC 27001 does not contain AI-specific requirements; the ISO/IEC 27001 column uses the general requirements that also apply to AI systems. For Domain 11, the mapping additionally refers to ISO/IEC 42001:2023 at the level of its clauses and Annex A control groups.

| ACP  | Control | NIS2 | ISO/IEC 27001:2022 | NIST CSF 2.0 | NIST AI RMF 1.0 | ISO/IEC 42001:2023 |
| ---- | ------- | ---- | ------------------ | ------------ | --------------- | ------------------ |
| 11.1 | AI systems are identified and inventoried, with defined owners | Art. 21(2)(i) | A.5.9 | ID.AM-02, GV.RR-02 | GOVERN 1.6, GOVERN 2.1 | A.3, A.4 |
| 11.2 | AI security risks are assessed | Art. 21(2)(a) | Cl. 6.1.2, 8.2 | ID.RA-04, ID.RA-05 | MAP 1, MAP 4, MEASURE 2.7 | Cl. 6.1.2, 6.1.4, A.5 |
| 11.3 | AI usage policies and security controls are defined and implemented | Art. 21(2)(a), Art. 21(2)(i) | A.5.1, A.5.10, A.8.3 | GV.PO-01, PR.AA-05 | GOVERN 1, MANAGE 1 | A.2, A.9 |
| 11.4 | AI systems are monitored for security events and unexpected behavior | Art. 21(2)(b) | A.8.16 | DE.CM-09 | MEASURE 2.4, MANAGE 4.1 | A.6 |
| 11.5 | AI security incidents are investigated | Art. 21(2)(b) | A.5.24, A.5.25, A.5.26, A.5.27 | RS.AN-03 | MANAGE 4.3 | A.8 |
| 11.6 | AI security is included in management reporting and continuous improvement | Art. 20(1), Art. 21(2)(f) | Cl. 9.3, 10.1 | GV.OV-01, ID.IM-01 | GOVERN 1.5, GOVERN 2.3, MEASURE 3 | Cl. 9.3, 10.1 |
| 11.7 | AI agents and AI integrations have only the access rights they need, and critical actions require human approval | Art. 21(2)(i) | A.5.15, A.8.2 | PR.AA-05 | MEASURE 2.7, MANAGE 1 | A.9 |
| 11.8 | AI services and AI providers are assessed before use | Art. 21(2)(d), Art. 21(3) | A.5.19, A.5.20, A.5.23 | GV.SC-05, GV.SC-07 | GOVERN 6, MANAGE 3 | A.10 |
| 11.9 | AI-generated results are reviewed by people before they are used for important decisions, published or put into production | – | – | – | GOVERN 3.2, MAP 3.5 | A.9 |

---

# NIS2 Coverage Overview

The following table shows how the NIS2 cybersecurity risk-management and governance requirements are addressed by ACP controls. The column ACP controls lists all controls that refer to the requirement in the domain tables above.

| NIS2 requirement | Topic | ACP controls | Coverage |
| ---------------- | ----- | ------------ | -------- |
| Art. 20(1) | Management bodies approve and oversee cybersecurity risk-management measures | 1.1, 1.2, 1.3, 1.4, 1.6, 11.6 | Covered |
| Art. 20(2) | Training for members of management bodies | 10.5 | Covered |
| Art. 21(2)(a) | Policies on risk analysis and information system security | 1.1, 2.1, 2.2, 2.3, 2.4, 2.5, 3.1, 7.1, 7.2, 7.5, 11.2, 11.3 | Covered |
| Art. 21(2)(b) | Incident handling | 3.5, 7.4, 9.1, 9.2, 9.3, 9.4, 9.5, 9.6, 11.4, 11.5 | Covered |
| Art. 21(2)(c) | Business continuity, backup management, disaster recovery, crisis management | 3.3, 8.4, 8.5, 8.7, 8.8 | Covered |
| Art. 21(2)(d), Art. 21(3) | Supply chain security | 2.6, 5.6, 11.8 | Covered |
| Art. 21(2)(e) | Security in acquisition, development and maintenance, including vulnerability handling and disclosure | 3.4, 5.2, 5.3, 5.5, 5.6, 5.7, 6.4, 10.3 | Partial – secure development is assessed only at a basic level within 5.5; detailed secure development requirements are not covered |
| Art. 21(2)(f) | Assessing the effectiveness of risk-management measures | 2.5, 10.1, 10.2, 10.3, 10.4, 10.6, 11.6 | Covered |
| Art. 21(2)(g) | Basic cyber hygiene and cybersecurity training | 3.2, 3.6, 3.7, 6.1, 6.2, 6.4, 6.5, 6.6, 7.7, 10.5 | Covered |
| Art. 21(2)(h) | Cryptography and encryption | 6.3, 8.2, 8.3, 8.6 | Covered |
| Art. 21(2)(i) | Human resources security, access control, asset management | 3.6, 4.1, 4.2, 4.4, 4.5, 4.6, 5.1, 5.4, 7.3, 7.6, 8.1, 11.1, 11.3, 11.7 | Covered |
| Art. 21(2)(j) | Multi-factor authentication, secured communications, secured emergency communication | 4.3, 7.3, 8.8 | Partial – emergency communication is addressed by 8.8; no requirement for secured voice, video and text communication |
| Art. 23 | Reporting of significant incidents (early warning within 24 hours, incident notification within 72 hours, final report within one month) | 9.6 | Covered – reporting obligations, deadlines and responsibilities must be defined |

---

# NIST CSF 2.0 Coverage Overview

This overview summarizes the mapping above at the level of the 22 NIST CSF 2.0 categories. It shows which ACP controls relate to each category and how many of the category's subcategories are referenced in the mapping.

The number of referenced subcategories shows the breadth of the mapping, not the degree of fulfillment. ACP is a practical framework for small and medium-sized organizations and deliberately does not cover every subcategory.

| Function | Category | ACP controls | Subcategories referenced | Not addressed by ACP (examples) |
| -------- | -------- | ------------ | ------------------------ | ------------------------------- |
| Govern | GV.OC Organizational Context | 1.1, 1.2 | 3 of 5 | Stakeholder needs (GV.OC-02) and dependencies (GV.OC-05) are not assessed separately |
| Govern | GV.RM Risk Management Strategy | 1.1, 1.2, 2.2, 2.3 | 3 of 7 | Integration into enterprise risk management (GV.RM-03) and strategic opportunities (GV.RM-07) are not assessed separately |
| Govern | GV.RR Roles, Responsibilities, and Authorities | 1.3, 1.4, 1.5, 3.6, 11.1 | 4 of 4 | – |
| Govern | GV.PO Policy | 3.1, 3.2, 11.3 | 2 of 2 | – |
| Govern | GV.OV Oversight | 1.4, 1.6, 2.5, 10.6, 11.6 | 3 of 3 | – |
| Govern | GV.SC Cybersecurity Supply Chain Risk Management | 1.3, 2.6, 3.5, 11.8 | 6 of 10 | No complete supply chain risk management program (GV.SC-01); supplier security is assessed at a basic level in 2.6 |
| Identify | ID.AM Asset Management | 5.1, 5.7, 8.1, 11.1 | 5 of 7 | Network data flows (ID.AM-03) and asset life cycle management (ID.AM-08) are not required |
| Identify | ID.RA Risk Assessment | 1.5, 2.1, 2.3, 2.4, 2.5, 5.3, 5.5, 5.7, 10.3, 11.2 | 7 of 10 | Threat intelligence (ID.RA-02) is not required |
| Identify | ID.IM Improvement | 3.5, 8.7, 9.4, 10.1, 10.2, 10.3, 10.4, 11.6 | 4 of 4 | – |
| Protect | PR.AA Identity Management, Authentication, and Access Control | 3.7, 4.1, 4.2, 4.3, 4.4, 4.5, 4.6, 5.4, 7.3, 7.6, 11.3, 11.7 | 5 of 6 | Protection of identity assertions (PR.AA-04) is not assessed separately; physical access (PR.AA-06) is assessed only for servers, network devices and backup media (5.4) |
| Protect | PR.AT Awareness and Training | 3.6, 3.7, 10.5 | 2 of 2 | – |
| Protect | PR.DS Data Security | 3.3, 6.3, 6.6, 7.7, 8.2, 8.3, 8.4, 8.5, 8.6 | 3 of 4 | Protection of data in use (PR.DS-10) is not covered |
| Protect | PR.PS Platform Security | 3.4, 5.2, 5.3, 5.5, 5.6, 6.2, 6.4, 6.5, 6.6, 9.1 | 6 of 6 | Hardware life cycle (PR.PS-03) is addressed through secure disposal (6.6), not in full |
| Protect | PR.IR Technology Infrastructure Resilience | 5.4, 5.7, 7.1, 7.2, 7.3, 7.5, 7.6, 8.7 | 2 of 4 | Capacity management (PR.IR-04) is not covered |
| Detect | DE.CM Continuous Monitoring | 4.4, 6.1, 7.4, 7.7, 9.2, 11.4 | 3 of 5 | Monitoring of the physical environment (DE.CM-02) and of external service providers (DE.CM-06) is not explicitly required |
| Detect | DE.AE Adverse Event Analysis | 9.2, 9.3, 9.6 | 4 of 6 | Integration of threat intelligence into the analysis (DE.AE-07) is not required |
| Respond | RS.MA Incident Management | 9.4, 9.5, 9.6 | 3 of 5 | Categorization and prioritization of incidents (RS.MA-03) and criteria for initiating recovery (RS.MA-05) are not assessed separately |
| Respond | RS.AN Incident Analysis | 3.5, 9.5, 11.5 | 2 of 4 | Detailed investigation and forensic requirements are not assessed separately; 3.5 only asks whether evidence is preserved |
| Respond | RS.CO Incident Response Reporting and Communication | 8.8, 9.6 | 2 of 2 | – |
| Respond | RS.MI Incident Mitigation | 3.5 | 1 of 2 | Eradication (RS.MI-02) is not assessed separately |
| Recover | RC.RP Incident Recovery Plan Execution | 8.4, 8.7 | 3 of 6 | Recovery after incidents is assessed through continuity and recovery plans (8.7), not in detail |
| Recover | RC.CO Incident Recovery Communication | 8.8 | 1 of 2 | Public updates on recovery (RC.CO-04) are not required |

In total, the mapping references **74 of 106** NIST CSF 2.0 subcategories in **22 of 22** categories.

---

# AI Security Overview

ACP Domain 11 is designed for organizations that **use** AI services, AI assistants and AI agents, and for organizations that operate their own AI applications such as chatbots. The following overviews show how Domain 11 relates to current AI security references. Coverage refers to an assessment at the level of an ACP control, not to a technical security test.

## NIST AI RMF 1.0 Functions

This overview summarizes the NIST AI RMF column of the Domain 11 table by function. A category counts as referenced if the category itself or one of its subcategories is referenced. ACP Domain 11 assesses the security of AI systems. Trustworthiness characteristics beyond security and the impacts of AI on individuals and society are not covered, see [Topics Not Covered by ACP](#topics-not-covered-by-acp).

| Function | ACP controls | Categories referenced |
| -------- | ------------ | --------------------- |
| GOVERN | 11.1, 11.3, 11.6, 11.8, 11.9 | 4 of 6 |
| MAP | 11.2, 11.9 | 3 of 5 |
| MEASURE | 11.2, 11.4, 11.6, 11.7 | 2 of 4 |
| MANAGE | 11.3, 11.4, 11.5, 11.7, 11.8 | 3 of 4 |

In total, Domain 11 references **12 of 19** NIST AI RMF categories.

## ISO/IEC 42001:2023 Control Groups

This overview summarizes the ISO/IEC 42001 column of the Domain 11 table. ISO/IEC 42001 specifies a management system for AI. ACP refers to its clauses and to the control groups of Annex A, not to individual controls. As ACP assesses only the security of AI use, it does not cover any group in full.

| ISO/IEC 42001 | Topic | ACP controls | Coverage |
| ------------- | ----- | ------------ | -------- |
| Cl. 4–10 | AI management system | 11.2, 11.6 | Partial – AI risk assessment, management review and continual improvement; the AI management system as a whole is not assessed |
| A.2 | Policies related to AI | 11.3 | Partial – rules for the use of AI with a focus on security; a comprehensive AI policy is not required |
| A.3 | Internal organization | 11.1 | Partial – owners of AI systems; a process for reporting concerns about AI systems is not required |
| A.4 | Resources for AI systems | 11.1 | Partial – inventory of AI systems; detailed documentation of data, tools, computing and human resources is not required |
| A.5 | Assessing impacts of AI systems | 11.2 | Partial – AI security risks are assessed; impacts on individuals, groups and society are not assessed |
| A.6 | AI system life cycle | 11.4 | Partial – monitoring of AI systems in operation; development, verification and technical documentation of AI systems are not assessed |
| A.7 | Data for AI systems | – | Not covered – relevant for organizations that develop or train AI systems |
| A.8 | Information for interested parties of AI systems | 11.5 | Partial – AI security incidents are investigated; information for users and other interested parties is not required |
| A.9 | Use of AI systems | 11.3, 11.7, 11.9 | Partial – rules for the use of AI, limited rights of AI agents and human review of results; objectives for responsible use beyond security are not assessed |
| A.10 | Third-party and customer relationships | 11.8 | Partial – AI providers are assessed before use; responsibilities towards customers of the organization's own AI systems are not assessed |

## OWASP GenAI LLM Top 10 2026

The 2026 edition replaces the OWASP Top 10 for LLM Applications 2025. The order of the risks changed, and System Prompt Leakage was extended to Hidden Context Exposure.

| OWASP | Risk | ACP controls | Coverage |
| ----- | ---- | ------------ | -------- |
| LLM01 | Prompt Injection | 11.2, 11.7 | Partial – considered in the risk assessment and limited by restricted rights of AI agents; technical tests are required only for own AI applications (11.2) |
| LLM02 | Sensitive Information Disclosure | 3.2, 11.3, 11.8 | Covered – rules on data entered into AI tools, access rights reviewed before AI assistants are introduced, data use by the provider |
| LLM03 | Excessive Agency | 11.7 | Covered |
| LLM04 | Supply Chain | 11.8 | Partial – AI providers and the sources of locally operated models are assessed; models and datasets are not analyzed technically |
| LLM05 | Data and Model Poisoning | 11.2 | Not covered beyond the risk assessment – relevant for organizations that train or fine-tune models |
| LLM06 | Unbounded Consumption | 11.4 | Partial – usage and cost limits |
| LLM07 | Misinformation | 11.9 | Covered |
| LLM08 | Hidden Context Exposure | 11.2 | Partial – only for own AI applications |
| LLM09 | Vector and Embedding Weaknesses | 11.2, 11.3 | Partial – access rights to data used by AI assistants; technical security of retrieval systems is not assessed |
| LLM10 | Improper Output Handling | 11.2, 11.9 | Partial – human review of AI results, including AI-generated program code; technical output validation only for own AI applications |

## OWASP Top 10 for Agentic Applications 2026

| OWASP | Risk | ACP controls | Coverage |
| ----- | ---- | ------------ | -------- |
| ASI01 | Agent Goal Hijack | 11.2, 11.7 | Partial – manipulation through processed content is considered in the risk assessment; its impact is limited by restricted rights and human approval |
| ASI02 | Tool Misuse and Exploitation | 11.7 | Covered |
| ASI03 | Identity and Privilege Abuse | 11.7, 4.4 | Covered – own accounts with task-specific rights for AI agents |
| ASI04 | Agentic Supply Chain Vulnerabilities | 11.7, 11.8 | Partial – approved connectors and assessed providers; components of agents are not analyzed technically |
| ASI05 | Unexpected Code Execution | 11.7, 11.9 | Partial – limited rights and review of AI-generated code; isolated execution environments are not required |
| ASI06 | Memory and Context Poisoning | 11.2 | Not covered beyond the risk assessment |
| ASI07 | Insecure Inter-Agent Communication | – | Not covered – relevant for organizations that develop systems with several cooperating agents |
| ASI08 | Cascading Failures | 11.7, 11.9 | Partial – human approval of critical actions limits the impact |
| ASI09 | Human-Agent Trust Exploitation | 11.9, 10.5 | Partial – responsibility for results, awareness of AI-supported deception |
| ASI10 | Rogue Agents | 11.4, 11.7 | Partial – monitoring, review of rights and the ability to stop agents |

## ISO/IEC 27090:2026

ISO/IEC 27090 describes security threats to AI systems and how to detect and mitigate them. The following clauses relate directly to ACP controls:

| ISO/IEC 27090 | Topic | ACP controls |
| ------------- | ----- | ------------ |
| Cl. 5.2 | AI governance programme | 11.1, 11.2, 11.6 |
| Cl. 5.3 | Zero trust principles | 11.3, 11.7 |
| Cl. 5.5 | Supply chain management | 11.8 |
| Cl. 5.6, Cl. 5.7 | Threat modelling, red teaming | 11.2 (own AI applications) |
| Cl. 6.9 | Prompt injection | 11.2, 11.7 |
| Cl. 6.10 | Output contains injection attacks | 11.2 (own AI applications), 11.9 |
| Cl. 6.11.2 | Reduce impact by data limitation | 11.3 |
| Cl. 6.11.3.2 | Oversight | 11.7, 11.9 |
| Cl. 6.11.3.3 | Least privilege for AI systems and agents | 11.7 |
| Cl. 7.5 | Logging and monitoring | 11.4 |
| Cl. 7.8 | Throttling model use | 11.4 |
| Annex B.3, B.4 | Supply chain attacks, backdoor attacks | 11.8 (sources of locally operated models; model files are not analyzed technically) |
| Annex B.7 | Model input leak | 3.2, 11.3, 11.8 |

Attacks on models and training data (Cl. 6.2 to 6.8, for example data poisoning, evasion, membership inference and model inversion) are not covered by ACP, see the topics not covered below.

## Further References

* **ISO/IEC 23894:2023** provides guidance on AI risk management based on ISO 31000. It supports 11.1 (inventory of AI development and use, Cl. 6.3.1), 11.2 (AI risk assessment, with a catalog of risk sources in Annex B) and 11.6 (monitoring, review and recording, Cl. 6.6, 6.7). Its broader objectives, such as fairness or environmental impact (Annex A), are outside the scope of ACP.
* **MITRE ATLAS** is a knowledge base of attack techniques against AI systems. It is useful for threat modeling and for testing the organization's own AI applications (11.2). It is not mapped to individual controls because it describes attack techniques, not requirements.
* **BSI AIC4** is a criteria catalog for providers of AI cloud services, building on BSI C5. It is not mapped because it addresses providers; an AIC4 attestation can serve as evidence when assessing an AI provider (11.8).
* **Careful adoption of agentic AI services** is joint guidance from the Australian Cyber Security Centre, CISA, NSA, the Canadian Centre for Cyber Security, NCSC-NZ and NCSC-UK (May 2026, updated December 2026). It describes the risks of AI agents and best practices for organizations that adopt them. It supports 11.1 (a registry of the agents in use), 11.4 (monitoring of agent actions), 11.7 (least privilege, short-lived credentials, human approval limited to high-impact actions, approved tools, the ability to stop agents) and 11.8 (providers of managed AI services). It is not mapped to individual controls because it is guidance, not a set of requirements.

---

# DORA Overview

The Digital Operational Resilience Act (DORA, Regulation (EU) 2022/2554) applies from 17 January 2025 to financial entities in the EU, such as credit institutions, payment institutions, investment firms and insurance undertakings. Certain smaller financial entities apply a simplified ICT risk management framework (Art. 16).

ACP is designed for small and medium-sized organizations. An ACP Certification **does not** establish DORA compliance. This overview shows where ACP touches DORA from two perspectives.

## Perspective of Financial Entities

| DORA | Topic | ACP controls | Coverage |
| ---- | ----- | ------------ | -------- |
| Art. 5 | Governance and organisation: responsibility of the management body, training of its members (Art. 5(4)) | 1.1, 1.3, 1.4, 1.6, 10.5 | Partial – ICT risk tolerance, internal audit plans and the budget for digital operational resilience are not assessed separately |
| Art. 6 | ICT risk management framework | Domain 2, 3.1 | Partial – ACP does not require a formal ICT risk management framework with internal audit |
| Art. 8 | Identification of ICT assets, risks and dependencies | 2.1, 2.3, 5.1, 5.7, 8.1 | Partial – assessed at a basic level |
| Art. 9 | Protection and prevention | Domains 4, 5, 6 and 7, 8.2, 8.3 | Partial – assessed at a basic level |
| Art. 10 | Detection | 7.4, 9.1, 9.2, 9.3 | Partial – assessed at a basic level |
| Art. 11 | Response and recovery, ICT business continuity | 8.7, 8.8, 9.4 | Partial – assessed at a basic level |
| Art. 12 | Backup policies and procedures, restoration and recovery | 3.3, 8.4, 8.5 | Partial – detailed DORA requirements are not assessed |
| Art. 13 | Learning and evolving, security awareness and training (Art. 13(6)) | 9.5, 10.1, 10.5 | Partial – assessed at a basic level |
| Art. 14 | Communication | 8.8 | Partial – crisis communication only |
| Art. 17–19 | ICT-related incident management, classification and reporting of major incidents to authorities | 3.5, 9.4, 9.5, 9.6 | Partial – DORA classification criteria and reporting templates are not assessed |
| Art. 24–25 | Digital operational resilience testing | 8.4, 8.7, 10.3 | Partial – no structured testing program required |
| Art. 26–27 | Advanced testing based on threat-led penetration testing (TLPT) | – | Not covered |
| Art. 28 | ICT third-party risk: policy, register of information (Art. 28(3)), exit strategies (Art. 28(8)) | 2.6 | Partial – register of information and exit strategies are not required |
| Art. 29 | ICT concentration risk | – | Not covered |
| Art. 30 | Key contractual provisions | 2.6 | Partial – contract contents are not assessed in detail |
| Art. 45 | Information sharing on cyber threats | – | Not covered |

## Perspective of ICT Third-Party Service Providers

Many small and medium-sized organizations are affected by DORA indirectly, as ICT service providers to financial entities. Their customers must include certain provisions in the contract (Art. 30). The ACP questionnaire contains guiding questions on these obligations; they apply only if the organization has customers in the financial sector.

| DORA | What the provider must typically be able to do | ACP |
| ---- | ---------------------------------------------- | --- |
| Art. 30(2)(a) | Describe all services and the conditions for subcontracting | 2.6 |
| Art. 30(2)(b) | Name the locations of service provision and data processing and notify changes in advance | 2.6 |
| Art. 30(2)(d) | Return data in an easily accessible format, also at the end of the contract | 2.6 |
| Art. 30(2)(f) | Assist the customer in ICT incidents related to the service | 9.6 |
| Art. 30(2)(i) | Participate in the customer's security awareness programs and training where agreed | – |
| Art. 30(3)(c) | Implement and test business contingency plans (for critical or important functions) | 8.7 |
| Art. 30(3)(d) | Participate in the customer's threat-led penetration testing | 10.3 |
| Art. 30(3)(e) | Grant access, inspection and audit rights | 2.6 |
| Art. 30(3)(f) | Support exit strategies with an adequate transition period | 2.6 |

Points (c) to (f) of Art. 30(3) apply to services supporting critical or important functions of the financial entity.

---

# Topics Not Covered by ACP

Organizations that must comply with NIS2 or seek ISO/IEC 27001 certification should address the following topics in addition to the ACP controls:

| Topic | NIS2 | ISO/IEC 27001:2022 | NIST CSF 2.0 |
| ----- | ---- | ------------------ | ------------ |
| Detailed secure development requirements (e.g., application security requirements, secure coding, security testing, outsourced development) | Art. 21(2)(e) | A.8.26 – A.8.31 | PR.PS-06 |
| Disciplinary process for security violations | – | A.6.4 | – |
| Physical and environmental security beyond the protection of servers, network devices and backup media against unauthorized physical access (5.4), the power supply as a single point of failure (8.7) and devices off-premises and secure disposal (6.6), for example security perimeters, monitoring of premises, protection against environmental threats, storage media and cabling | – | A.7.1, A.7.4 – A.7.7, A.7.10, A.7.12 – A.7.13 | DE.CM-02 |
| Compliance with legal, regulatory and contractual requirements, privacy (ACP only asks whether the applicable requirements are known, see 1.1) | – | A.5.32 – A.5.34 | – |
| Threat intelligence | – | A.5.7 | ID.RA-02 |
| Management system scope and documented information | – | Cl. 4.3, 7.5 | – |
| Further Annex A controls that are not referenced in the domain tables: management responsibilities, contact with special interest groups, documented operating procedures, access to source code, capacity management, data masking, data leakage prevention, installation of software on operational systems, test information, protection of information systems during audit testing | – | A.5.4, A.5.6, A.5.37, A.8.4, A.8.6, A.8.11, A.8.12, A.8.19, A.8.33, A.8.34 | PR.IR-04 |

The EU Cyber Resilience Act (Regulation (EU) 2024/2847) applies to manufacturers of products with digital elements placed on the EU market. ACP addresses only its reporting obligations (9.6) and its vulnerability handling requirements (10.3). The essential cybersecurity requirements for products, the conformity assessment and the technical documentation are not covered.

The NIST AI RMF and ISO/IEC 42001 additionally address trustworthiness characteristics beyond security, such as fairness, privacy, transparency and explainability (MEASURE 2), impacts on individuals and society (MAP 5, ISO/IEC 42001 A.5) and the data used to develop and train AI systems (ISO/IEC 42001 A.7). ACP Domain 11 focuses on the security of AI systems and does not cover these aspects.

ACP also does not assess attacks on AI models and training data and their technical countermeasures (ISO/IEC 27090, clauses 6.2 to 6.8), for example data and model poisoning, evasion attacks, membership inference, model inversion and model exfiltration. These topics are relevant for organizations that train or fine-tune their own models.

---

# Note for Switzerland

NIS2 does not apply directly in Switzerland. Operators of critical infrastructure in Switzerland are subject to the reporting obligation for cyberattacks under the Swiss Information Security Act (ISG), which requires reports to the Federal Office for Cybersecurity (BACS) within 24 hours of discovery. Smaller firms are exempt under certain conditions. Control 9.6 asks whether this reporting obligation is known. Swiss organizations that provide services in the EU may fall under national NIS2 laws of EU member states.

The ICT minimum standard of the Swiss Confederation (IKT-Minimalstandard), developed by the Federal Office for National Economic Supply (FONES) and maintained by the Federal Office for Cybersecurity (BACS) since March 2024, is based on the NIST Cybersecurity Framework. Its 2023 edition follows the structure of NIST CSF 1.1 with the functions Identify, Protect, Detect, Respond and Recover. NIST CSF 2.0 keeps these functions and adds Govern. The NIST CSF 2.0 mapping and coverage overview in this document can therefore serve as orientation for organizations that apply the ICT minimum standard. Individual subcategory IDs differ between CSF 1.1 and CSF 2.0, so a detailed comparison should be based on the current edition of the ICT minimum standard. For the electricity sector (since 1 July 2024) and the gas sector (since 1 July 2025), the sector-specific ICT minimum standard is mandatory. An ACP assessment does not replace it.

In December 2026, the Federal Office for Cybersecurity (BACS) published two methods for organizations of any size and sector: the Cybersecurity and Resilience Method (Cybersicherheits- und Resilienzmethode, CSRM, version 1.0) and the Cyber Resilience Assessment (Cyberresilienz-Assessment, CyRA). CSRM starts from the business-critical processes and their dependencies on IT and OT, determines their protection needs and specifies baseline requirements or, for elevated protection needs, a dedicated security design. CyRA is a self-assessment of the prerequisites for cyber resilience; where comparative data is available, it compares the results with the aggregated results of organizations in the same area of activity. CSRM is a recommendation of BACS; according to BACS, it is not designed as a basis for audits or certification. ACP can be used alongside both methods: it assesses the implementation of concrete controls with evidence and can lead to an independent assessment and certification. This document does not map ACP to the CSRM baseline requirements.

DORA does not apply in Switzerland. For banks, FINMA Circular 2023/1 "Operational risks and resilience – banks", in force since 1 January 2024, contains comparable requirements on ICT risks and operational resilience. Swiss ICT service providers with customers in the EU financial sector may be affected by DORA through their contracts.

---

# Reference Index

NIS2 titles are given in short form. ISO/IEC 27001 clauses and controls are listed with their numbers and titles; the text of the standard is not reproduced. NIST CSF 2.0 titles are quoted verbatim from NIST CSWP 29. NIST AI RMF titles are abbreviated; see NIST AI 100-1 for the full wording. ISO/IEC 42001 is referenced at the level of its clauses and Annex A control groups.

## NIS2 – Directive (EU) 2022/2555

| Reference | Title |
| --------- | ----- |
| Art. 20(1) | Management bodies approve the cybersecurity risk-management measures and oversee their implementation |
| Art. 20(2) | Members of management bodies are required to follow training |
| Art. 21(1) | Appropriate and proportionate technical, operational and organisational measures |
| Art. 21(2)(a) | Policies on risk analysis and information system security |
| Art. 21(2)(b) | Incident handling |
| Art. 21(2)(c) | Business continuity, such as backup management and disaster recovery, and crisis management |
| Art. 21(2)(d) | Supply chain security |
| Art. 21(2)(e) | Security in network and information systems acquisition, development and maintenance, including vulnerability handling and disclosure |
| Art. 21(2)(f) | Policies and procedures to assess the effectiveness of cybersecurity risk-management measures |
| Art. 21(2)(g) | Basic cyber hygiene practices and cybersecurity training |
| Art. 21(2)(h) | Policies and procedures regarding the use of cryptography and, where appropriate, encryption |
| Art. 21(2)(i) | Human resources security, access control policies and asset management |
| Art. 21(2)(j) | Multi-factor or continuous authentication, secured voice, video and text communications and secured emergency communication systems |
| Art. 21(3) | Supply chain measures take into account the vulnerabilities of each direct supplier and service provider and their cybersecurity practices, including secure development procedures |
| Art. 23 | Reporting obligations |

## ISO/IEC 27001:2022 – Clauses

| Reference | Title |
| --------- | ----- |
| Cl. 4.3 | Determining the scope of the information security management system |
| Cl. 5.1 | Leadership and commitment |
| Cl. 5.2 | Policy |
| Cl. 5.3 | Organizational roles, responsibilities and authorities |
| Cl. 6.1.2 | Information security risk assessment |
| Cl. 6.1.3 | Information security risk treatment |
| Cl. 6.2 | Information security objectives and planning to achieve them |
| Cl. 7.2 | Competence |
| Cl. 7.3 | Awareness |
| Cl. 7.4 | Communication |
| Cl. 7.5 | Documented information |
| Cl. 8.1 | Operational planning and control |
| Cl. 8.2 | Information security risk assessment |
| Cl. 8.3 | Information security risk treatment |
| Cl. 9.1 | Monitoring, measurement, analysis and evaluation |
| Cl. 9.2 | Internal audit |
| Cl. 9.3 | Management review |
| Cl. 10.1 | Continual improvement |
| Cl. 10.2 | Nonconformity and corrective action |

## ISO/IEC 27001:2022 – Annex A

| Reference | Title |
| --------- | ----- |
| A.5.1 | Policies for information security |
| A.5.2 | Information security roles and responsibilities |
| A.5.3 | Segregation of duties |
| A.5.4 | Management responsibilities |
| A.5.5 | Contact with authorities |
| A.5.6 | Contact with special interest groups |
| A.5.7 | Threat intelligence |
| A.5.8 | Information security in project management |
| A.5.9 | Inventory of information and other associated assets |
| A.5.10 | Acceptable use of information and other associated assets |
| A.5.11 | Return of assets |
| A.5.12 | Classification of information |
| A.5.13 | Labelling of information |
| A.5.14 | Information transfer |
| A.5.15 | Access control |
| A.5.16 | Identity management |
| A.5.17 | Authentication information |
| A.5.18 | Access rights |
| A.5.19 | Information security in supplier relationships |
| A.5.20 | Addressing information security within supplier agreements |
| A.5.21 | Managing information security in the ICT supply chain |
| A.5.22 | Monitoring, review and change management of supplier services |
| A.5.23 | Information security for use of cloud services |
| A.5.24 | Information security incident management planning and preparation |
| A.5.25 | Assessment and decision on information security events |
| A.5.26 | Response to information security incidents |
| A.5.27 | Learning from information security incidents |
| A.5.28 | Collection of evidence |
| A.5.29 | Information security during disruption |
| A.5.30 | ICT readiness for business continuity |
| A.5.31 | Legal, statutory, regulatory and contractual requirements |
| A.5.32 – A.5.34 | Intellectual property rights; protection of records; privacy and protection of PII |
| A.5.35 | Independent review of information security |
| A.5.36 | Compliance with policies, rules and standards for information security |
| A.5.37 | Documented operating procedures |
| A.6.1 | Screening |
| A.6.2 | Terms and conditions of employment |
| A.6.3 | Information security awareness, education and training |
| A.6.4 | Disciplinary process |
| A.6.5 | Responsibilities after termination or change of employment |
| A.6.6 | Confidentiality or non-disclosure agreements |
| A.6.7 | Remote working |
| A.6.8 | Information security event reporting |
| A.7.1 | Physical security perimeters |
| A.7.2 | Physical entry |
| A.7.3 | Securing offices, rooms and facilities |
| A.7.4 – A.7.7 | Physical security monitoring; protecting against physical and environmental threats; working in secure areas; clear desk and clear screen |
| A.7.8 | Equipment siting and protection |
| A.7.9 | Security of assets off-premises |
| A.7.10 | Storage media |
| A.7.11 | Supporting utilities |
| A.7.12 – A.7.13 | Cabling security; equipment maintenance |
| A.7.14 | Secure disposal or re-use of equipment |
| A.8.1 | User end point devices |
| A.8.2 | Privileged access rights |
| A.8.3 | Information access restriction |
| A.8.4 | Access to source code |
| A.8.5 | Secure authentication |
| A.8.6 | Capacity management |
| A.8.7 | Protection against malware |
| A.8.8 | Management of technical vulnerabilities |
| A.8.9 | Configuration management |
| A.8.10 | Information deletion |
| A.8.11 | Data masking |
| A.8.12 | Data leakage prevention |
| A.8.13 | Information backup |
| A.8.14 | Redundancy of information processing facilities |
| A.8.15 | Logging |
| A.8.16 | Monitoring activities |
| A.8.17 | Clock synchronization |
| A.8.18 | Use of privileged utility programs |
| A.8.19 | Installation of software on operational systems |
| A.8.20 | Networks security |
| A.8.21 | Security of network services |
| A.8.22 | Segregation of networks |
| A.8.23 | Web filtering |
| A.8.24 | Use of cryptography |
| A.8.25 | Secure development life cycle |
| A.8.26 – A.8.31 | Further secure development controls |
| A.8.32 | Change management |
| A.8.33 | Test information |
| A.8.34 | Protection of information systems during audit testing |

## NIST CSF 2.0

| Reference | Title |
| --------- | ----- |
| GV.OC-01 | The organizational mission is understood and informs cybersecurity risk management |
| GV.OC-02 | Internal and external stakeholders are understood, and their needs and expectations regarding cybersecurity risk management are understood and considered |
| GV.OC-03 | Legal, regulatory, and contractual requirements regarding cybersecurity — including privacy and civil liberties obligations — are understood and managed |
| GV.OC-04 | Critical objectives, capabilities, and services that external stakeholders depend on or expect from the organization are understood and communicated |
| GV.OC-05 | Outcomes, capabilities, and services that the organization depends on are understood and communicated |
| GV.RM-01 | Risk management objectives are established and agreed to by organizational stakeholders |
| GV.RM-02 | Risk appetite and risk tolerance statements are established, communicated, and maintained |
| GV.RM-03 | Cybersecurity risk management activities and outcomes are included in enterprise risk management processes |
| GV.RM-06 | A standardized method for calculating, documenting, categorizing, and prioritizing cybersecurity risks is established and communicated |
| GV.RM-07 | Strategic opportunities (i.e., positive risks) are characterized and are included in organizational cybersecurity risk discussions |
| GV.RR-01 | Organizational leadership is responsible and accountable for cybersecurity risk and fosters a culture that is risk-aware, ethical, and continually improving |
| GV.RR-02 | Roles, responsibilities, and authorities related to cybersecurity risk management are established, communicated, understood, and enforced |
| GV.RR-03 | Adequate resources are allocated commensurate with the cybersecurity risk strategy, roles, responsibilities, and policies |
| GV.RR-04 | Cybersecurity is included in human resources practices |
| GV.PO-01 | Policy for managing cybersecurity risks is established based on organizational context, cybersecurity strategy, and priorities and is communicated and enforced |
| GV.PO-02 | Policy for managing cybersecurity risks is reviewed, updated, communicated, and enforced to reflect changes in requirements, threats, technology, and organizational mission |
| GV.OV-01 | Cybersecurity risk management strategy outcomes are reviewed to inform and adjust strategy and direction |
| GV.OV-02 | The cybersecurity risk management strategy is reviewed and adjusted to ensure coverage of organizational requirements and risks |
| GV.OV-03 | Organizational cybersecurity risk management performance is evaluated and reviewed for adjustments needed |
| GV.SC-01 | A cybersecurity supply chain risk management program, strategy, objectives, policies, and processes are established and agreed to by organizational stakeholders |
| GV.SC-02 | Cybersecurity roles and responsibilities for suppliers, customers, and partners are established, communicated, and coordinated internally and externally |
| GV.SC-04 | Suppliers are known and prioritized by criticality |
| GV.SC-05 | Requirements to address cybersecurity risks in supply chains are established, prioritized, and integrated into contracts and other types of agreements with suppliers and other relevant third parties |
| GV.SC-07 | The risks posed by a supplier, their products and services, and other third parties are understood, recorded, prioritized, assessed, responded to, and monitored over the course of the relationship |
| GV.SC-08 | Relevant suppliers and other third parties are included in incident planning, response, and recovery activities |
| GV.SC-10 | Cybersecurity supply chain risk management plans include provisions for activities that occur after the conclusion of a partnership or service agreement |
| ID.AM-01 | Inventories of hardware managed by the organization are maintained |
| ID.AM-02 | Inventories of software, services, and systems managed by the organization are maintained |
| ID.AM-03 | Representations of the organization’s authorized network communication and internal and external network data flows are maintained |
| ID.AM-04 | Inventories of services provided by suppliers are maintained |
| ID.AM-05 | Assets are prioritized based on classification, criticality, resources, and impact on the mission |
| ID.AM-07 | Inventories of data and corresponding metadata for designated data types are maintained |
| ID.AM-08 | Systems, hardware, software, services, and data are managed throughout their life cycles |
| ID.RA-01 | Vulnerabilities in assets are identified, validated, and recorded |
| ID.RA-02 | Cyber threat intelligence is received from information sharing forums and sources |
| ID.RA-03 | Internal and external threats to the organization are identified and recorded |
| ID.RA-04 | Potential impacts and likelihoods of threats exploiting vulnerabilities are identified and recorded |
| ID.RA-05 | Threats, vulnerabilities, likelihoods, and impacts are used to understand inherent risk and inform risk response prioritization |
| ID.RA-06 | Risk responses are chosen, prioritized, planned, tracked, and communicated |
| ID.RA-07 | Changes and exceptions are managed, assessed for risk impact, recorded, and tracked |
| ID.RA-08 | Processes for receiving, analyzing, and responding to vulnerability disclosures are established |
| ID.IM-01 | Improvements are identified from evaluations |
| ID.IM-02 | Improvements are identified from security tests and exercises, including those done in coordination with suppliers and relevant third parties |
| ID.IM-03 | Improvements are identified from execution of operational processes, procedures, and activities |
| ID.IM-04 | Incident response plans and other cybersecurity plans that affect operations are established, communicated, maintained, and improved |
| PR.AA-01 | Identities and credentials for authorized users, services, and hardware are managed by the organization |
| PR.AA-02 | Identities are proofed and bound to credentials based on the context of interactions |
| PR.AA-03 | Users, services, and hardware are authenticated |
| PR.AA-04 | Identity assertions are protected, conveyed, and verified |
| PR.AA-05 | Access permissions, entitlements, and authorizations are defined in a policy, managed, enforced, and reviewed, and incorporate the principles of least privilege and separation of duties |
| PR.AA-06 | Physical access to assets is managed, monitored, and enforced commensurate with risk |
| PR.AT-01 | Personnel are provided with awareness and training so that they possess the knowledge and skills to perform general tasks with cybersecurity risks in mind |
| PR.AT-02 | Individuals in specialized roles are provided with awareness and training so that they possess the knowledge and skills to perform relevant tasks with cybersecurity risks in mind |
| PR.DS-01 | The confidentiality, integrity, and availability of data-at-rest are protected |
| PR.DS-02 | The confidentiality, integrity, and availability of data-in-transit are protected |
| PR.DS-10 | The confidentiality, integrity, and availability of data-in-use are protected |
| PR.DS-11 | Backups of data are created, protected, maintained, and tested |
| PR.PS-01 | Configuration management practices are established and applied |
| PR.PS-02 | Software is maintained, replaced, and removed commensurate with risk |
| PR.PS-03 | Hardware is maintained, replaced, and removed commensurate with risk |
| PR.PS-04 | Log records are generated and made available for continuous monitoring |
| PR.PS-05 | Installation and execution of unauthorized software are prevented |
| PR.PS-06 | Secure software development practices are integrated, and their performance is monitored throughout the software development life cycle |
| PR.IR-01 | Networks and environments are protected from unauthorized logical access and usage |
| PR.IR-03 | Mechanisms are implemented to achieve resilience requirements in normal and adverse situations |
| PR.IR-04 | Adequate resource capacity to ensure availability is maintained |
| DE.CM-01 | Networks and network services are monitored to find potentially adverse events |
| DE.CM-02 | The physical environment is monitored to find potentially adverse events |
| DE.CM-03 | Personnel activity and technology usage are monitored to find potentially adverse events |
| DE.CM-06 | External service provider activities and services are monitored to find potentially adverse events |
| DE.CM-09 | Computing hardware and software, runtime environments, and their data are monitored to find potentially adverse events |
| DE.AE-02 | Potentially adverse events are analyzed to better understand associated activities |
| DE.AE-03 | Information is correlated from multiple sources |
| DE.AE-06 | Information on adverse events is provided to authorized staff and tools |
| DE.AE-07 | Cyber threat intelligence and other contextual information are integrated into the analysis |
| DE.AE-08 | Incidents are declared when adverse events meet the defined incident criteria |
| RS.MA-01 | The incident response plan is executed in coordination with relevant third parties once an incident is declared |
| RS.MA-02 | Incident reports are triaged and validated |
| RS.MA-03 | Incidents are categorized and prioritized |
| RS.MA-04 | Incidents are escalated or elevated as needed |
| RS.MA-05 | The criteria for initiating incident recovery are applied |
| RS.AN-03 | Analysis is performed to establish what has taken place during an incident and the root cause of the incident |
| RS.AN-07 | Incident data and metadata are collected, and their integrity and provenance are preserved |
| RS.CO-02 | Internal and external stakeholders are notified of incidents |
| RS.CO-03 | Information is shared with designated internal and external stakeholders |
| RS.MI-01 | Incidents are contained |
| RS.MI-02 | Incidents are eradicated |
| RC.RP-01 | The recovery portion of the incident response plan is executed once initiated from the incident response process |
| RC.RP-03 | The integrity of backups and other restoration assets is verified before using them for restoration |
| RC.RP-05 | The integrity of restored assets is verified, systems and services are restored, and normal operating status is confirmed |
| RC.CO-03 | Recovery activities and progress in restoring operational capabilities are communicated to designated internal and external stakeholders |
| RC.CO-04 | Public updates on incident recovery are shared using approved methods and messaging |

## NIST AI RMF 1.0

| Reference | Title |
| --------- | ----- |
| GOVERN 1 | Policies, processes, procedures, and practices related to mapping, measuring, and managing AI risks are in place, transparent, and implemented effectively |
| GOVERN 1.5 | Ongoing monitoring and periodic review of the risk management process and its outcomes are planned |
| GOVERN 1.6 | Mechanisms are in place to inventory AI systems |
| GOVERN 2.1 | Roles, responsibilities and lines of communication related to AI risks are documented and clear |
| GOVERN 2.3 | Executive leadership takes responsibility for decisions about risks associated with AI system development and deployment |
| GOVERN 3.2 | Policies and procedures are in place to define and differentiate roles and responsibilities for human-AI configurations and oversight of AI systems |
| GOVERN 6 | Policies and procedures address AI risks and benefits arising from third-party software and data and other supply chain issues |
| MAP 1 | Context is established and understood |
| MAP 3.5 | Processes for human oversight are defined, assessed, and documented in accordance with organizational policies |
| MAP 4 | Risks and benefits are mapped for all components of the AI system, including third-party software and data |
| MAP 5 | Impacts to individuals, groups, communities, organizations, and society are characterized |
| MEASURE 2 | AI systems are evaluated for trustworthy characteristics |
| MEASURE 2.4 | The functionality and behavior of the AI system and its components are monitored when in production |
| MEASURE 2.7 | AI system security and resilience are evaluated and documented |
| MEASURE 3 | Mechanisms for tracking identified AI risks over time are in place |
| MANAGE 1 | AI risks are prioritized, responded to, and managed |
| MANAGE 3 | AI risks and benefits from third-party entities are managed |
| MANAGE 4.1 | Post-deployment AI system monitoring plans are implemented |
| MANAGE 4.3 | Incidents and errors are communicated to relevant AI actors; processes for tracking, responding to, and recovering from incidents and errors are followed and documented |

## ISO/IEC 42001:2023

| Reference | Title |
| --------- | ----- |
| Cl. 6.1.2 | AI risk assessment |
| Cl. 6.1.4 | AI system impact assessment |
| Cl. 9.3 | Management review |
| Cl. 10.1 | Continual improvement |
| A.2 | Policies related to AI |
| A.3 | Internal organization |
| A.4 | Resources for AI systems |
| A.5 | Assessing impacts of AI systems |
| A.6 | AI system life cycle |
| A.7 | Data for AI systems |
| A.8 | Information for interested parties of AI systems |
| A.9 | Use of AI systems |
| A.10 | Third-party and customer relationships |
