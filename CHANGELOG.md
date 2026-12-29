# Changelog

All notable changes to the **Active Cyber Program (ACP)** framework will be documented in this file.

The purpose of this changelog is to provide transparency regarding updates to the ACP framework, assessment methodology, and certification model.

---

## [2.7.4] - 2026-12-29

Clarification of the titles of controls 4.6 and 6.6: they now state what the scoring guidance already requires. This version also records the changes published on 27 and 28 December 2026 without a version number. Guiding questions and scoring guidance, knock-out controls, scoring rules and certification requirements are unchanged. Assessments lead to the same scores as under version 2.7.3.

### Added
- Partner page (English and German): a second ACP partner is listed

### Changed
- Control 4.6, title in all documents: "User accounts are disabled when employees leave" (previously "User accounts are removed when employees leave"). The scoring guidance requires that accounts are disabled no later than the last working day.
- Control 6.6, title in all documents: "Lost or stolen devices can be remotely locked or wiped" (previously "Lost or stolen devices can be remotely controlled or wiped"). The guiding questions and the scoring guidance refer to locking and wiping.
- Partners are named only on the partner page: the README, FAQ, assessment process and governance no longer name individual partners (English and German)
- Author page (English and German): the ISO 27001 certification is listed as "Certified ISO 27001 Lead Implementer and Lead Auditor"
- README (English and German): for management, ACP shows what has been implemented with the cybersecurity budget and where the next investment is most needed; for IT service providers, ACP is described as "one common framework" instead of "one common standard"
- Trust label: the introduction refers to the variant ACP Certified; the variant ACP Partner does not indicate a certification
- Control mapping: the note on the draft of the NIST SI RMF 2.0 states the comment deadline as a date ("NIST requested comments by 8 February 2027")
- Version references and registry refer to framework version 2.7.4; questionnaire PDFs regenerated

### Fixed
- Example assessment, example certification and registry example: the dates follow the release of the framework version they refer to (assessment on 11 January 2027, certification on 18 January 2027)

---

## [2.7.3] - 2026-12-26

Methodological basis of the assessment process. This version also records the changes published between 19 and 25 December 2026 without a version number. Controls, guiding questions and scoring guidance of the authoritative English version, knock-out controls, scoring rules and certification requirements are unchanged. Assessments lead to the same scores as under version 2.7.2.

### Added
- Assessment process, methodological basis: ACP assessments are guided by the principles of auditing in ISO 19011 and, for information security, by ISO/IEC 27007. A table shows how ACP applies the seven principles. An ACP assessment is not an audit under these standards; the scoring model and maturity levels are ACP's own.
- Assessment process: evidence is checked by sampling, with a focus on the knock-out controls, the critical domains and the most important processes, data and systems. At the end of the assessment, the preliminary results are presented in a closing meeting, in which the organization can correct factual errors; diverging opinions that remain are recorded in the report.
- Assessment report template: sampling, closing meeting (date and participants) and a new section "Limitations and Diverging Opinions"; the conclusion states that the results are based on samples
- Overview and FAQ (English and German): short note on the methodological basis and the closing meeting

### Changed
- Links to the self-assessment web app use its new address www.active-cyber-program.ch (README, FAQ, quick start, self-assessment guide, support page, overview, assessment process and improvement plan template; English and German)
- Author page (English and German): the certifications "Certified ISO 27001 Lead Implementer" and "Certified ISO 27001 Internal Controls Architect (CICA)" are listed
- Support page (English and German): "initial call" ("Erstgespräch") used consistently
- Version references, examples and registry refer to framework version 2.7.3; questionnaire PDFs regenerated

### Fixed
- Glossary (English and German): the example for "Control" matches the title of 4.3 ("Multi-factor authentication is enforced", "Multi-Faktor-Authentifizierung ist erzwungen")
- German questionnaire: guiding question 3 of 4.3 follows the English text more closely ("Beschränken sich die Ausnahmen auf Dienste ohne MFA-Unterstützung, …")

---

## [2.7.2] - 2026-12-19

Clarification of knock-out control 4.3. Its title now states what the guidance has required since 2.7, and the questionnaire states when an exception to the MFA requirement is acceptable. Other controls, the knock-out list, scoring rules and certification requirements are unchanged. In individual cases with exceptions, 4.3 may be scored differently than under version 2.7.1.

### Changed
- Knock-out control 4.3, title in all documents: "Multi-factor authentication is enforced for all logins reachable from the internet and for administrative accounts" (previously "Multi-factor authentication is used for remote access, cloud services and administrative accounts"). The guidance has covered all logins reachable from the internet since 2.7.
- Knock-out control 4.3, questionnaire (English and German), guiding question and guidance for score 2: exceptions only for services without MFA support; they are documented, approved and additionally protected, for example by access only from the company network or a unique, strong password
- Version references, examples and registry refer to framework version 2.7.2; questionnaire PDFs regenerated

---

## [2.7.1] - 2026-12-19

Corrections to the German texts. Controls, guiding questions and scoring guidance of the authoritative English version, knock-out controls, scoring rules and certification requirements are unchanged.

