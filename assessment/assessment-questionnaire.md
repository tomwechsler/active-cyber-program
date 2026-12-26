# ACP Assessment Questionnaire

This questionnaire supports assessors and organizations in performing an **Active Cyber Program (ACP) Assessment** or self-assessment.

Each row corresponds to one control of the ACP assessment checklist (`assessment/assessment-checklist.md`). The guiding questions help determine **one score per control**. Questions are not scored individually.

Framework version: **ACP 2.7.3**

---

# How to Use

1. Complete the organization profile and confirm the assessment scope, including whether the AI Security domain (Domain 11) is applicable.
2. For each control, work through the guiding questions with the responsible persons. If IT operations are outsourced, include the IT service provider. Tasks can be delegated, accountability cannot: it remains with the management of the organization.
3. Ask to be shown the evidence named in the scoring guidance and record what was reviewed (document name, system, screenshot, interview).
4. Assign one score per control. Use N/A only where permitted by the scoring model.
5. Calculate domain scores and the overall ACP score as defined in `assessment/scoring-model.md`.

| Score | Meaning               | Description                                                                                      |
| ----- | --------------------- | ------------------------------------------------------------------------------------------------ |
| 0     | Not Implemented       | The control does not exist, is not implemented, or no evidence is provided.                      |
| 1     | Partially Implemented | The control exists but is incomplete, inconsistently applied, or covers only part of the scope.  |
| 2     | Implemented           | The control is implemented across the scope, documented, and evidence shows that it is operating. |
| 3     | Actively Managed      | In addition, the control is monitored, reviewed at defined intervals and improved over time.     |

Controls marked **[KO]** are knock-out controls. A score of 0 prevents certification. Knock-out controls cannot be marked N/A.

**Scoring guidance.** The column *Scoring guidance* names typical evidence and what typically distinguishes score 2 from score 3. It supports, but does not replace, the assessor's judgement. Score 1 applies if the control exists only partially.

**Controls with several parts.** If a control covers several aspects, the weakest essential aspect determines the score.

**Proportionality.** Small organizations do not need extensive documentation. Short, clear rules are sufficient if they are applied in practice and can be shown.

---

# Assessment Information

Organization:  
Assessment date:  
Assessor:  
Scope (organizational units, locations, systems, cloud services):  
AI Security domain applicable: ☐ Yes ☐ No  

---

# Organization Profile

The profile describes the context of the assessment. It is not scored.

| Topic | Answer |
| ----- | ------ |
| Number of employees and locations | |
| IT operations (internal, IT service provider, mixed) | |
| Main cloud and SaaS services (e.g., Microsoft 365) | |
| Use of AI tools or AI systems | |
| Applicable regulations (e.g., NIS2, Swiss Information Security Act, FADP/GDPR, DORA, EU Cyber Resilience Act) | |
| Customers in regulated sectors (e.g., financial sector under DORA) | |
| Security incidents in the last 12 months | |
| Cyber insurance | |
| Existing certifications or audits (e.g., ISO/IEC 27001) | |

---

# Domain 1 – Business & Security Governance (critical)

| ID | Control | Guiding questions | Scoring guidance | Score | Evidence / Notes |
| --- | --- | --- | --- | --- | --- |
| 1.1 | A cybersecurity strategy is documented | • Is a documented cybersecurity or information security strategy in place?<br>• Has the strategy been approved by executive management?<br>• Is it known which legal and contractual security requirements apply to the organization (e.g., NIS2, ISG, data protection law, customer contracts, conditions of the cyber insurance), and does the strategy take them into account?<br>• When was the strategy last reviewed? | Show: Strategy document with approval date, overview of the applicable requirements<br>2: Strategy documented and approved by management<br>3: Reviewed at least annually and adjusted to changes | | |
| 1.2 | Cybersecurity objectives are defined and aligned with business goals | • Are cybersecurity objectives defined and documented?<br>• Are the objectives derived from business goals?<br>• Has management determined what is truly worth protecting for the business (most important processes, data and systems)?<br>• Are the objectives reviewed regularly? | Show: List of security objectives, overview of the most important processes, data and systems<br>2: Objectives defined and linked to business goals<br>3: Progress is measured and objectives are reviewed regularly | | |
| 1.3 | Security responsibilities are assigned within the organization | • Are responsibilities for cybersecurity defined?<br>• Is a person accountable for cybersecurity named (e.g., CISO, information security officer)?<br>• Are deputies defined?<br>• Does management know which security tasks are delegated to the IT team or the IT service provider, and how does it oversee their fulfillment (e.g., a regular report from the IT service provider)? | Show: Organization chart or role description with security responsibilities, overview of delegated security tasks and how they are reported<br>2: Responsible person and deputy named, tasks defined<br>3: Responsibilities are reviewed, and the role has sufficient time and budget | | |
| 1.4 | Security topics are discussed at management level | • Are cybersecurity topics discussed regularly in management meetings?<br>• Are decisions on cybersecurity documented? | Show: Minutes of management meetings with security topics<br>2: Security is discussed at least quarterly, decisions are recorded<br>3: Standing agenda item, implementation of decisions is tracked | | |
| 1.5 | Security initiatives are planned and tracked | • Is there a roadmap for security measures?<br>• Do measures have owners, budgets and deadlines?<br>• Is progress tracked? | Show: Security roadmap or action list<br>2: Measures have owners, deadlines and budget<br>3: Progress is reviewed regularly, priorities are adjusted | | |
| 1.6 | Security reporting to leadership exists | • Does management receive regular security reports?<br>• Are the results of security assessments communicated to management? | Show: Latest security report to management<br>2: Management receives a security report at least every six months<br>3: Reports contain metrics and trends and lead to documented decisions | | |

