# ACP – Frequently Asked Questions

Short answers to common questions about the **Active Cyber Program (ACP)**. The binding rules are defined in the documents linked in the answers.

**Contents:** [General](#general) · [Self-Assessment](#self-assessment) · [Assessment and Certification](#assessment-and-certification) · [Costs](#costs)

---

# General

## What is ACP?

ACP is a framework for assessing whether an organization operates an **active** cybersecurity program: not only whether security measures exist, but whether they are applied, checked and improved. It consists of 74 controls in 11 domains, a scoring model and an optional certification.

See the [framework overview](./overview.md).

## Who is ACP for?

Mainly small and medium-sized organizations that want a practical and understandable picture of their cybersecurity, for example to answer customer questionnaires, to prepare for requirements such as NIS2 or to plan their next steps.

Small organizations do not need extensive documentation. Short, clear rules are sufficient if they are applied in practice and can be shown.

## Is ACP suitable for very small organizations?

Yes. In small organizations, the IT service provider often implements many controls, for example multi-factor authentication, patching, backups or monitoring. Involve the provider in the self-assessment and ask to be shown the evidence.

Some controls are demanding for very small organizations, for example network traffic monitoring (7.4) or network access control (7.6). A low score is common there. On its own, it does not prevent certification: what counts is that the overall score and every critical domain reach at least 2.00, that no knock-out control is scored 0 and that all scores are supported by evidence. Controls whose subject does not exist in your organization, for example a wireless network, can be marked N/A.

## Who is accountable if our IT is outsourced?

Your management. Tasks can be delegated to the IT team or to an IT service provider, accountability cannot. Management decides what is truly worth protecting, how much risk the organization deliberately accepts and how long critical processes may be unavailable at most. It assigns the tasks and oversees how they are fulfilled, for example through a regular report from the IT service provider.

That is why ACP starts with governance (Domain 1), which is a critical domain. ACP assesses the controls including the work of the IT service provider.

See [principles](../framework/acp-principles.md).

## How can we show our work with ACP as an IT service provider?

Go through the self-assessment together with your customer and present the evidence for each control. The scoring guidance in the [questionnaire](../assessment/assessment-questionnaire.md) lists under "Show" what is typically presented. This makes your work transparent and gives you a shared basis for planning the next steps.

If you assess your own work, the result is not independent proof, and you should say so openly. You may state that your security services are aligned with ACP. "ACP certified" or "ACP compliant" requires a valid ACP Certification. Even an ACP partner cannot perform an official assessment for organizations whose IT it operates (see [governance](./governance.md#impartiality)).

See the [trademark and certification usage policy](./trademark.md).

## Does ACP show whether our cybersecurity budget is well spent?

Not directly, as ACP does not measure costs or cost-efficiency. It shows what has been implemented, where gaps remain and whether the most important controls are in place. This helps management to see what the budget has achieved and to decide where the next investment will have the greatest effect. Repeating the assessment shows the progress over time.

A good result does not guarantee the absence of security incidents.

## Does ACP replace ISO/IEC 27001 or NIS2?

No. ACP is smaller and more practical. The ACP controls are mapped to NIS2, ISO/IEC 27001:2022, NIST CSF 2.0 and, for AI security, to the NIST AI RMF and ISO/IEC 42001. The mapping also shows which topics ACP does not cover and how ACP relates to DORA.

An ACP Certification does not constitute NIS2 or DORA compliance or an ISO/IEC 27001 certification. ACP can be a practical first step, and its results can be reused for these frameworks.

See the [control mapping](../framework/control-mapping.md).

## How does ACP relate to the BACS methods CSRM and CyRA?

In December 2026, the Swiss Federal Office for Cybersecurity (BACS) published two methods: the Cybersecurity and Resilience Method (CSRM) and the Cyber Resilience Assessment (CyRA). CSRM starts from an organization's business-critical processes and specifies baseline requirements. CyRA is a self-assessment of the prerequisites for cyber resilience. Both are voluntary. According to BACS, CSRM is not designed as a basis for audits or certification.

ACP can be used alongside both methods. It uses evidence to assess whether concrete controls are implemented and can lead to an independent assessment and certification. ACP is not mapped to the CSRM baseline requirements.

See the note for Switzerland in the [control mapping](../framework/control-mapping.md#note-for-switzerland).

## Is the ACP Certification accredited?

No. The ACP Certification is issued by Wechsler Information Solution under the published rules of this framework. It is not accredited by a national accreditation body and does not replace certifications or evidence required by law or contract.

## Does an ACP Certification mean that we are secure?

It confirms that your organization operates an active cybersecurity program at the time of the assessment. It does not guarantee the absence of security incidents. That is why the certification is limited to 24 months and includes obligations during the validity period.

## How does ACP help against attacks with AI agents?

Since autumn 2026, attackers have been using freely available frameworks that let AI agents carry out attacks largely on their own. According to the Swiss Federal Office for Cybersecurity (BACS), the German Federal Office for Information Security (BSI), CISA and CERT-EU, these tools do not use new techniques. They exploit known weaknesses, such as unpatched internet-facing systems, default passwords and logins without multi-factor authentication, but at machine speed and at low cost.

The recommended measures are therefore mainly the basics that ACP assesses: internet-facing systems are known and limited to what is needed, and critical updates are applied within 24 hours at the latest (5.7). Multi-factor authentication protects all logins of employees and partners that are reachable from the internet (4.3). Accounts that are no longer needed are disabled (4.6), outgoing connections from servers are restricted (7.2), monitoring detects unusual activity (9.2), and the incident response plan defines who may take systems offline at short notice (9.4). If you use AI agents yourself, Domain 11 assesses whether they have only the rights they need and whether critical actions require human approval (11.7).

An ACP assessment shows whether these basics are in place. It does not guarantee that an attack will fail.

See the warnings of [BACS](https://www.bacs.admin.ch/de/26-ki-agenten-2-de) (in German) and [CISA](https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks).

## Who is behind ACP?

ACP is developed and maintained by Wechsler Information Solution, Oberbuchsiten, Switzerland. Assessments are currently performed by Tom Wechsler. The first ACP partner is [crOSS Technologies](https://cross-technologies.de/) in Hüttlingen, Germany. Its assessors can perform official assessments once they have been authorized. Certification decisions are always made by Wechsler Information Solution.

See [author](./author.md), [ACP partners](./partners.md) and [governance](./governance.md).

## May we use ACP free of charge?

Yes. The framework, the questionnaire, the templates and the web app may be used free of charge for internal assessments and improvement. Only the ACP Certification and the ACP Trust Label require an official assessment.

See the [license](../LICENSE) and the [trademark and certification usage policy](./trademark.md).

## Can we get support?

Yes, but you do not need it to work with ACP. Wechsler Information Solution offers guided self-assessments, improvement plans, implementation support, training and the official ACP assessment. Consulting and certification are separate: after consulting, an assessment by Wechsler Information Solution is only possible after 24 months.

See [support](./support.md).

---

# Self-Assessment

## Is the web app really free, and what happens to our data?

Yes. The [ACP self-assessment web app](https://www.active-cyber-program.ch/) is free and requires no registration. Your answers stay in your browser. They are not stored or transmitted to a server, and no cookies or tracking tools are used. When you close or reload the page, all entries are deleted. You can save the result as a PDF using the print function. To continue later, for the next self-assessment or for your IT service provider, you can save your progress as a file on your own device and load it again. The file shows your gaps, so treat it as confidential. It is not evidence.

## How long does the self-assessment take?

Depending on your experience, about 45 to 60 minutes for all domains. Individual domains can be assessed in a few minutes.

## How meaningful is the result of a self-assessment?

The self-assessment shows where you stand and where to start. It is not verified. In an official assessment, every score must be supported by evidence, and a control without evidence is scored 0. The official result may therefore be lower if evidence is missing.

Tip: score each control as you could prove it, not as you intend it to be.

## What do we do with the result?

Plan your next steps with the [improvement plan](../templates/improvement-plan-template.md): knock-out controls first, then critical domains, then quick wins. Repeat the self-assessment after a few months to see your progress.

See also the [self-assessment guide](./self-assessment-guide.md).

---

# Assessment and Certification

## How does an official assessment work?

After a free initial call, the scope is agreed in writing. You prepare with the self-assessment and collect evidence. The assessment itself consists of document review, interviews and technical demonstrations. In a closing meeting, the preliminary results are presented to you, and you can correct factual errors. You then receive a report with scores, strengths and improvement recommendations, followed by the certification decision.

The assessment is guided by the principles of auditing in ISO 19011 and ISO/IEC 27007, but it is not an audit under these standards.

See the [assessment and certification process](./assessment-process.md) and its [methodological basis](./assessment-process.md#methodological-basis).

## Is the assessment performed remotely or on site?

Both are possible: remotely, on site or as a combination, depending on what suits your organization.

## In which languages are assessments performed?

In German or English.

## Which evidence do we need?

Anything that shows that a control works in practice, for example rules, configurations, screenshots, logs, reports or records. For each control, the scoring guidance in the [questionnaire](../assessment/assessment-questionnaire.md) lists what is typically shown.

Passwords, API keys and other secrets are never part of the evidence. Sensitive evidence can be shown during the assessment instead of being handed over.

See the [evidence requirements](../assessment/evidence-requirements.md).

## What are the requirements for certification?

* overall ACP score of at least 2.00
* every applicable critical domain at least 2.00
* no knock-out control scored 0
* all scores supported by evidence

See the [scoring model](../assessment/scoring-model.md).

## Why is a score of 2.00 sufficient for an active cybersecurity program?

Score 2 means that a control is implemented, documented and operating. Score 3 additionally requires that each individual control is monitored, reviewed at defined intervals and improved.

ACP assesses the management of the program as a whole through its own controls, for example management involvement and reporting (1.4, 1.6), risk reviews (2.5), security reviews (10.1), tracking of improvement actions (10.4) and security metrics (10.6). When these controls reach score 2, the program as a whole is managed, even if not every individual control has its own management cycle yet. Governance is a critical domain and must reach at least 2.00 for certification.

Score 3 is therefore not required for certification. It shows higher maturity and is a goal for further development.

## What are knock-out controls?

Six fundamental controls: multi-factor authentication (4.3), privileged accounts (4.4), patching (5.3), backups and their protection (8.4, 8.5) and incident response (9.4). If one of them is scored 0, certification is not possible, regardless of the overall score.

## What happens if not all requirements are met?

If you want to close the gaps, the decision is **ACP Certification Pending**. You have 3 months from the assessment report to close the gaps. A follow-up review is then limited to the affected controls. If the gaps are not closed within 3 months, the certification is not granted, and a new full assessment is required.

## Can we appeal a certification decision?

Yes, in writing within 30 days of the decision. The decision is then reviewed again on the basis of the documented evidence and your arguments, and you receive a written answer within 60 days. As no independent person has been designated yet, appeals are currently reviewed by Tom Wechsler, who also performs the assessments.

See [certification](./certification.md).

## How long is the certification valid?

24 months. During this period you submit an annual written confirmation and report significant changes and security incidents within 30 days. To renew the certification, a reassessment is performed before it expires.

See [certification](./certification.md).

## Can Wechsler Information Solution both advise and certify us?

Not within 24 months. If Wechsler Information Solution has advised your organization on its cybersecurity program within the previous 24 months, it cannot assess your organization. General training, such as public courses, is not considered consulting. This rule protects the credibility of the certification.

See [support](./support.md) and [governance](./governance.md#impartiality).

## What is published about our organization?

Certified organizations are listed in the public [ACP Certification Registry](../certifications/registry.md) with certificate ID, name, country, certified scope, framework version, validity and status. Consent to the listing is part of the assessment agreement. Scores and findings are not published. All information collected during the assessment is treated confidentially.

---

# Costs

## What does an assessment cost?

Wechsler Information Solution charges by effort at CHF 250 per hour excluding VAT (customers outside Switzerland: EUR 250 per hour, without Swiss VAT). Indicative prices for all services, including the official assessment by size of the organization, are on the page [support and prices](https://www.active-cyber-program.ch/unterstuetzung.html) (in German).

After a free and non-binding initial call, you receive a written offer before any work begins. Only this offer is binding. Fees do not depend on the assessment result or the certification decision.

## What determines the effort?

* size of the organization and number of locations
* scope of the assessment
* number of systems and cloud services
* outsourced IT operations, as the IT service provider is involved
* use of AI services, as Domain 11 then applies
* preparation, especially how quickly evidence is available

## How can we reduce the effort?

* complete the self-assessment first
* collect the evidence for each control using the scoring guidance in the questionnaire
* name contacts, including your IT service provider
* close obvious gaps beforehand, especially in knock-out controls

---

# Further Questions

Please contact [training@videotrainer.ch](mailto:training@videotrainer.ch).