### Fixed
- German questionnaire: grammar in 4.3 and in the introduction to Domain 11 ("einschliesslich" with the dative plural); "stichprobenartig" in 11.9, as in the other controls
- German FAQ: wording of the entry on attacks with AI agents
- Version references, examples and registry refer to framework version 2.7.1; questionnaire PDFs regenerated

---

## [2.7] - 2026-12-19

Response to attacks with AI agents. Since November 2026, BACS, BSI, CISA, NCSC-UK, CERT-EU and ENISA have warned of agentic offensive frameworks: freely available tools with which AI agents exploit known weaknesses largely on their own, at machine speed and at low cost. The guidance of several controls follows their recommendations. Controls, control titles, knock-out controls, scoring rules and certification requirements are unchanged. Because the guidance is stricter, organizations that scored 2 in 3.4, 4.3, 4.6, 5.7 or 9.4 under version 2.6.2 may score lower under version 2.7.

### Changed
- Questionnaire (English and German), stricter guidance:
  - 5.7: critical security updates for internet-facing systems within 24 hours at the latest, as recommended by BACS and CERT-EU (previously "within days"). If this is not possible, access is restricted or the system is disconnected until it is patched. Systems with vulnerabilities that were exploited before the update are checked for compromise.
  - 3.4: patch deadlines also depend on whether a system is reachable from the internet; the example refers to critical vulnerabilities in internet-facing systems within 24 hours
  - 4.3: MFA for all logins of employees and partners that are reachable from the internet, including web portals; at level 3, phishing-resistant MFA also for remote access
  - 4.6: test and supplier accounts that are no longer needed are disabled; at level 3, inactive accounts are detected
  - 9.4: the plan covers very fast automated attacks and defines in advance who may take systems offline, also outside office hours
- Questionnaire (English and German), examples at level 3: outgoing connections from servers limited to approved destinations (7.2), alerts on bursts of automated requests and from decoys such as canary tokens or honeypots (9.2), short-lived, task-specific credentials for AI agents (11.7)
- Version references, examples and registry refer to framework version 2.7; questionnaire PDFs regenerated

### Added
- FAQ (English and German): how ACP helps against attacks with AI agents
- Control mapping, further references on AI security: the joint guidance "Careful adoption of agentic AI services" of the Five Eyes cyber security agencies (May 2026, updated December 2026)

---

## [2.6.2] - 2026-12-13

Clarifications and a page for ACP partners. This version also records the changes published between 11 and 13 December 2026 without a version number. Controls, knock-out controls, scoring rules and certification requirements are unchanged.

### Added
- Page for ACP partners in English and German (`docs/partners.md`, `docs/partners.de.md`): what an ACP partner may and may not do, the list of current partners, how to verify the ACP Partner label and how to become a partner. The list of partners has moved there from `docs/governance.md`.
- Governance: partners may offer services based on ACP, such as guided self-assessments, improvement plans and support with implementation. These services count as consulting under the 24-month cooling-off period.
- FAQ (English and German): how ACP relates to the BACS methods CSRM and CyRA

### Changed
- Questionnaire (English and German):
  - 11.2 refers to the OWASP GenAI LLM Top 10 2026 and, for AI agents, to the OWASP Top 10 for Agentic Applications 2026
  - 7.5: the guiding question on wireless encryption gives "WPA2 or WPA3" as the example instead of "WPA2/WPA3 Enterprise"
  - 5.4: the level 2 guidance also covers physical protection of servers, network devices and backup media
  - German version: "Scope" replaced by "Umfang", "Entscheidungen" by "Entscheide" (including the German title of 11.9)
- Partner terminology: "ACP partner" for organizations with a partner agreement, "authorized" only for assessors (governance, assessment process, FAQ, assessment agreement template)
- README (English and German): short note on the first ACP partner with a link to the partner page
- Certification rules: assessments are performed by authorized assessors; certification decisions are made by Wechsler Information Solution
- Trademark and trust label rules: the usage lists are unified, the partner label refers to the partner page, and within a partner organization only its authorized assessors may perform official ACP assessments
- Control mapping: note on the NIST draft "SI RMF 2.0" (revision of the AI RMF, comments until 8 February 2027); ACP refers to AI RMF 1.0 until the final version is published. Wording on MITRE ATLAS and on the BACS CyRA corrected.
- Scoring model: the description of 4.3 in the knock-out table matches the control title; wording on consistency of assessments toned down
- Wording: "initial call" ("Erstgespräch") used consistently in the FAQ, support and author pages; links instead of code paths in the overview; registry example scope
- Version references, examples and registry refer to framework version 2.6.2; questionnaire PDFs regenerated

---

## [2.6.1] - 2026-12-11

New design of the ACP Trust Label and a template for the ACP Partner label. Controls, guiding questions, scoring and certification requirements are unchanged.

### Added
- Template for the ACP Partner label (`assets/acp-partner-label.svg`) with the partner name, the partner-since date and a reference to the list of ACP partners. It shows two linked rings instead of a check, because the label does not indicate that the partner is ACP certified.
- Trust Label: required fields of the ACP Partner label and a minimum display width of 360 pixels for both labels
- Trademark and certification usage: the partner name and the partner-since date are the only permitted changes to the ACP Partner label