Domain score:

---

# Domain 2 – Risk Management

| ID | Control | Guiding questions | Scoring guidance | Score | Evidence / Notes |
| --- | --- | --- | --- | --- | --- |
| 2.1 | Cybersecurity risks are formally identified | • Is there a process to identify cybersecurity risks?<br>• Are risks assessed for new projects, systems or services and reassessed when systems or processes change?<br>• Are cloud risks considered? | Show: Description of the risk process, latest risk identification<br>2: Risks are identified using a defined approach<br>3: Risks are reassessed after changes and at least annually | | |
| 2.2 | A risk register exists | • Is a risk register maintained?<br>• Does each risk have an owner? | Show: Risk register<br>2: Register is current, each risk has an owner<br>3: Register is used for decisions and updated regularly | | |
| 2.3 | Risks are evaluated based on impact and likelihood | • Is a documented risk assessment methodology in place?<br>• Are risks rated by likelihood and impact?<br>• Has management decided how much risk it deliberately accepts and at what point measures are required? | Show: Rating scale with the risk appetite set by management, rated risks<br>2: All risks are rated using a documented scale<br>3: Ratings are traceable and reviewed when the situation changes | | |
| 2.4 | Risk mitigation measures are defined | • Are mitigation measures defined for relevant risks?<br>• Are measures tracked to completion?<br>• Is the acceptance of residual risks formally approved?<br>• Is risk transfer (e.g., cyber insurance) considered, and are the insurer's requirements and notification obligations known? | Show: Risk treatment plan, accepted residual risks<br>2: Measures defined for relevant risks, residual risks formally accepted<br>3: Effectiveness of measures is checked, risk transfer (e.g., insurance) is considered deliberately | | |
| 2.5 | Risk reviews are conducted periodically | • Are risks reviewed at defined intervals?<br>• When was the last review performed? | Show: Date and result of the last risk review<br>2: Risks are reviewed at least annually<br>3: Additional event-driven reviews (e.g., after incidents or changes) | | |
| 2.6 | Supply chain risks are assessed and security requirements are agreed with critical suppliers | • Are critical suppliers and service providers identified?<br>• Are their security risks and practices assessed before and during the relationship, including secure development practices of software suppliers?<br>• Are security requirements included in contracts with critical suppliers?<br>• If IT operations are outsourced (e.g., to an IT service provider): are responsibilities for security agreed in writing?<br>• Is it agreed what happens at the end of a contract (e.g., access is removed, data is returned or deleted)?<br>• If you have customers in the financial sector (e.g., under DORA): are your contractual obligations known, and can you meet them (e.g., incident notification and assistance, access and audit rights, participation in tests, exit support including the return of data)?<br>• If you have customers in the financial sector: can you provide the information they need for their register of information (e.g., locations of service provision and data processing, subcontractors)? | Show: List of critical suppliers, contract clauses<br>2: Critical suppliers (including IT service providers) are known, security requirements are agreed in contracts<br>3: Suppliers are reviewed periodically (e.g., questionnaire, certificates) | | |

Domain score:

---

# Domain 3 – Security Policies & Processes

| ID | Control | Guiding questions | Scoring guidance | Score | Evidence / Notes |
| --- | --- | --- | --- | --- | --- |
| 3.1 | An information security policy exists | • Is an information security policy documented and accessible?<br>• Has it been approved by management?<br>• Is it reviewed regularly? | Show: Information security policy with approval<br>2: Policy approved and accessible to all employees<br>3: Reviewed at least annually and updated after changes | | |
| 3.2 | Acceptable use policies are defined | • Is an acceptable use policy in place?<br>• Are rules for the use of IT systems, cloud services and messaging services defined, including for working outside the office (e.g., home office, travel)?<br>• Are new cloud services used only after approval?<br>• Are rules defined for the use of AI tools (e.g., which tools are allowed and which data must not be entered)? | Show: Acceptable use policy, including rules for AI tools<br>2: Rules for IT, cloud services and AI tools are defined and known<br>3: Compliance is checked, rules are updated for new tools | | |
| 3.3 | Backup policies are documented | • Is a backup policy in place?<br>• Does it define scope, frequency, retention and restore responsibilities? | Show: Backup policy<br>2: Scope, frequency, retention and responsibilities are defined<br>3: Policy is aligned with recovery objectives and reviewed regularly | | |
| 3.4 | Patch management procedures exist | • Is a patch management process defined?<br>• Does it define timelines based on severity and on whether a system is reachable from the internet? | Show: Patch management procedure<br>2: Deadlines by severity are defined (e.g., critical vulnerabilities in internet-facing systems within 24 hours)<br>3: Compliance with the deadlines is measured and reported | | |
| 3.5 | Incident response procedures are defined | • Is an incident response procedure documented?<br>• Does it define roles (including those of external service providers such as the IT service provider), reporting channels and notification obligations?<br>• Does it describe the first steps, e.g., disconnecting affected devices from the network, locking accounts and preserving evidence before systems are rebuilt? | Show: Incident response procedure<br>2: Roles, reporting channels and notification obligations are defined<br>3: Procedure is tested and updated after tests or incidents | | |
| 3.6 | Security responsibilities are agreed with employees, and security procedures are communicated to them | • Are security responsibilities and confidentiality obligations included in employment contracts or separate agreements?<br>• Are background checks performed for roles with access to sensitive information, where legally permitted?<br>• Are employees informed about security policies and procedures, and do they confirm that they have read them? | Show: Employment contract template, signed acknowledgements<br>2: Security and confidentiality obligations are agreed, employees confirm the rules<br>3: Rules are refreshed regularly (e.g., annual confirmation) | | |
| 3.7 | Payment approvals and changes to bank details are protected against fraud (four-eyes principle, verification through a known contact) | • Are payments above a defined amount approved by two persons?<br>• Are changes to bank details of suppliers or employees verified by calling back a known number (not the contact details in the request)?<br>• Do employees in finance and management know current fraud patterns (e.g., CEO fraud, fake invoices)?<br>• Do they know that voices and videos can be faked with AI (deepfakes), and is the callback through a known number required even if the caller sounds familiar? | Show: Payment approval rules, procedure for changes to bank details<br>2: Four-eyes principle and callback verification are defined and applied<br>3: Procedure is practiced (e.g., in fraud awareness training), exceptions are documented | | |

