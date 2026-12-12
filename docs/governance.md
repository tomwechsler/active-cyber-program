# ACP Governance

This document describes the governance structure of the **Active Cyber Program (ACP)** framework.

The purpose of ACP governance is to ensure that the framework is **maintained, developed, and applied consistently**.

---

# Framework Ownership

The **Active Cyber Program (ACP)** framework is owned and maintained by:

**Wechsler Information Solution**

Hofackerstrasse 8, 4625 Oberbuchsiten, Switzerland

Wechsler Information Solution is responsible for:

* maintaining the ACP framework
* publishing framework updates
* defining assessment methodology
* managing the ACP certification program
* maintaining the ACP trust label

---

# Certification Authority

The **ACP Certification** may only be issued by **Wechsler Information Solution**.

Organizations or individuals may use the ACP framework for:

* internal cybersecurity assessments
* cybersecurity improvement initiatives
* educational purposes

However, they may **not issue ACP certifications** or represent themselves as an official ACP certification authority.

Only assessments performed under the authority of **Wechsler Information Solution** may result in an official **Active Cyber Program Certification**.

---

# Authorized Assessors

ACP assessments are conducted by authorized assessors following the ACP methodology.

**Current situation:** All ACP assessments are currently performed by Tom Wechsler (Wechsler Information Solution). The first authorized ACP partner, crOSS Technologies, has no authorized assessors yet (see Authorized Partners below).

Assessors may include:

* assessors from Wechsler Information Solution
* assessors of authorized ACP partners

## Assessor Qualification

An assessor must:

* have at least five years of professional experience in information security, including at least two years of experience in security assessments or audits
* hold a recognized information security or audit certification (for example CISSP, ISO/IEC 27001 Lead Auditor, NIST CSF 2.0 Lead Auditor) or demonstrate equivalent qualification
* have completed the ACP assessor briefing provided by Wechsler Information Solution
* have signed a confidentiality and impartiality declaration
* hold a written authorization from Wechsler Information Solution

Assessor authorizations are valid for 24 months and may be renewed.

## Authorized Partners

Organizations may become authorized ACP partners based on a written partner agreement with Wechsler Information Solution.

Partners perform assessments with their own authorized assessors. Wechsler Information Solution reviews partner assessment reports and makes all certification decisions.

Partners may also offer services based on ACP, such as guided self-assessments, improvement plans and support with implementation. These services count as consulting under the cooling-off period (see Impartiality below). A partner therefore cannot perform an official ACP assessment of an organization that it has supported in this way within the previous 24 months.

Authorized partners may use the **ACP Partner** label for the duration of the partner agreement.

Current partners:

| Partner | Location | Partner since | Official ACP assessments |
| ------- | -------- | ------------- | ------------------------ |
| [crOSS Technologies UG (haftungsbeschränkt)](https://cross-technologies.de/) | Hüttlingen, Germany | December 2026 | Not yet: possible once its assessors have been authorized |

## Assessor Obligations

Authorized assessors must follow:

* the ACP assessment process
* the ACP scoring model
* the ACP evidence requirements
* the impartiality rules defined in this document

---

# Impartiality

Wechsler Information Solution provides consulting, training and ACP certification. The following rules are intended to keep certification decisions impartial.

## Cooling-off Period

An assessor must not assess an organization if the assessor or the assessor's organization has provided **consulting** on the design, implementation or operation of that organization's cybersecurity program within the **previous 24 months**.

Consulting includes support in remediating findings of an ACP assessment. For this rule, operating IT systems or security controls for the organization, for example as its IT service provider, also counts as consulting. An authorized partner therefore cannot assess organizations whose IT it operates.

General training, such as public courses or training not tailored to the design of the organization's cybersecurity program, is not considered consulting.

As assessments are currently performed by one person, Wechsler Information Solution cannot assess an organization that it has advised on its cybersecurity program within the previous 24 months.

## Conflict of Interest Declaration

Before each assessment, the assessor declares in writing that no conflict of interest exists. The declaration is documented in the assessment report.

If a conflict of interest becomes known during the assessment, the assessment is stopped and may be continued by a different assessor.

## Independence of Fees

Assessment fees do not depend on the assessment result or the certification decision.

## Certification Decisions

Certification decisions are based solely on the documented control scores, the evidence, and the requirements defined in `assessment/scoring-model.md`. The rationale for each decision is documented.

Organizations may appeal certification decisions (see `docs/certification.md`). As no independent person has been designated yet, appeals are currently reviewed by Tom Wechsler.

---

# Continuity

ACP currently depends on one person. This section states openly what happens if Wechsler Information Solution can no longer operate the certification program.

* Valid certificates remain valid until their expiry date. No new certificates are issued and no certificates are renewed.
* Annual confirmations and notifications can then no longer be processed. Certified organizations should plan in good time how they will demonstrate their cybersecurity after the expiry date.
* The certification registry is then no longer updated. The valid-until date of each entry shows whether a certificate is still valid.
* The framework, the questionnaire and the certification registry remain publicly available in this repository. The framework may still be used for internal assessments under its license (CC BY-ND 4.0). The license does not allow others to publish modified versions.
* The self-assessment web app may no longer be available. The questionnaire is also available as a PDF in `templates/`.

---

# Framework Development

The ACP framework is continuously developed and improved.

Framework updates may include:

* improvements to control domains
* updates to the assessment checklist
* updates to certification requirements
* improvements based on practical assessment experience
* updates based on evolving cybersecurity threats

New framework versions may be published periodically.

---

# Versioning

The ACP framework uses version numbers. The current version is stated in `VERSION` and in the README. Each version and its changes are documented in `CHANGELOG.md`.

Version updates may include:

* minor improvements
* additional controls
* methodological improvements

## Transition to a New Version

* The framework version of an assessment is set in the assessment agreement. It is stated in the assessment report, on the certificate and in the registry.
* A certificate remains valid until its expiry date. It continues to refer to the framework version against which it was issued. A new framework version does not require an earlier reassessment.
* New assessments and reassessments use the framework version that is current when the assessment agreement is signed.

---

# Transparency

The ACP framework is published to promote transparency and improve cybersecurity practices.

Public availability of the framework helps organizations understand how cybersecurity programs can be structured and evaluated.

Transparency supports:

* trust in the assessment methodology
* consistent evaluation practices
* cybersecurity improvement across organizations

---

# Intellectual Property

The ACP framework documentation is maintained by **Wechsler Information Solution**.

Organizations may reference and apply the framework internally, but the framework name, certification program, and trust label remain part of the ACP program governance.

Unauthorized use of the ACP certification or trust label is not permitted.

---

# Continuous Improvement

Cybersecurity evolves continuously.

The ACP framework will evolve to reflect:

* emerging threats
* new technologies
* lessons learned from assessments
* improvements in cybersecurity practices

Feedback from organizations and assessors may contribute to future framework improvements.