### Changed
- ACP Trust Label (`assets/acp-trust-label.svg`) redesigned in the style of the ACP logo: a pulse line leads into the shield and becomes the check. Certificate ID, valid-until date and the reference to the ACP Certification Registry are unchanged.
- README (English and German): the assets folder contains the trust and partner labels
- Version references, examples and registry refer to framework version 2.6.1; questionnaire PDFs regenerated

---

## [2.6] - 2026-12-11

The first authorized ACP partner. Controls, guiding questions, scoring and certification requirements are unchanged.

### Added
- Governance: list of the current authorized ACP partners. The first partner is crOSS Technologies UG (haftungsbeschränkt), Hüttlingen, Germany. Its assessors can perform official assessments once they have been authorized; until then, all assessments are performed by Wechsler Information Solution.
- Trademark and certification usage: rules for the designation "ACP Partner" and the ACP Partner label
- README (English and German), FAQ (English and German) and assessment process: the first ACP partner

### Changed
- Governance, impartiality: operating IT systems or security controls for an organization, for example as its IT service provider, counts as consulting for the 24-month rule. An authorized partner therefore cannot assess organizations whose IT it operates. The FAQ for IT service providers (English and German) says so.
- Trust Label: the ACP Partner label describes an organization with a partner agreement that may perform ACP assessments with its authorized assessors
- Trademark and certification usage: the ACP Trust Label for certified organizations is the variant "ACP Certified"
- Version references, examples and registry refer to framework version 2.6; questionnaire PDFs regenerated

---

## [2.5.3] - 2026-12-06

Corrections of titles and spelling. Controls, guiding questions, scoring and certification requirements are unchanged.

### Fixed
- Control mapping, reference index: the title of ISO/IEC 27001:2022 control A.8.1 is "User end point devices"
- Control mapping: American English spelling "catalog" in ACP's own text
- English glossary, Cyber Resilience Act: grammar of the sentence on the reporting obligations

### Changed
- Version references, examples and registry refer to framework version 2.5.3; questionnaire PDFs regenerated

---

## [2.5.2] - 2026-12-06

Additions after a complete review of the repository. Controls, guiding questions, scoring and certification requirements are unchanged.

### Added
- Control mapping, note for Switzerland: the Cybersecurity and Resilience Method (CSRM 1.0) and the Cyber Resilience Assessment (CyRA) published by the Federal Office for Cybersecurity (BACS) in December 2026, and how ACP relates to them

### Changed
- Self-assessment guide (English and German), step 2: management and, if IT operations are outsourced, the IT service provider are named as typical participants; accountability remains with management
- Version references, examples and registry refer to framework version 2.5.2; questionnaire PDFs regenerated

---

## [2.5.1] - 2026-12-04

Corrections after a sentence-by-sentence review. Controls, guiding questions, scoring and certification requirements are unchanged.

### Fixed
- German author page: grammar in the sentence on the separation of consulting and certification
- Governance, continuity: the registry is then no longer updated; the valid-until date of each entry shows whether a certificate is still valid
- Overview: the target group is "small and medium-sized organizations", which includes smaller public sector organizations such as municipalities
- FAQ (English and German), very small organizations: the certification requirements are stated completely, including evidence; "a score of 1 is normal" replaced by "a low score is common"
- Glossary: the entry on risk appetite can no longer be misread; the business impact analysis is about the consequences of a disruption, not only its cost (English and German)

### Changed
- Wording: remaining statements that a document "ensures" a result replaced by more precise wording (principles, assessment process, governance, self-assessment guide in English and German)
- American English spelling in ACP's own text: "fulfillment" (questionnaire 1.3, control mapping) and "program" (DORA overview); quoted titles of DORA, NIS2 and ISO keep their original spelling
- German README: the trademark policy is consistently called "Richtlinie zur Nutzung von Marke und Zertifizierung"
- Version references, examples and registry refer to framework version 2.5.1; questionnaire PDFs regenerated

---

## [2.5] - 2026-12-04

### Added
- Principles, overview and README (English and German): ACP's core conviction "Cybersecurity starts with management, not with the IT team or the IT service provider. Tasks can be delegated. Accountability cannot." Principle 1 explains what this means in practice: decisions that only management can make, clear assignment of tasks and oversight of delegated tasks. The questionnaire instructions and the scoring model use the same wording for outsourced IT
- Governance: section on continuity, stating openly what happens to certificates, the registry and the framework if Wechsler Information Solution can no longer operate the certification program
- FAQ (English and German): who is accountable if IT is outsourced, and whether ACP is suitable for very small organizations
- Glossary (English and German): business impact analysis, emergency access, risk appetite and single point of failure
- Questionnaire (English and German): field for the assessment scope in the assessment information