Domain score:

---

# Domain 4 – Identity & Access Management (critical)

| ID | Control | Guiding questions | Scoring guidance | Score | Evidence / Notes |
| --- | --- | --- | --- | --- | --- |
| 4.1 | User account management is controlled | • Is there a defined process for creating, changing and removing user accounts?<br>• Are all accounts personal (no shared accounts)?<br>• Are passwords protected by clear rules (e.g., password manager, no reuse), and are default passwords on devices such as routers, printers and cameras changed?<br>• Is the identity of the person verified before a password or MFA is reset (e.g., callback to a known number), also at the IT service provider? | Show: Joiner, mover and leaver process, user list<br>2: Accounts are created and changed only through the defined process, no shared accounts<br>3: Process is checked regularly for deviations | | |
| 4.2 | Role-based access control is implemented | • Are access rights assigned based on roles?<br>• Is the principle of least privilege applied? | Show: Role and authorization concept<br>2: Access rights are assigned by role and least privilege<br>3: Roles are reviewed and adjusted regularly | | |
| 4.3 | Multi-factor authentication is enforced for all logins reachable from the internet and for administrative accounts **[KO]** | • Is MFA enforced for all logins of employees and partners that are reachable from the internet, including remote access, cloud services, email and web portals?<br>• Is MFA enforced for all administrative accounts?<br>• Are exceptions limited to services without MFA support, and are they documented, approved and additionally protected?<br>• Are phishing-resistant methods (e.g., FIDO2 security keys, passkeys) used for administrators and remote access, and is legacy authentication without MFA blocked? | Show: MFA configuration (e.g., conditional access policies), list of exceptions<br>2: MFA enforced for all logins of employees and partners reachable from the internet (including web portals) and for all administrators; exceptions only for services without MFA support, documented, approved and additionally protected (e.g., access only from the company network, unique strong password)<br>3: Additionally phishing-resistant MFA for administrators and remote access, legacy authentication blocked, exceptions reviewed | | |
| 4.4 | Privileged accounts are restricted and monitored **[KO]** | • Are privileged accounts separated from everyday user accounts?<br>• Is the number of privileged accounts limited?<br>• Is privileged activity logged and reviewed?<br>• Is administrative access by external service providers secured with MFA, limited to what is needed and logged?<br>• Are service accounts, technical accounts and API keys known, limited to the rights they need and protected (e.g., secrets stored securely and changed when people who know them leave)? | Show: List of privileged accounts (including service provider and service accounts), log of privileged activity<br>2: Separate admin accounts, limited number, MFA, access by service providers controlled, service accounts and API keys known and restricted, privileged activity is logged<br>3: Privileged activity is reviewed regularly, accounts and keys that are no longer needed are removed | | |
| 4.5 | Access rights are reviewed periodically | • Are access rights reviewed at defined intervals?<br>• Are review results documented and corrections implemented? | Show: Last access review with results<br>2: Access rights are reviewed at least annually, corrections are made<br>3: Risk-based reviews (more often for critical systems), fully documented | | |
| 4.6 | User accounts are removed when employees leave | • Are accounts disabled promptly when employees leave or change roles?<br>• Is the process linked to HR?<br>• Are other accounts that are no longer needed (e.g., test accounts, accounts of suppliers or former project members) disabled promptly? | Show: Leaver checklist, sample of recent leavers, overview of test and supplier accounts<br>2: Accounts are disabled no later than the last working day, test and supplier accounts that are no longer needed are disabled<br>3: Process is linked to HR and checked by spot checks, inactive accounts are detected and disabled | | |

Domain score:

---

# Domain 5 – Infrastructure Security