### Changed
- Questionnaire (English and German): new guiding questions. 1.3: management knows which security tasks are delegated to the IT team or the IT service provider and how it oversees their fulfillment. 5.4: servers, network devices and backup media are protected against unauthorized physical access. 8.7: single points of failure of the critical systems are known (e.g., internet connection, firewall, server, power supply), and it is clear how quickly a replacement is available. The evidence hints are extended accordingly. Score levels and scoring rules are unchanged; because the weakest essential aspect determines the score, assessments of these controls can become somewhat stricter. Questionnaire PDFs regenerated
- Control mapping: 1.3 additionally mapped to NIST CSF GV.SC-02, 5.4 to ISO/IEC 27001 A.7.2, A.7.3 and A.7.8 and to NIST CSF PR.AA-06, and 8.7 to ISO/IEC 27001 A.7.11. The mapping now references 74 of 106 NIST CSF 2.0 subcategories. Topics not covered: the row on physical and environmental security lists only what ACP does not assess. Reference index: the Annex A controls A.7 are listed individually and A.8.25 separately
- Control mapping: the NIS2 note names the implementation laws in Germany (NIS-2-Umsetzungsgesetz) and Austria (NISG 2026); the note for Switzerland states that the sector-specific ICT minimum standards are mandatory for electricity and gas and that ACP does not replace them; the status of the NIST AI RMF revision was checked in December 2026
- Certificate template and example certification: the overall score and the maturity level are no longer shown on the certificate. The certificate confirms that the requirements are met; scores and the maturity level are documented in the assessment report. Certification rules and trust label updated accordingly
- FAQ and support page (English and German): hourly rate and link to the indicative prices on the support and prices page instead of "prices on request"
- Overview and certification rules: the target group is stated consistently as mainly small and medium-sized organizations; the framework diagram is included in the overview
- Evidence examples in the control domains and the evidence requirements extended for 1.2, 1.3, 2.3, 5.4, 8.7, 9.6 and 10.6
- Examples and registry refer to framework version 2.5; the dates of the example assessment and certification are after the release of version 2.5
- Wording: "ensures" replaced where a document cannot guarantee the result (overview, scoring model); "unless otherwise stated" removed from the validity of certifications (trademark); German FAQ, support page and author page use "Assessment durchführen" instead of "assessieren"; the self-assessment guide uses standard lists

### Fixed
- Overview: the overall score is the average of the domain scores, not of the control scores

---

## [2.4] - 2026-11-28

### Added
- Support page (English and German): what Wechsler Information Solution offers, that ACP can be used without support, which services count as consulting and what the 24-month cooling-off period means while all assessments are performed by one person. Linked from both READMEs, the FAQ (English and German) and the self-assessment guide (English and German)
- German version of the author page (`docs/author.de.md`), linked from the German README, the German FAQ and the German support page
- Quick start (English and German, `docs/quick-start.md`): ACP in three steps and which document is needed when. Linked from a new "Start Here" section at the top of both READMEs and from the document tables

### Changed
- Author page restructured: short introduction, why ACP was created, focus areas, role in ACP including the separation of consulting and certification, certifications grouped by topic with the issuer of the framework and standards certifications, and contact
- README (English and German): new "Start Here" section at the top; the former section "How to Get Started" is now "What a Result Proves", with the same content
- Control mapping: ISO/IEC 27001 is now stated as ISO/IEC 27001:2022 including Amendment 1:2024 (climate change in clauses 4.1 and 4.2; clause and control numbers unchanged). New note that NIST is revising the AI RMF 1.0; ACP refers to version 1.0 until a new version is published
- Questionnaire (English and German): new guiding questions on decisions that only management can take. 1.2 asks whether management has determined what is truly worth protecting for the business (most important processes, data and systems), 2.3 whether management has decided how much risk it deliberately accepts and at what point measures are required, and 8.7 whether management has set or confirmed how long critical processes may be unavailable at most and how much data may be lost in the worst case (RTO/RPO). The evidence examples for 1.2 and 2.3 are extended accordingly. Score levels and scoring rules are unchanged; because the weakest essential aspect determines the score, assessments of these controls can become somewhat stricter
- Control mapping: 1.2 additionally mapped to NIST CSF GV.OC-04 and 2.3 to GV.RM-02. The NIST CSF coverage overview no longer lists risk appetite as not required and instead names GV.RM-03 and GV.RM-07 as not addressed, with their titles added to the reference index
- Questionnaire (English and German): new or extended guiding questions on practical gaps found in a comparison of all guiding questions with the 106 NIST CSF 2.0 subcategories. 1.1: the applicable legal and contractual security requirements are known and considered in the strategy. 2.6: what happens at the end of a contract with a supplier (access removed, data returned or deleted). 3.5: roles of external service providers and the first steps in an incident (disconnect affected devices, lock accounts, preserve evidence before systems are rebuilt). 4.1: identity verification before a password or MFA is reset, also at the IT service provider. 5.1: cloud and SaaS services in use are part of the inventory. 8.7: clean recovery after a cyberattack and an emergency access of the organization's own if the IT service provider cannot be reached. 9.6: who decides whether an event is a security incident and must be reported. No KO control is affected. Score levels and scoring rules are unchanged; assessments of these controls can become somewhat stricter. Questionnaire PDFs regenerated
- Control mapping: references added for the new guiding questions (NIST CSF GV.OC-03, GV.SC-08, GV.SC-10, ID.AM-04, PR.AA-02, DE.AE-08, RS.AN-07, RS.MI-01 and RC.RP-05; ISO/IEC 27001 A.5.25, A.5.26, A.5.28 and A.5.31). The mapping now references 72 of 106 NIST CSF 2.0 subcategories in all 22 categories; the notes in the coverage overview are updated. Topics not covered: the row on legal requirements now covers compliance only, as 1.1 asks whether the applicable requirements are known
- Examples and registry refer to framework version 2.4; the dates of the example assessment and certification are after the release of version 2.4

### Removed
- `docs/methodology.md` and `docs/certification-process.md`, which only referred to `docs/overview.md` and `docs/assessment-process.md`

### Fixed
- Control mapping, note for Switzerland: the Federal Office for Cybersecurity (BACS) has been responsible for the ICT minimum standard since March 2024; it was developed by the Federal Office for National Economic Supply (FONES). The 2023 edition is still current

---

## [2.3] - 2026-11-10

### Added
- Glossary (English and German): API key, Cyber Resilience Act (CRA), ISG, SBOM, service account and web or DNS filtering
- Evidence requirements: rules for handling evidence; passwords, API keys and other secrets are never provided as evidence
- FAQ: new question on appeals against certification decisions
- Control mapping: section on sources and copyright, stating that the text of ISO/IEC standards is not reproduced and naming the source and license (CC BY-SA 4.0) of the OWASP Top 10 lists
- README: section on who benefits from ACP and how much a result can prove, from self-assessment to official assessment
- FAQ: new questions on how IT service providers can show their work with ACP and on whether ACP shows that a cybersecurity budget is well spent
- Control mapping: overviews of Domain 11 by NIST AI RMF function and by ISO/IEC 42001 control group, with the coverage by ACP; the control group A.7 (data for AI systems) is stated as not covered
- Control mapping: topics not covered list the ISO/IEC 27001 Annex A controls that are not referenced in the domain tables (A.5.4, A.5.6, A.5.37, A.8.4, A.8.6, A.8.11, A.8.12, A.8.19, A.8.33, A.8.34), with their titles in the reference index

### Changed
- Control mapping: the OWASP Top 10 for LLM Applications 2025 is replaced by the OWASP GenAI LLM Top 10 2026 (new order of the risks, LLM08 Hidden Context Exposure instead of System Prompt Leakage; Improper Output Handling includes AI-generated program code)
- Control mapping: the ACP controls in the NIS2 coverage overview list all controls that refer to the requirement in the domain tables, as in the NIST CSF overview
- Control mapping: the NIST CSF overview names the RS.MA subcategories that are not assessed separately
- Guiding question 10.5 reworded: all employees receive security awareness training, including new employees when they join
- Examples and registry refer to framework version 2.3
- Governance: the versioning section refers to `VERSION` and the README instead of an example version number
- README (English and German): restructured as a short start page with smaller graphics, the benefits for management, IT managers and IT service providers first, a compact overview of the domains and one table of all documents
- Evidence requirements and control domains: evidence examples for Identity & Access Management include the list of privileged accounts and service accounts and logs of privileged activity
- Maturity levels: Level 5 refers to current threats instead of threat intelligence, which ACP does not assess as a formal program
- Scoring model and certification: additional critical domains are designated in writing before the assessment begins; the assessment agreement and the report template contain a field for them
- Certification and governance: appeals are reviewed again on the basis of the evidence and the organization's arguments; it is stated openly that they are currently reviewed by Tom Wechsler, as no independent person has been designated yet
- Glossary and control mapping: the reporting obligation under the ISG runs from discovery, and smaller firms are exempt under certain conditions
- README, FAQ and self-assessment guide (English and German): the web app can save the progress of a self-assessment as a file on the user's own device and load it again; the file is confidential and not evidence

### Fixed
- Guiding question 11.3: Art. 4 of the EU AI Act, as amended by Regulation (EU) 2026/1744 (in force since 27 July 2026), requires measures to support AI literacy and no longer a specific level of AI literacy
- Assessment agreement: the deletion period for evidence and the retention period run from the final certification decision, so that evidence is not deleted during ACP Certification Pending
- Assessment agreement: the provisions on the certificate, the obligations during the validity period and the governing law continue to apply after termination
- Certification and assessment agreement: rules for the expiry of a certification, consistent with the trust label document and the registry
- Framework diagram: the outdated version number was removed, so that the diagram no longer has to be updated with each version
- Control mapping: the reference index no longer states that ISO/IEC 27001 titles are given in short form, as they are listed with their original titles

---

## [2.2] - 2026-11-03

### Added
- Guiding questions on web and DNS filtering (6.1), the most likely incident cases and external support in a serious incident (9.4), the approval of new cloud services (3.2) and service accounts, technical accounts and API keys (4.4)
- Guiding questions on the reporting obligations (9.6) and the vulnerability handling requirements (10.3) of the EU Cyber Resilience Act for manufacturers of products with digital elements
- Control mapping: ISO/IEC 27001 A.5.8 (2.1), A.6.7 (3.2), A.5.17 (4.4) and A.8.23 (6.1); note on the parts of the EU Cyber Resilience Act that ACP does not cover