| ID | Control | Guiding questions | Scoring guidance | Score | Evidence / Notes |
| --- | --- | --- | --- | --- | --- |
| 5.1 | An inventory of systems and servers exists | • Is an inventory of servers, systems and cloud resources maintained?<br>• Is it current, and does each system have an owner?<br>• Does the inventory also include network devices, printers, cameras and other IoT or OT devices?<br>• Are the cloud and SaaS services in use also listed (e.g., Microsoft 365, accounting software, CRM)? | Show: System inventory<br>2: Inventory is complete and current, each system has an owner<br>3: Inventory is updated automatically or regularly checked against reality | | |
| 5.2 | Secure configuration standards are defined | • Are secure configuration standards (hardening baselines) defined?<br>• Are they based on recognized benchmarks (e.g., CIS Benchmarks)?<br>• Is compliance with the standards checked? | Show: Hardening standards, compliance report<br>2: Standards are defined and applied to new systems<br>3: Compliance is checked regularly (e.g., automated), deviations are fixed | | |
| 5.3 | Systems are regularly patched and updated **[KO]** | • Are security updates applied within defined timeframes?<br>• Are critical vulnerabilities patched with priority?<br>• Are unsupported systems identified and handled? | Show: Patch status report<br>2: Updates are applied within the defined deadlines, unsupported systems are known<br>3: Patch compliance is measured, unsupported systems are replaced or isolated | | |
| 5.4 | Administrative access to systems is restricted | • Is administrative access restricted to authorized personnel and dedicated access paths?<br>• Are administrative interfaces protected from direct internet access?<br>• Are servers, network devices and backup media protected against unauthorized physical access (e.g., locked server room or cabinet, access only for authorized persons)? | Show: Administrative access paths, firewall rules for management interfaces, location of servers and network devices<br>2: Admin access only for authorized persons via defined paths, no management interfaces reachable from the internet, servers, network devices and backup media protected against unauthorized physical access<br>3: Admin access is reviewed regularly (e.g., jump host, time-limited rights) | | |
| 5.5 | System and software changes are documented and approved, following secure development practices where software is developed or commissioned | • Are changes to systems and software documented and approved?<br>• Is a change management process in place?<br>• If software is developed in-house or commissioned: are secure development practices defined (e.g., secure coding, security testing, separation of development and production)? | Show: Change records, secure development guidelines (if applicable)<br>2: Changes are documented and approved, secure development practices apply where software is developed<br>3: Changes are reviewed for security impact, development practices are checked (e.g., code review, tests) | | |
| 5.6 | Cloud infrastructure follows secure configuration practices | • Are cloud environments configured according to security best practices?<br>• Is the cloud security posture monitored (e.g., secure score, posture management)?<br>• For cloud and SaaS services (e.g., Microsoft 365): are external sharing and permissions for third-party apps restricted? | Show: Cloud security score or configuration report<br>2: Cloud and SaaS services follow a defined secure configuration, external sharing is restricted<br>3: Configuration is monitored continuously, deviations are fixed | | |
| 5.7 | Internet-facing systems are known, limited to what is needed and patched with priority | • Is there a current list of all systems and services reachable from the internet (e.g., firewalls, VPN gateways, remote access, websites, mail servers)?<br>• Is the external exposure checked regularly (e.g., external scan), and are services that are not needed closed?<br>• Are critical security updates for these systems applied within 24 hours at the latest, especially for actively exploited vulnerabilities (recommended by BACS and CERT-EU because of automated attacks with AI agents)?<br>• If an update cannot be applied in time: is access restricted (e.g., to known IP addresses) or the system disconnected from the internet until it is patched?<br>• If a vulnerability was already exploited before the update: is it checked whether the system was compromised (e.g., unknown accounts, files or connections)? | Show: List of internet-facing systems, result of an external scan, evidence of when the last critical updates were applied<br>2: All internet-facing systems are known, services not needed are closed, critical updates within 24 hours or access restricted until then<br>3: External exposure is checked regularly (e.g., monthly scan), warnings about actively exploited vulnerabilities are followed also outside office hours, affected systems are checked for compromise | | |

Domain score:

---

# Domain 6 – Endpoint Security

| ID | Control | Guiding questions | Scoring guidance | Score | Evidence / Notes |
| --- | --- | --- | --- | --- | --- |
| 6.1 | Endpoint protection software is deployed | • Is endpoint protection (antivirus or EDR) deployed on all endpoints?<br>• Is its status monitored centrally?<br>• Is access to known malicious websites and downloads blocked (e.g., web or DNS filtering), also outside the office? | Show: Endpoint protection console<br>2: Protection is active on all endpoints, status is monitored centrally<br>3: Alerts are handled promptly, EDR with response capabilities is in place | | |
| 6.2 | Devices are centrally managed | • Are devices centrally managed (e.g., MDM/UEM)?<br>• Are compliance policies enforced?<br>• Do users work without local administrator rights, and is the installation of unapproved software (e.g., remote access tools) prevented? | Show: Device management console, policies<br>2: All devices are centrally managed, users have no local administrator rights<br>3: Compliance is enforced (non-compliant devices are blocked), unapproved software is prevented | | |
| 6.3 | Disk encryption is enabled on endpoints | • Is disk encryption enabled on all laptops and desktops?<br>• Are recovery keys stored securely? | Show: Encryption status report<br>2: All laptops and desktops are encrypted, recovery keys are stored centrally<br>3: Encryption status is monitored, unencrypted devices are detected automatically | | |
| 6.4 | Endpoint updates are automatically deployed | • Are operating system and application updates deployed automatically?<br>• Is update compliance monitored? | Show: Update compliance report<br>2: Updates are distributed automatically<br>3: Update compliance is monitored, outdated devices are followed up | | |
| 6.5 | Mobile devices are managed securely | • Are mobile devices managed?<br>• Is company data on personal devices protected? | Show: Mobile device management, rules for personal devices<br>2: Company smartphones are managed, company data on personal devices is protected (e.g., app protection)<br>3: Compliance of mobile devices is checked and enforced | | |
| 6.6 | Lost or stolen devices can be remotely controlled or wiped | • Can lost or stolen devices be locked or wiped remotely?<br>• Is there a process for reporting lost devices?<br>• Are devices and storage media wiped securely or destroyed before disposal, sale or return (e.g., at the end of a lease)? | Show: Remote lock and wipe function, reporting process<br>2: Devices can be locked and wiped remotely, loss reporting is defined<br>3: Function has been tested, losses are handled within hours | | |