### Changed
- Scoring guidance 4.4: score 2 requires that privileged activity is logged and that service accounts and API keys are known and restricted; score 3 requires that privileged activity is reviewed regularly and that accounts and keys no longer needed are removed. The scoring guidance now matches the control title "restricted and monitored"
- Guiding questions extended: risks of new projects, systems or services (2.1), messaging services and working outside the office (3.2), the reporting obligation under the Swiss Information Security Act (ISG) (9.6) and training of new employees when they join (10.5)
- Organization profile in the questionnaire names the EU Cyber Resilience Act among the applicable regulations
- Examples and registry refer to framework version 2.2
- README: the description of the self-assessment web app mentions the reference to NIS2, ISO/IEC 27001, NIST CSF and OWASP
- Assessment report template: fields for the rationale of the certification decision and, if pending, the remediation deadline
- Assessment agreement template: states that the ACP Certification is not accredited
- License: the scripts in `tools/` are not covered by CC BY-ND 4.0; they may be run to build and check the repository, all other rights are reserved
- Control mapping: the reference to ISO/IEC 23894 names the relevant clauses, adds control 11.6 and states that its broader objectives such as fairness or environmental impact are outside the scope of ACP
- FAQ: new question explaining why a score of 2.00 is sufficient for an active cybersecurity program and how ACP assesses the management of the program through its own controls
- Governance: rules for the transition to a new framework version; certificates remain valid until expiry and refer to the version against which they were issued

### Fixed
- Framework overview, FAQ and README: the description of the control mapping includes ISO/IEC 42001, OWASP and ISO/IEC 27090 and no longer states that every control is mapped to every framework (control 11.9 has no NIS2, ISO/IEC 27001 or NIST CSF reference)
- FAQ: the question on ACP Certification Pending no longer suggests that it applies only if the requirements are narrowly missed
- Examples and registry: dates of the example certification are after the release of framework version 2.1; line breaks in the examples are shown correctly on GitHub
- Control domains: the introduction states that Domain 11 contains nine controls and describes the control mapping including ISO/IEC 42001, OWASP and ISO/IEC 27090 without stating that every control is mapped to every framework
- Control domains: the objective of Domain 11 no longer states that ACP protects against adversarial attacks on AI models, which ACP does not cover
- Certification template, example certification and README: the certificate confirms that the requirements for an active cybersecurity program are met instead of stating that cybersecurity is actively managed, which corresponds to score 3
- Example assessment: the improvement areas and the conclusion match the domain scores

---

## [2.1] - 2026-11-02

### Added
- Guiding question on locally operated AI models (11.8): models are obtained only from trusted sources and approved before use
- Guiding question on human approvals (11.7): approvals are limited to really critical actions, so that they are checked carefully and not confirmed out of habit
- Control mapping: ISO/IEC 27090:2026 clause 5.3 (zero trust principles) and Annex B.3, B.4 and B.7 (supply chain and backdoor attacks, model input leak)

### Changed
- Guiding question on AI providers (11.8) also asks how long entered data is stored; scoring guidance and evidence requirements include the sources of locally operated models
- Control mapping: coverage of OWASP LLM03 (Supply Chain) includes the sources of locally operated models

### Fixed
- Control mapping: leftover rows of the former Domain 11 table removed
- Control mapping: physical and environmental security listed as not covered without A.7.9, which is addressed by control 6.6 together with A.7.14

---

## [2.0] - 2026-10-30

### Added
- Control 11.7: AI agents and AI integrations have only the access rights they need, and critical actions require human approval
- Control 11.8: AI services and AI providers are assessed before use (data use for training, storage location, contract, certifications)
- Control 11.9: AI-generated results are reviewed by people before they are used for important decisions, published or put into production
- Guiding questions on AI functions in existing software and AI agents (11.1), manipulation through processed content and testing of own AI applications (11.2), access rights before AI assistants are introduced and AI literacy (11.3), logging and usage limits (11.4), AI-specific incidents (11.5), deepfakes in payment fraud (3.7) and AI-supported attacks in awareness training (10.5)
- Control mapping: ISO/IEC 42001 column for Domain 11; AI security overview with the coverage of the OWASP Top 10 for LLM Applications 2025 and the OWASP Top 10 for Agentic Applications 2026, references to ISO/IEC 27090, ISO/IEC 23894, MITRE ATLAS and BSI AIC4
- Glossary terms "AI agent" and "Deepfake"

### Changed
- Domain 11 now contains nine controls (74 controls in total); the scoring model lists the possible domain scores for nine controls
- Control 11.7 is not applicable if no AI agents or AI integrations with access to company data or systems are used
- Topics not covered by ACP: attacks on AI models and training data (ISO/IEC 27090, clauses 6.2 to 6.8)

---

## [1.9] - 2026-10-28

### Added
- Frequently asked questions on ACP, the self-assessment, assessments, certification and costs (`docs/faq.md`, German translation `docs/faq.de.md`), linked in both READMEs
- German translation of the self-assessment guide (`docs/self-assessment-guide.de.md`), linked in both READMEs
- Practical improvement plan template with four priority groups (knock-out controls, critical domains, quick wins, further improvements), responsible person, due date, effort, status and evidence; German translation `templates/improvement-plan-template.de.md`

### Changed
- `docs/assessment-process.md` now describes the complete assessment and certification process in ten phases, including preparation with the self-assessment and responsibilities; `docs/certification-process.md` refers to it
- `docs/overview.md` now contains the framework overview and the methodology; `docs/methodology.md` refers to it
- Self-assessment guide and both READMEs refer to the improvement plan template
- Self-assessment guide clarifies that AI services such as AI assistants or chat tools make the AI Security domain applicable, consistent with the scoring model
- Control mapping notes explain why DORA is not shown in the domain tables and state that an ACP Certification does not constitute DORA compliance

---