Domain score:

---

# Domain 7 – Network Security

| ID | Control | Guiding questions | Scoring guidance | Score | Evidence / Notes |
| --- | --- | --- | --- | --- | --- |
| 7.1 | Network firewalls are implemented | • Are firewalls deployed at network perimeters?<br>• Are firewall rules reviewed regularly? | Show: Firewall rule set, last rule review<br>2: Firewalls protect all network perimeters, rules are documented<br>3: Rules are reviewed regularly, rules that are not needed are removed | | |
| 7.2 | Network segmentation is used where appropriate | • Are networks segmented (e.g., servers, clients, guests)?<br>• Are critical systems isolated?<br>• Are outgoing connections from servers to the internet limited to approved destinations? | Show: Network plan with segments, firewall rules for outgoing traffic<br>2: Servers, clients, guests and (if present) OT or IoT devices are separated<br>3: Traffic between segments and outgoing connections from servers are restricted to what is needed and reviewed | | |
| 7.3 | Secure remote access (e.g., VPN or Zero Trust Network Access) is implemented | • Is remote access provided through secure solutions (VPN or ZTNA)?<br>• Is remote access limited to authorized users and devices? | Show: Remote access configuration<br>2: Remote access only via a secure solution with MFA and for authorized users<br>3: Additionally device checks (e.g., ZTNA, compliance check), access is reviewed regularly | | |
| 7.4 | Network traffic monitoring is performed | • Is network traffic monitored for suspicious activity?<br>• Are intrusion detection or prevention systems used? | Show: Monitoring dashboard, example alert<br>2: Network traffic is monitored for suspicious activity<br>3: Alerts are evaluated and handled, detection rules are maintained | | |
| 7.5 | Wireless networks are securely configured | • Are wireless networks secured with current encryption (e.g., WPA2 or WPA3)?<br>• Is guest Wi-Fi separated from internal networks? | Show: Wi-Fi configuration<br>2: Current encryption, guest Wi-Fi separated<br>3: Enterprise authentication (802.1X), unknown access points are detected | | |
| 7.6 | Network access is restricted to authorized devices | • Is network access restricted to authorized devices (e.g., NAC, 802.1X)?<br>• Are unknown devices detected? | Show: Network access control configuration<br>2: Only known devices get network access<br>3: Unknown devices are detected and blocked automatically | | |
| 7.7 | Email is protected against phishing, sender spoofing and malware | • Are incoming emails filtered for phishing, malicious links and attachments?<br>• Are SPF, DKIM and DMARC configured for the organization's domains (DMARC with an enforcing policy)?<br>• Are external emails marked, and can employees report suspicious emails easily? | Show: Email filter settings, DMARC record (e.g., DNS lookup)<br>2: Filtering active, SPF, DKIM and DMARC configured, external emails marked<br>3: DMARC enforced (quarantine or reject), reports are evaluated, reported emails are analyzed | | |

Domain score:

---

# Domain 8 – Data Protection, Backup & Recovery (critical)

| ID | Control | Guiding questions | Scoring guidance | Score | Evidence / Notes |
| --- | --- | --- | --- | --- | --- |
| 8.1 | Sensitive data is identified and classified | • Is sensitive data identified?<br>• Is a data classification scheme in place and applied? | Show: Classification scheme, overview of sensitive data<br>2: Sensitive data is identified and classified<br>3: Classification is applied in daily work (e.g., labels) and reviewed | | |
| 8.2 | Encryption is used to protect sensitive data based on a defined cryptography policy | • Is a cryptography policy defined (e.g., approved algorithms, key lengths, key management)?<br>• Is sensitive data encrypted at rest and in transit according to this policy?<br>• Are encryption keys managed securely? | Show: Cryptography policy, encryption settings<br>2: Policy defined, sensitive data encrypted at rest and in transit<br>3: Key management is controlled, compliance with the policy is checked | | |
| 8.3 | Secure file transfer mechanisms are used | • Are secure file transfer methods used (e.g., SFTP, secure sharing platforms)?<br>• Are insecure transfer methods prohibited? | Show: Approved transfer methods<br>2: Secure methods are available and used, insecure methods are prohibited<br>3: Use is monitored (e.g., data loss prevention) | | |
| 8.4 | Backup procedures are implemented and tested **[KO]** | • Are backups performed according to the backup policy?<br>• Are restores tested regularly and documented?<br>• Are data in cloud and SaaS services (e.g., Microsoft 365) included in the backup? | Show: Backup report, record of the last restore test<br>2: Backups run as planned, including cloud and SaaS data, restores have been tested<br>3: Regular restore tests with measured duration, also for complete systems | | |
| 8.5 | Backup data is protected from unauthorized access and tampering **[KO]** | • Are backups protected against unauthorized access and ransomware (e.g., offline or immutable copies, separate credentials)?<br>• Is at least one backup copy stored at a separate location? | Show: Backup architecture (offline or immutable copy, credentials)<br>2: At least one offline or immutable copy at a separate location, separate credentials<br>3: Protection is tested (e.g., attack scenario) and monitored | | |
| 8.6 | Files exchanged or archived outside protected systems are encrypted using current algorithms (e.g., AES-256) | • Are files exchanged or archived outside protected systems encrypted?<br>• Are current algorithms used (e.g., AES-256)? | Show: Encryption tool, example of an encrypted exchange<br>2: Files outside protected systems are encrypted with current algorithms<br>3: Use is enforced technically or checked | | |
| 8.7 | Business continuity and disaster recovery plans are documented and tested | • Are critical business processes and IT systems identified, and has management set or confirmed how long they may be unavailable at most and how much data may be lost in the worst case (RTO/RPO)?<br>• Are business continuity and disaster recovery plans documented for these processes and systems?<br>• Are single points of failure of these systems known (e.g., internet connection, firewall, server, power supply), and is it clear how quickly a replacement is available?<br>• Do the plans describe how to recover cleanly after a cyberattack (e.g., fix the cause, change passwords, check systems before they go back into operation)?<br>• Does the organization have its own secured emergency access to its most important systems in case the IT service provider or the person responsible for IT cannot be reached (e.g., an emergency account with securely stored credentials)?<br>• Are the plans tested regularly (e.g., recovery tests, tabletop exercises), and are the results documented?<br>• If you have customers in the financial sector: are your recovery objectives aligned with the requirements of customers for whom your service is critical, and are the plans tested? | Show: Business impact analysis, continuity and recovery plans, overview of single points of failure, test report<br>2: Critical processes with RTO/RPO identified, plans documented and tested at least once<br>3: Plans are tested at least annually, results lead to improvements | | |
| 8.8 | Crisis management and emergency communication are defined | • Is a crisis management team with roles and decision authority defined?<br>• Are emergency communication channels defined that work when primary IT systems are unavailable?<br>• Are contact lists for internal and external parties (e.g., authorities, insurers, key suppliers) current? | Show: Crisis management plan, contact list (printed or offline)<br>2: Crisis team, decision authority and emergency communication defined, contact list current<br>3: Crisis exercise conducted, plan and contacts are reviewed regularly | | |

Domain score:

---

# Domain 9 – Monitoring & Incident Response (critical)

| ID | Control | Guiding questions | Scoring guidance | Score | Evidence / Notes |
| --- | --- | --- | --- | --- | --- |
| 9.1 | Security logs are collected | • Are security logs collected from relevant systems?<br>• Are logs stored centrally and retained for a defined period?<br>• Are audit logs of cloud services (e.g., Microsoft 365) enabled and retained long enough? | Show: Log sources, retention settings<br>2: Logs of relevant systems, including cloud audit logs, are collected centrally and retained<br>3: Completeness of log sources is checked regularly | | |
| 9.2 | Log monitoring is performed | • Are logs monitored?<br>• Is monitoring automated (e.g., SIEM)? | Show: Monitoring tool or SIEM, example evaluation<br>2: Logs are monitored using defined rules<br>3: Monitoring is automated, rules are adapted to new threats (e.g., sudden bursts of automated requests, alerts from decoys such as canary tokens or honeypots) | | |
| 9.3 | Security alerts are reviewed regularly | • Are security alerts reviewed regularly?<br>• Are responsibilities and response times defined? | Show: Alert queue, response times<br>2: Alerts are reviewed regularly by named persons<br>3: Response times defined and met, also outside office hours (e.g., via a service provider) | | |
| 9.4 | Incident response procedures are documented and operational **[KO]** | • Is an incident response procedure documented and known to responsible staff?<br>• Does it cover the most likely cases (e.g., ransomware, compromised email account, payment fraud, very fast automated attacks on internet-facing systems)?<br>• Is it defined in advance who may take systems offline or disconnect them from the internet in an emergency, also outside office hours, and has management accepted that this can briefly interrupt operations ("better briefly offline than compromised")?<br>• Is it known who provides external support in a serious incident (e.g., incident response service provider, hotline of the cyber insurance)?<br>• Has it been tested (e.g., tabletop exercise)? | Show: Incident response plan, record of the last exercise<br>2: Plan documented and known to the responsible persons, it is defined who may take systems offline<br>3: Plan is exercised regularly (e.g., tabletop exercise) and updated | | |
| 9.5 | Security incidents are recorded and investigated | • Are security incidents recorded and investigated?<br>• Are root causes analyzed and lessons learned documented? | Show: Incident log, example analysis<br>2: Incidents are recorded and investigated<br>3: Root causes are analyzed, lessons learned lead to measures | | |
| 9.6 | Incident escalation and reporting paths, including regulatory reporting obligations, are defined | • Are escalation paths defined, including management and external parties?<br>• Are applicable regulatory reporting obligations and deadlines known (e.g., NIS2: early warning within 24 hours, incident notification within 72 hours, final report within one month; Swiss Information Security Act (ISG) for critical infrastructures: report of cyberattacks to the Federal Office for Cybersecurity (BACS) within 24 hours)?<br>• If you manufacture products with digital elements (hardware or software) for the EU market: are the reporting obligations of the EU Cyber Resilience Act known (since 11 September 2026: actively exploited vulnerabilities and severe incidents, early warning within 24 hours, notification within 72 hours)?<br>• Is it defined who decides whether an event is a security incident and must be reported, and who reports to authorities and how?<br>• Are data protection notification obligations known (e.g., Swiss FADP: notification to the FDPIC as soon as possible; GDPR: within 72 hours)?<br>• If you have customers in the financial sector: are deadlines and channels for notifying them of incidents defined, and can you support them in handling incidents? | Show: Overview of escalation and notifications (who, when, to whom)<br>2: Escalation paths, notification obligations and deadlines (e.g., NIS2, ISG, data protection) are known, responsibilities defined<br>3: Notification process is practiced, report templates are prepared | | |