## [1.8] - 2026-10-27

### Added
- Glossary with 31 terms for readers without an IT background (`docs/glossary.md`, German translation `docs/glossary.de.md`), also shown in the self-assessment web app
- Guiding questions on passwords and default passwords (4.1), network devices, printers, cameras and IoT/OT devices in the inventory (5.1) and secure disposal of devices and storage media (6.6)
- Feedback section with e-mail contact in both READMEs

### Changed
- Governance states that assessments are currently performed by Tom Wechsler and that there are no authorized partners yet, including the consequence of the cooling-off period
- Control mapping: 4.1 additionally mapped to ISO/IEC 27001 A.5.17; 6.6 additionally mapped to A.7.14, A.8.10 and NIST CSF PR.PS-03 (61 of 106 CSF subcategories referenced)

---

## [1.7] - 2026-10-26

### Added
- DORA overview in `framework/control-mapping.md` from two perspectives: financial entities (Art. 5–45, with coverage) and ICT third-party service providers (key contractual provisions under Art. 30)
- Guiding questions for organizations with customers in the financial sector (e.g., under DORA) in controls 2.6, 8.7, 9.6 and 10.3; they apply only if such customers exist
- Organization profile: customers in regulated sectors
- Note on FINMA Circular 2023/1 for Switzerland
- NIST CSF 2.0 coverage overview in `framework/control-mapping.md`: ACP controls and referenced subcategories for all 22 categories (60 of 106 subcategories in 21 of 22 categories), with examples of what ACP does not address
- Note on the Swiss ICT minimum standard (IKT-Minimalstandard), which is based on NIST CSF 1.1
- Link and badge to the ACP self-assessment web app (acp.videotrainer.ch) in both READMEs and in the self-assessment guide, including a reference to the public source code

### Changed
- Control 6.2 additionally mapped to NIST CSF PR.PS-05 (unauthorized software is prevented)
- NIST CSF 2.0 titles in the reference index are now quoted verbatim from NIST CSWP 29

---

## [1.6] - 2026-10-22

### Added
- Control 3.7: payment approvals and changes to bank details are protected against fraud (four-eyes principle, verification through a known contact)
- Control 5.7: internet-facing systems are known, limited to what is needed and patched with priority
- Control 7.7: email is protected against phishing, sender spoofing and malware (filtering, SPF, DKIM, DMARC)
- Scoring guidance for every control in both questionnaires: typical evidence to be shown and typical characteristics of scores 2 and 3
- Organization profile at the start of the questionnaire (size, IT operations, cloud services, AI use, regulation, incidents, cyber insurance, certifications)
- Additional guiding questions on cyber insurance (2.4), outsourced IT operations (2.6, 4.4), rules for AI tools (3.2), phishing-resistant MFA and legacy authentication (4.3), cloud and SaaS sharing (5.6), local administrator rights and unapproved software (6.2), backup of cloud and SaaS data (8.4), cloud audit logs (9.1) and data protection notification obligations (9.6)
- German translation of the README (`README.de.md`) with language switch in both READMEs
- German assessment questionnaire (`assessment/assessment-questionnaire.de.md`, PDF `templates/acp-assessment-questionnaire-de.pdf`); the English version remains authoritative
- `tools/check-translations.py` detects outdated translations (source hash), version mismatches, missing or extra control IDs and [KO] markers, and non-Swiss orthography
- `tools/build-questionnaire-pdf.py` builds the English and German PDFs

### Changed
- Scoring model: the weakest essential aspect determines the score of controls with several parts; proportionality for small organizations; outsourced IT is assessed including the IT service provider
- AI Security domain (Domain 11) applies as soon as AI services such as AI assistants or chat tools are used
- Domains 3, 5 and 7 now contain seven controls (71 controls in total); example scores in the scoring model and the example assessment adjusted to reachable values
- Control mapping extended to the new controls

---

## [1.5.1] - 2026-10-17

### Fixed
- Example domain scores replaced with values that are reachable with whole-number control scores and two decimal places (`examples/example-assessment.md`, `assessment/scoring-model.md`); example overall score corrected to 2.14
- Scoring model explains which domain scores are possible (multiples of 1/6, or 1/8 for Domain 8)
- NIS2 Art. 21(2)(e) classified as partially covered, consistent with the list of topics not covered; NIS2 coverage in version 1.5 is 11 of 13 requirements (not 12 as stated in the 1.5 entry)

---

## [1.5] - 2026-10-17

### Changed
- Control 2.6 sharpened to supply chain security: critical suppliers identified, risks assessed, security requirements agreed (NIS2 Art. 21(2)(d), 21(3))
- Control 5.5 extended to system and software changes, including secure development practices where software is developed or commissioned (NIS2 Art. 21(2)(e))
- Control 8.2 requires a defined cryptography policy (NIS2 Art. 21(2)(h))
- Control 10.3 extended to handling of reported vulnerabilities (vulnerability disclosure, NIS2 Art. 21(2)(e))
- Control 10.5 extended to management training (NIS2 Art. 20(2))
- Control 3.6 extended to human resources security: security responsibilities and confidentiality agreed with employees, background checks where legally permitted (NIS2 Art. 21(2)(i))
- Guiding questions, evidence examples and control mapping updated accordingly
- NIS2 coverage: 12 of 13 requirements covered; Art. 21(2)(j) (secured voice, video and text communication) remains partially covered

---

## [1.4] - 2026-10-17

### Added
- Control mapping to NIS2 (Directive (EU) 2022/2555), ISO/IEC 27001:2022, NIST CSF 2.0 and NIST AI RMF 1.0, including a NIS2 coverage overview and a list of topics not covered by ACP (`framework/control-mapping.md`)
- Control 8.7: Business continuity and disaster recovery plans are documented and tested (NIS2 Art. 21(2)(c))
- Control 8.8: Crisis management and emergency communication are defined (NIS2 Art. 21(2)(c), (j))

### Changed
- Domain 8 renamed from "Data Protection & Encryption" to "Data Protection, Backup & Recovery"; it now contains eight controls and remains a critical domain
- Control 9.6 extended to regulatory reporting obligations; guiding questions include the NIS2 reporting deadlines (24 hours, 72 hours, one month)
- NIS2 coverage: Art. 21(2)(c) and Art. 23 are now covered

---

## [1.3] - 2026-10-16

### Changed
- License changed from GPLv3 to CC BY-ND 4.0, with an additional permission to fill in and share templates, questionnaire and checklist; ACP name, logo, certification and Trust Label are excluded from the license
- Trust label shows certificate ID and valid-until date instead of a star rating (`assets/acp-trust-label.svg`)
- Trust label variant "ACP Verified" removed; only "ACP Certified" and "ACP Partner" remain
- Certification registry extended with scope, framework version and status (Valid, Suspended, Withdrawn, Expired); listing is part of certification
- Assessment and certification agreement template extended (client obligations, impartiality, registry consent, data protection, record retention, liability cap, termination, Swiss law and jurisdiction)
- Certificate template and report template extended (certificate ID, certified scope, impartiality declaration)
- `.gitignore` reduced to entries relevant for a documentation repository

### Added
- Impartiality rules: 24-month cooling-off period after consulting, conflict of interest declaration, fees independent of results
- Assessor qualification criteria and authorized partner rules
- "Certification Pending" limited to 3 months
- Obligations during the validity period: annual confirmation, notification of significant changes and incidents within 30 days
- Suspension and withdrawal rules
- Complaints and appeals process (appeals within 30 days)
- `tools/build-questionnaire-pdf.py` to rebuild the questionnaire PDF from Markdown

### Removed
- Unused images (`images/repoimage.*`, `assets/acp-security-layers.png`) and images replaced by SVG (`assets/acp-framework-diagram.png`, `assets/acp-trust-label.png`)

### Fixed
- Spelling in `docs/author.md`

---

## [1.2] - 2026-10-15

### Changed
- `assessment/scoring-model.md` is now the single authoritative source for scoring and certification rules
- Critical domain threshold raised from 1.5 to 2.00
- Controls without evidence are scored 0 (previously at most 1)
- One integer score per control; guiding questions are no longer scored individually
- Maturity level mapping made gapless (two decimal places); Level 4: 2.50–2.79, Level 5: 2.80–3.00
- Control lists in `framework/control-domains.md` aligned with the assessment checklist (control IDs)
- AI governance controls moved from Domain 1 into Domain 11
- Controls 7.3, 8.6 and 10.3 reworded to be assessable (no optional wording, no encrypted ZIP recommendation)
- Assessment report template: framework version, applicability, knock-out controls and all three certification outcomes
- Example assessment adjusted to meet the new critical domain threshold (overall score 2.15)

### Added
- Knock-out controls 4.3, 4.4, 5.3, 8.4, 8.5 and 9.4: a score of 0 prevents certification
- Applicability rules for the AI Security domain and individual controls (N/A)
- Rounding rule (two decimal places, half up)
- Assessment questionnaire covering all 66 controls (`assessment/assessment-questionnaire.md`, PDF in `templates/`)
- Framework diagram as SVG with all eleven domains (`assets/acp-framework-diagram.svg`)
- Postal address of Wechsler Information Solution in contact and issuer sections

### Removed
- `assessment/scoring-methodology.md` (merged into `assessment/scoring-model.md`)
- `templates/acp_assessment_questions_template.pdf` (replaced by `templates/acp-assessment-questionnaire.pdf`)

### Fixed
- Framework version in README aligned with `VERSION` (1.1)
- Domain count corrected from ten to eleven across all documents
- Example assessment and certification aligned with framework version 1.1 (dates, overall score)
- Certification registry no longer lists the fictional example organization as certified
- Repository structure in README updated
- Contact e-mail added to README, SECURITY.md, trademark, registry and agreement template

## [1.1] - 2026-05-18

### Added
- AI Security domain added to the ACP framework

## [1.0] - 2026-03-07

### Added
- Initial release of the Active Cyber Program (ACP) framework
- ACP framework principles
- ACP control domains
- ACP maturity model
- ACP assessment checklist
- ACP evidence requirements
- ACP scoring model
- ACP assessment process
- ACP certification rules
- ACP governance model
- ACP trust label concept
- ACP assessment report template
- ACP certification template
- ACP improvement plan template
- framework overview documentation

### Notes
- This is the first official public framework version of ACP.
- ACP Certification may only be issued by Wechsler Information Solution.