Domain score:

---

# Domain 10 – Continuous Improvement

| ID | Control | Guiding questions | Scoring guidance | Score | Evidence / Notes |
| --- | --- | --- | --- | --- | --- |
| 10.1 | Security reviews are conducted periodically | • Are security reviews conducted at defined intervals?<br>• Are the results documented? | Show: Last security review with results<br>2: Reviews take place at defined intervals and are documented<br>3: Results lead to tracked measures | | |
| 10.2 | Security audits or assessments are performed | • Are internal or external security audits performed?<br>• Are findings tracked? | Show: Audit report, list of findings<br>2: Audits or assessments are performed, findings are recorded<br>3: Findings are tracked to closure, independent audits take place periodically | | |
| 10.3 | Vulnerabilities are identified through regular assessments, and reported vulnerabilities are handled | • Are vulnerability scans or penetration tests conducted regularly?<br>• Are findings remediated?<br>• Is there a process for receiving and handling vulnerability reports from external parties (e.g., security contact, vulnerability disclosure policy)?<br>• If you manufacture products with digital elements for the EU market: are the vulnerability handling requirements of the EU Cyber Resilience Act known (e.g., coordinated vulnerability disclosure, security updates, software bill of materials)?<br>• If you have customers in the financial sector: can you support them in resilience and penetration tests (e.g., participation in threat-led penetration tests)? | Show: Latest scan or penetration test report, security contact<br>2: Vulnerability scans at least quarterly, findings are remediated, reports from third parties can be received<br>3: Remediation deadlines are measured, regular penetration tests, published security contact (e.g., security.txt) | | |
| 10.4 | Improvement actions are tracked | • Are improvement actions tracked with owners and deadlines?<br>• Is progress reported? | Show: Action list with status<br>2: Improvement actions have owners and deadlines<br>3: Progress is reported to management regularly | | |
| 10.5 | Security awareness training is provided to employees and management | • Do all employees receive security awareness training, including new employees when they join?<br>• Do members of management receive cybersecurity training (e.g., as required by NIS2 Art. 20(2))?<br>• Are phishing simulations conducted, and is participation tracked?<br>• Does the training cover AI-supported attacks such as convincing phishing emails and deepfakes? | Show: Training records, including management<br>2: All employees and management are trained at least annually<br>3: Phishing simulations, role-specific training (e.g., finance, IT) and measured results | | |
| 10.6 | Security metrics or KPIs are evaluated | • Are security metrics or KPIs defined?<br>• Are they evaluated and reported? | Show: Overview of metrics<br>2: Security metrics are defined and evaluated<br>3: Metrics have target values and lead to decisions | | |

Domain score:

---

# Domain 11 – AI Security (if applicable; critical when applicable)

This domain applies as soon as AI systems are developed, operated or used, including AI services such as AI assistants or chat tools used by employees. Control 11.7 is not applicable if no AI agents or AI integrations with access to company data or systems are used.

| ID | Control | Guiding questions | Scoring guidance | Score | Evidence / Notes |
| --- | --- | --- | --- | --- | --- |
| 11.1 | AI systems are identified and inventoried, with defined owners | • Are AI systems and AI services in use identified and inventoried?<br>• Are AI functions in existing software (e.g., assistants in office or CRM software), browser extensions and AI agents included?<br>• Does each AI system have a defined owner? | Show: AI inventory (including AI services used by employees and AI functions in existing software)<br>2: AI systems and services in use are inventoried, each has an owner<br>3: Inventory is updated when new tools are introduced, unapproved use is detected | | |
| 11.2 | AI security risks are assessed | • Are AI-specific risks assessed (e.g., data leakage, prompt injection, model manipulation)?<br>• Does the assessment consider that AI can be manipulated through content it processes (e.g., emails, websites or documents with hidden instructions)?<br>• Are regulatory requirements (e.g., EU AI Act) considered?<br>• If the organization develops or operates its own AI applications (e.g., a chatbot on its website): are they tested against AI-specific attacks before going live and after changes (e.g., based on the OWASP GenAI LLM Top 10 2026 or, for AI agents, the OWASP Top 10 for Agentic Applications 2026)? | Show: AI risk assessment, test results for own AI applications<br>2: AI-specific risks (e.g., data leakage, prompt injection) are assessed, regulatory requirements considered, own AI applications are tested before going live<br>3: Assessment is repeated for new use cases and changes, own AI applications are retested after changes | | |
| 11.3 | AI usage policies and security controls are defined and implemented | • Are AI usage policies defined and communicated?<br>• Are technical guardrails and access controls implemented for AI systems?<br>• Are access rights to company data reviewed and cleaned up before AI assistants with access to this data are introduced?<br>• Are employees trained in the safe use of AI tools (in the EU, Art. 4 of the EU AI Act also requires measures to support AI literacy)? | Show: AI usage policy, guardrail and access settings, training records<br>2: Policy defines allowed tools and data, access is controlled, employees are trained<br>3: Technical safeguards (e.g., data loss prevention, restricted connectors) enforce the policy, access rights are reviewed before AI assistants are introduced | | |
| 11.4 | AI systems are monitored for security events and unexpected behavior | • Are AI systems monitored for security events?<br>• Is unexpected behavior detected and reviewed?<br>• Do logs show who used which AI system and, where legally permitted, which inputs and outputs were processed?<br>• Are usage and cost limits defined so that misuse and unexpected consumption are noticed? | Show: AI monitoring or audit logs<br>2: Use and security events of AI systems are logged and monitored<br>3: Unexpected behavior is detected and evaluated systematically | | |
| 11.5 | AI security incidents are investigated | • Are AI-related security incidents recorded and investigated?<br>• Does the incident process cover AI-specific cases (e.g., confidential data entered into an AI tool, a manipulated AI agent)? | Show: Incident records related to AI<br>2: AI incidents are part of the incident process<br>3: Lessons learned lead to adjustments of AI policies and controls | | |
| 11.6 | AI security is included in management reporting and continuous improvement | • Is AI security included in management reporting?<br>• Is AI security part of continuous improvement activities? | Show: Management report with an AI section<br>2: AI security is part of management reporting<br>3: AI security has its own objectives and metrics within continuous improvement | | |
| 11.7 | AI agents and AI integrations have only the access rights they need, and critical actions require human approval | • Are AI agents or AI integrations with access to company data or systems used at all? If not, this control is not applicable (N/A).<br>• Which actions can AI agents, assistants or integrations perform on their own (e.g., send emails, change files, trigger payments)?<br>• Do they use their own accounts with limited, task-specific rights instead of administrator or personal accounts with broad access?<br>• Do critical actions (e.g., payments, mass emails, deleting data, changes to systems) require human approval?<br>• Are approvals limited to actions that are really critical, so that they are checked carefully and not confirmed out of habit?<br>• Are only approved connectors, plugins and extensions used, and can an agent be stopped quickly? | Show: Overview of AI agents and integrations with their rights, approval settings<br>2: Rights are limited to the task, critical actions require approval, only approved connectors are used<br>3: Rights are reviewed regularly, agents use short-lived, task-specific credentials where possible, agent actions are logged, agents can be stopped immediately | | |
| 11.8 | AI services and AI providers are assessed before use | • Is it checked before use whether the provider uses entered data for training, where and for how long data is stored and who can access it?<br>• Are business versions with contractual data protection used for company data instead of free consumer versions?<br>• Are certifications or attestations of the provider considered (e.g., ISO/IEC 27001, ISO/IEC 42001, BSI C5 or AIC4)?<br>• If AI models are downloaded and run locally (e.g., freely available open-weight models): are they obtained only from trusted sources and approved before use? | Show: Provider assessment, contract or terms of use, data processing agreement, list of approved AI services and models<br>2: AI services are approved only after checking data use, storage location and contract; locally operated models come from trusted sources<br>3: Providers are reviewed periodically and when terms change | | |
| 11.9 | AI-generated results are reviewed by people before they are used for important decisions, published or put into production | • Is it defined which AI results must be reviewed by a person (e.g., contracts, customer communication, published content, program code, decisions about people)?<br>• Is it clear that responsibility for a result stays with the person who uses it?<br>• Is AI-generated program code reviewed and tested like other code before it is used? | Show: Rules for reviewing AI results, examples of reviews<br>2: Review requirements are defined and known, responsibility is clear<br>3: Compliance is checked in samples, errors found lead to adjustments of the rules | | |

Domain score:

---

# Result Summary

| Domain                                | Critical | Score |
| ------------------------------------- | -------- | ----- |
| 1. Business & Security Governance     | Yes      |       |
| 2. Risk Management                    |          |       |
| 3. Security Policies & Processes      |          |       |
| 4. Identity & Access Management       | Yes      |       |
| 5. Infrastructure Security            |          |       |
| 6. Endpoint Security                  |          |       |
| 7. Network Security                   |          |       |
| 8. Data Protection, Backup & Recovery       | Yes      |       |
| 9. Monitoring & Incident Response     | Yes      |       |
| 10. Continuous Improvement            |          |       |
| 11. AI Security (if applicable)       | Yes      |       |

Overall ACP score:  
ACP maturity level:  
Knock-out control scored 0: ☐ No ☐ Yes (ID: )  
