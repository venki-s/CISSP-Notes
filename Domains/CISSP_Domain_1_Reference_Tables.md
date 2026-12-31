# CISSP Domain 1 — Reference Tables

Companion to the [main Domain 1 notes](CISSP_Domain_1_Security_and_Risk_Management.md). Read the main notes in order; open the linked table when you need the source, purpose, step details or a comparison.

**How to use:** Recall named **ordered steps** in sequence. Understand **conceptual flows** and recognize **components** without treating them as a sequence. Source/framework identifies the issuer, standard or methodology, not necessarily a regulator. This is based on Dion’s exam cues and the [ISC2 exam outline](https://www.isc2.org/certifications/cissp/cissp-certification-exam-outline), not a guaranteed list of questions.

Each topic begins with the concise revision table where applicable. Detailed tables below retain the original definitions, step purposes and examples without shortening.

## 1.1 Professional ethics

[Back to main notes — 1.1 Professional ethics](CISSP_Domain_1_Security_and_Risk_Management.md#11-professional-ethics)

### Ethical canons

Recall the canons in order; they are duties, not a workflow.

| Description | Source / framework | Purpose | Canons |
|---|---|---|---|
| **Four ethical canons** (1.1) | ISC2 Code of Ethics | Guide professional conduct (recall order). | **PAPA:** 1. Protect society and public trust; 2. Act honorably and legally; 3. Provide diligent, competent service to principals; 4. Advance and protect the profession. |

#### ISC2 Code of Ethics

| Canon | Application in practice |
|---|---|
| I | Evaluate societal impact, safeguard public welfare and recommend appropriate controls. |
| II | Be honest about security limitations and breaches, own mistakes, and comply with applicable requirements. |
| III | Maintain competence, avoid conflicts of interest and deliver reliable, high-quality service to principals. |
| IV | Share knowledge, mentor others, promote ethical conduct and contribute to the cybersecurity profession. |

## 1.2 Information security concepts

[Back to main notes — 1.2 Information security concepts](CISSP_Domain_1_Security_and_Risk_Management.md#12-information-security-concepts)

### Five security properties

Five pillars of information security (ISC2 objective 1.2). Recognize which property is at risk in a scenario.

| Property | Unique purpose | Typical safeguard or mechanism |
|---|---|---|
| **Confidentiality** | Prevent unauthorized disclosure (reading). | Encryption and access controls. |
| **Integrity** | Prevent or detect unauthorized modification. | Hashing, access restrictions and change management. |
| **Availability** | Make information and services accessible to authorized users when needed. | Redundancy, resilience and recovery. |
| **Authenticity** | Establish that subject, source or data is genuine. | Identification and authentication; digital signatures where appropriate. |
| **Non-repudiation** | Provide evidence linking an action or message to its originator. | Digital signatures with trustworthy identity binding and key protection. |

## 1.3 Security governance

[Back to main notes — 1.3 Security governance](CISSP_Domain_1_Security_and_Risk_Management.md#13-security-governance)

### Governance and planning

Conceptual flows — top-down security, planning horizons and due care/due diligence.

| Description | Source / framework | Purpose | Logical flow |
|---|---|---|---|
| **Top-down security governance** (1.3) | Organizational governance; senior management | Align security with organizational goals. | Senior management directs and approves policy → middle management translates it into standards and procedures → personnel implement. |
| **Security planning** (1.3) | Organizational governance | Break long-term strategy into achievable work. | **Strategic** (3–5 years) → **Tactical** (~1 year) → **Operational** (1–3 months). Timeframes are Dion's examples.<br>**Additional detail:** **Strategic** — Modernize the organization's payroll platform securely over five years.<br>**Tactical** — Migrate payroll to a secure cloud platform over the next year.<br>**Operational** — Configure access controls and test backup restoration for the migration. |
| **Due care and due diligence** (1.3) | Governance and professional responsibility | Act responsibly and keep safeguards effective. | Identify obligations → research and assess (due diligence) → implement reasonable safeguards (due care) → review and improve (due diligence).<br>**Additional detail:** 1. Identify the requirement — Provide continuous guard coverage at facility access points.<br>2. **Due diligence — Research** — Evaluate and select a qualified guard company.<br>3. **Due care — Protect** — Deploy the guards to fulfill the requirement.<br>4. **Due diligence — Maintain** — Verify coverage, train guards and improve procedures after incidents. |

#### Aligning security with business objectives

| Plan | Dion's timeframe | Unique purpose | Payroll example |
|---|---|---|---|
| **Strategic** | **3–5 years** | Long-term vision and business-aligned security goals. | Modernize the organization's payroll platform securely over five years. |
| **Tactical** | **About 1 year (9–12 months)** | Medium-term projects and milestones to achieve strategic goals. | Migrate payroll to a secure cloud platform over the next year. |
| **Operational** | **1–3 months** | Short-term activities that deliver a tactical plan. | Configure access controls and test backup restoration for the migration. |

### Organizational roles

Recognition only — compare the unique responsibilities in each group.

| Role group | Unique responsibilities |
|---|---|
| **Executives** | **Chief Executive Officer (CEO)** — overall executive accountability; **Chief Financial Officer (CFO)** — financial strategy and funding; **Chief Information Officer (CIO)** — IT vision/strategy; **Chief Information Security Officer (CISO)** — security strategy/program direction; **Board/committee** — governance oversight. |
| **Security roles** | **Security Manager** — program, people, budget; **Security Officer** — coordinate and maintain program implementation; **Security Analyst** — detect, analyze and respond; **Security Engineer** — design, build, integrate and test technical safeguards. |
| **Data roles** | **Data Owner** — classification and required protection; **Data Custodian** — implement and maintain protection; **Data Steward** — advise on data meaning, quality and permitted use. |
| **System roles** | **Information System Owner** — one system’s life cycle; **Administrator** — operate and maintain system; **Auditor** — independently verify compliance; **User** — authorized use. |

### Governance frameworks

Recognize publisher, purpose and components; not sequential steps.

| Description | Source / framework | Purpose | Components and recognition cues |
|---|---|---|---|
| **IT governance** | ISACA (formerly Information Systems Audit and Control Association) — [COBIT](https://www.isaca.org/resources/cobit) (Control Objectives for Information and Related Technology) | Align IT with business needs. | Governance: **Evaluate, Direct, Monitor (EDM)**.<br>Management: plan, build, run and monitor. Governance directs; management executes. |
| **COBIT 5 principles** | ISACA — COBIT 5 (Dion's edition) | Recognize enterprise IT governance principles. | **1. Meet stakeholder needs** — deliver value;<br>**2. Cover enterprise end to end** — organization-wide scope;<br>**3. Apply a single integrated framework** — align standards;<br>**4. Enable a holistic approach** — combine people, process and technology;<br>**5. Separate governance from management** — direction vs execution.<br>COBIT 2019 has different principle sets; not process steps.<br>**Payroll example:** **1. Meet stakeholder needs** — Measure whether employees receive the correct amount on time.<br>**2. Cover the enterprise end to end** — Review the entire process from hiring through bank transfer.<br>**3. Apply a single integrated framework** — Map security standards and audit requirements to one set of approval rules.<br>**4. Enable a holistic approach** — Combine policies, trained approvers and software that blocks self-approval.<br>**5. Separate governance from management** — The board sets risk limits and reviews results. Management runs approval checks. |
| **Internal control** | [COSO Internal Control—Integrated Framework](https://www.coso.org/internal-control), Committee of Sponsoring Organizations of the Treadway Commission | Effective internal control, including Sarbanes–Oxley Act (SOX) Section 404 financial reporting. | **Control environment** — tone and responsibility;<br>**Risk assessment** — identify what could go wrong;<br>**Control activities** — safeguards;<br>**Information and communication** — share necessary information;<br>**Monitoring activities** — verify controls stay effective.<br>**Additional detail:** **1. Control environment** — Assign responsibility for accurate payroll.<br>**2. Risk assessment** — Assess the risk of salary payment redirection.<br>**3. Control activities** — Require independent approval of bank account changes.<br>**4. Information and communication** — Notify employees when bank details change.<br>**5. Monitoring activities** — Review missing approvals and follow up on exceptions. |
| **Federal Risk and Authorization Management Program (FedRAMP)** (1.3) | [U.S. Federal Government](https://www.fedramp.gov/2026/agencies/use/) — additional official-outline framework | Reusable security assessment and monitoring for federal cloud services. | Cloud service certification supplies evidence; agencies authorize their systems. Recognize purpose only. |

#### COSO — Internal Control Framework

| Component | Unique responsibility | Payroll example |
|---|---|---|
| **1. Control environment** | Establish ethics, accountability and leadership expectations. | Assign responsibility for accurate payroll. |
| **2. Risk assessment** | Identify and assess risks to objectives. | Assess the risk of salary payment redirection. |
| **3. Control activities** | Implement controls to address risks. | Require independent approval of bank account changes. |
| **4. Information and communication** | Share relevant information with the right people. | Notify employees when bank details change. |
| **5. Monitoring activities** | Check whether controls remain effective and address deficiencies. | Review missing approvals and follow up on exceptions. |

### Control standards

Distinguish the control guidance, catalog, baselines and assessment publications.

| Description | Source / framework | Purpose | Key distinctions |
|---|---|---|---|
| **Information security controls** | [ISO/IEC 27002:2022](https://www.iso.org/standard/75652.html) | Control selection and implementation guidance. | Four themes: **Organizational, People, Physical, Technological**. Guidance, not ISMS certification. |
| **Control catalog, baselines and assessment** | NIST SP 800-53 series | Distinguish selecting, tailoring and evaluating controls. | [**800-53**](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — catalog of controls; [**800-53B**](https://csrc.nist.gov/pubs/sp/800/53/b/final) — baselines; **800-53A** — assessment procedures.<br>**Additional detail:** **[SP 800-53, Revision 5](https://csrc.nist.gov/pubs/sp/800/53/r5/final) · Catalog** — Apply [AC-5 (Separation of Duties)](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf#page=63) by assigning requests and approvals to different people.<br>**[SP 800-53B](https://csrc.nist.gov/pubs/sp/800/53/b/final) · Baselines** — Estimate the harm if salary records were altered.<br>**[SP 800-53A](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final) · Assessment** — Verify that a test account cannot approve its own change. |

#### NIST SP 800-53 — Control selection and assessment

| Publication | Question it answers | Payroll example |
|---|---|---|
| **[SP 800-53, Revision 5](https://csrc.nist.gov/pubs/sp/800/53/r5/final) · Catalog** | Which controls exist? Browse **20 families**, including Access Control (AC) and Incident Response (IR). | Apply [AC-5 (Separation of Duties)](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf#page=63) by assigning requests and approvals to different people. |
| **[SP 800-53B](https://csrc.nist.gov/pubs/sp/800/53/b/final) · Baselines** | Where to start? System impact determines the **low, moderate or high** security baseline. The **privacy baseline** applies across impact levels. | Estimate the harm if salary records were altered. |
| **[SP 800-53A](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final) · Assessment** | How do we verify effectiveness? **Examine, interview and test.** | Verify that a test account cannot approve its own change. |

## 1.4 Laws, regulations and industry standards

[Back to main notes — 1.4 Laws, regulations and industry standards](CISSP_Domain_1_Security_and_Risk_Management.md#14-laws-regulations-and-industry-standards)

### Compliance and export controls

Conceptual flows and the Wassenaar category emphasized by Dion.

| Description | Source / framework | Purpose | Flow or recognition cue |
|---|---|---|---|
| **Compliance management** (1.4) | Applicable laws, regulations, contracts and standards | Meet and demonstrate applicable requirements. | Identify obligations → apply safeguards → demonstrate compliance → monitor. |
| **Export/import controls** (1.4) | Applicable national authorities; [Wassenaar Arrangement](https://www.wassenaar.org/control-lists/) informs national dual-use export controls | Prevent unauthorized controlled transfers. | Identify item, end user, destination and use → obtain approvals/licenses if necessary → apply administrative, technical and physical safeguards. |
| **Wassenaar — Category 5** (1.4) | Participating governments; national export controls | Recognize technology export categories emphasized by Dion. | **Part 1** — telecommunications equipment and technology; **Part 2** — information security, including controlled cryptographic technology. Dion emphasizes telecommunications, cryptography and cyber weapons as export-control concerns; cyber weapons are not exclusively Category 5 Part 2. No need to recall other categories. |

#### Determining compliance requirements

| Step | Security responsibility |
|---|---|
| **1. Identify obligations** | Identify the industry, data type, applicable laws, regulations, standards and contractual terms. Consider all relevant jurisdictions for international contracts. |
| **2. Apply safeguards** | Translate the obligations into appropriate security controls and business processes. |
| **3. Demonstrate compliance** | Maintain evidence: security policies, plans, procedures, assessments and audit records. |

#### Export and import controls (EX/IM)

| Before a transfer | What to check |
|---|---|
| Identify | Classify the item, destination, end user and intended use. |
| Obtain approval | Check exporting/importing countries' rules, obtain necessary licenses and consult applicable authorities if uncertain. |
| Implement controls | Administrative (approvals, contracts), technical (access restrictions) and physical (shipment, facility restrictions). |

#### Wassenaar Arrangement

| [Category](https://www.wassenaar.org/control-lists/) | Remember |
|---|---|
| **5, Part 1** | **Telecommunications** equipment and technology. |
| **5, Part 2** | **Information security**, including controlled encryption products. |

### PCI DSS requirements

**Source:** Payment Card Industry Security Standards Council (PCI SSC). **Purpose:** Protect payment account data. Recognize six goals and the 12 high-level requirements. Sub-requirements are not a memorization priority.

| Goal | Requirement / unique purpose |
|---|---|
| **Secure networks and systems** | **1** — Install and maintain network security controls (e.g., firewalls).<br>**2** — Harden system components, including changing default passwords. |
| **Protect account data** | **3** — Protect stored account data.<br>**4** — Protect cardholder data in transit over open, public networks using strong cryptography. |
| **Manage vulnerabilities** | **5** — Protect systems and networks against malware.<br>**6** — Develop and maintain secure systems and software. |
| **Control access** | **7** — Restrict access by business need-to-know.<br>**8** — Identify and authenticate users.<br>**9** — Restrict physical access to cardholder data. |
| **Monitor and test** | **10** — Log and monitor access to systems and cardholder data.<br>**11** — Regularly test security of systems and networks. |
| **Maintain a security policy** | **12** — Support information security with organization-wide policies and programs. |

### PCI DSS assessment and validation

Learn ARRM in sequence; distinguish assessment, reporting and merchant validation. Apply actual brand/acquirer rules for obligations.

| Description | Source / framework | Purpose | Flow or key distinctions |
|---|---|---|---|
| **PCI DSS ongoing compliance — ARRM** (1.4) | [Payment Card Industry Data Security Standard (PCI DSS)](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council (PCI SSC) | Maintain payment security. | **Assess** — inventory all locations where account data is stored, processed or transmitted, including backups, logs, archives and interfaces; assess the CDE and systems affecting its security.<br>**Remediate** — prioritize findings by severity, fix gaps, securely remove unnecessary stored data and retest.<br>**Report** — document original findings and fixes honestly, even when resolved before submission; submit the required ROC or SAQ and supporting evidence.<br>**Monitor and maintain** — verify controls remain effective during daily operations and after changes. |
| **PCI DSS assessment workflow** (1.4) | PCI SSC; applicable payment brand/acquirer | Validate and report compliance. | Confirm scope → assess requirements → complete Report on Compliance (ROC) or Self-Assessment Questionnaire (SAQ) → submit documentation → address remaining findings. |
| **Account data** | PCI DSS | Identify scope and prevent prohibited storage. | **Cardholder Data (CHD)** — includes Primary Account Number (PAN); protect stored data. **Sensitive Authentication Data (SAD)** — security code, full track data, Personal Identification Number (PIN)/PIN block; generally no storage after authorization, even encrypted. |
| **Compliance reporting** | PCI DSS and payment brands | Use the required validation method. | **ROC** — detailed Report on Compliance; **SAQ** — Self-Assessment Questionnaire where eligible. **Qualified Security Assessor (QSA)** — qualified PCI assessor. |
| **Merchant levels** | Dion’s course / Mastercard example; brand-specific rules apply | Recognize which validation is normally required. | **1:** over 6 million transactions — ROC;<br>**2:** over 1 million through 6 million across all channels — generally SAQ; some SAQ forms require assessor validation;<br>**3:** over 20,000 through 1 million e-commerce transactions — generally SAQ;<br>**4:** remaining merchants — generally SAQ.<br>Apply brand/acquirer rules; validation obligations and assessor requirements vary. |

#### Assessment methods

| Method | How to verify | Payment terminal example |
|---|---|---|
| **Examine** | Review documents, settings, screenshots or logs. | Read the inspection log. |
| **Observe** | Watch people, systems or controls in action. | Watch the cashier check for tampering. |
| **Interview** | Ask staff to explain the process. | Ask how to report a broken seal. |

#### Merchant levels and validation

| Report | Purpose |
|---|---|
| **Report on Compliance (ROC)** | Formal, detailed assessment report documenting compliance with applicable requirements; required for Level 1 merchants under the usual validation model. |
| **Self-Assessment Questionnaire (SAQ)** | Standardized self-assessment and reporting method for eligible merchants and service providers. It is not automatically an independent assessment. |

#### Merchant levels and validation — Level

| Level | Transaction volume | Typical annual validation |
|---|---|---|
| **1** | Over **6,000,000** across all channels | Report on Compliance (ROC); assessor requirements are set by the payment brand. |
| **2** | **1,000,001–6,000,000** across all channels | Self-Assessment Questionnaire (SAQ); some forms require assessor validation. |
| **3** | **20,001–1,000,000** e-commerce transactions | Self-Assessment Questionnaire (SAQ) if validation is required. |
| **4** | All remaining merchants | Self-Assessment Questionnaire (SAQ) if validation is required. |

#### Ongoing compliance and assessment — detailed explanation

**ARRM (Dion’s memory aid)** — Assess → Remediate → Report → Monitor and maintain. The [PCI DSS Quick Reference Guide](https://www.pcisecuritystandards.org/document_library/) describes ongoing compliance:
1. **Assess** — First confirm scope: inventory all locations where payment data is stored, processed or transmitted (including backups, logs, archives and interfaces). Assess the CDE and systems that affect its security against applicable requirements.
2. **Remediate** — Prioritize findings by severity, fix control gaps, remove unnecessary stored data securely and retest.
3. **Report** — Document original findings and fixes honestly, even when resolved before submission. Submit the required ROC or SAQ and supporting evidence to the requesting party.
4. **Monitor and maintain** — Verify controls remain effective and compliant during daily operations and after changes.

### Basel II banking framework

Recognize the three pillars of banking capital and risk management; not steps.

| Description | Source / framework | Purpose | Pillars |
|---|---|---|---|
| **Banking risk and capital** | Basel II — Basel Committee on Banking Supervision (BCBS) | Link bank capital to credit, market and operational risk. | **1. Minimum capital** — Maintain; **2. Supervisory review** — Verify; **3. Market discipline** — Disclose (pillars, not steps).<br>**Additional detail:** **1. Minimum capital requirements** — Bank holds capital to absorb losses from loan defaults, market changes and system failures.<br>**2. Supervisory review** — Regulator reviews the bank's risk management and capital.<br>**3. Market discipline** — Bank publishes risk exposure and capital adequacy so investors can assess its financial health. |

#### Three pillars — Maintain → Verify → Disclose

| Pillar | Purpose | Banking example |
|---|---|---|
| **1. Minimum capital requirements** | **Maintain** adequate capital against relevant risks. | Bank holds capital to absorb losses from loan defaults, market changes and system failures. |
| **2. Supervisory review** | **Verify** that risk management and capital adequacy are appropriate. | Regulator reviews the bank's risk management and capital. |
| **3. Market discipline** | **Disclose** risk and capital information to promote transparency. | Bank publishes risk exposure and capital adequacy so investors can assess its financial health. |

### Intellectual property and licensing

#### Intellectual property (IP) and licensing

| Example: republishing a copyrighted Jason Dion training video | What it means |
|---|---|
| Upload it and name Jason Dion as the creator. | Attribution only; no permission. |
| Obtain the copyright holder's authorization to republish it. | Permission; follow any license conditions, including attribution if required. |

## 1.5 Investigation types and requirements

[Back to main notes — 1.5 Investigation types and requirements](CISSP_Domain_1_Security_and_Risk_Management.md#15-investigation-types-and-requirements)

### Investigation types

Recognize the investigation focus (not an ordered process).

| Investigation | Unique purpose |
|---|---|
| **Administrative** | Internal policy violation. |
| **Criminal** | Suspected violation of criminal law. |
| **Civil** | Dispute between parties seeking a remedy. |
| **Regulatory** | Compliance with a law or regulation. |

### Investigation evidence handling

Conceptual flow; preserve chain of custody throughout.

| Description | Source / framework | Purpose | Logical flow |
|---|---|---|---|
| **Investigation evidence handling** (1.5) | NIST [SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final); applicable legal procedures | Preserve reliable evidence. | Preserve and collect → verify copies → explain findings. Document chain of custody throughout (conceptual flow). |

## 1.6 Security policies, standards, procedures and guidelines

[Back to main notes — 1.6 Security policies, standards, procedures and guidelines](CISSP_Domain_1_Security_and_Risk_Management.md#16-security-policies-standards-procedures-and-guidelines)

### Security document types

Recognize the policy, standard, baseline, procedure and guideline distinctions and policy scope.

| Description | Source / framework | Purpose | Unique purposes |
|---|---|---|---|
| **Security documentation hierarchy** (1.6) | Senior management and organizational governance | Translate business needs into requirements. | **Policy** — mandatory direction/why; **Standard** — mandatory what; **Baseline** — minimum approved configuration; **Procedure** — how; **Guideline** — recommended rather than mandatory.<br>**Additional detail:** **Policy — Why** — Protect patient information in accordance with the Health Insurance Portability and Accountability Act (HIPAA).<br>**Standard — What** — Require a Web Application Firewall (WAF), access control and server hardening.<br>**Baseline — Minimum** — Approved hardened web-server configuration used as the starting point for new servers.<br>**Procedure — How** — Steps for configuring the WAF and restricting access.<br>**Guideline — Recommended approach** — Recommended secure approach for transferring records to an archive server. |
| **Security policy types** (1.6) | Organizational governance | Match policy scope to the issue. | **Organizational** — enterprise-wide; **Issue-specific** — a particular topic or function; **System-specific** — system requirements and rules.<br>**Additional detail:** **Organizational policy** (enterprise-wide) — Define who is accountable for information security across the organization.<br>**Issue-specific policy** (functional) — Incident reporting and response expectations.<br>**System-specific policy** — Who may administer the healthcare web server and what access restrictions apply. |

#### Security document hierarchy

| Document | Unique purpose | Healthcare web server example |
|---|---|---|
| **Policy — Why** | High-level, mandatory management direction: what must be achieved and why. | Protect patient information in accordance with the Health Insurance Portability and Accountability Act (HIPAA). |
| **Standard — What** | Mandatory, consistent requirements to satisfy the policy. | Require a Web Application Firewall (WAF), access control and server hardening. |
| **Baseline — Minimum** | Approved minimum security controls or configuration required by a standard. Stronger controls may be added. | Approved hardened web-server configuration used as the starting point for new servers. |
| **Procedure — How** | Detailed, step-by-step instructions to implement a requirement consistently. | Steps for configuring the WAF and restricting access. |
| **Guideline — Recommended approach** | Flexible best-practice advice where mandatory requirements or procedures do not specify how to proceed. | Recommended secure approach for transferring records to an archive server. |

#### Three types of security policies

| Policy type | Scope | Example |
|---|---|---|
| **Organizational policy** (enterprise-wide) | Overall security objectives, governance and roles/responsibilities. | Define who is accountable for information security across the organization. |
| **Issue-specific policy** (functional) | A particular issue or activity affecting the organization. | Incident reporting and response expectations. |
| **System-specific policy** | A particular information system, component or device. | Who may administer the healthcare web server and what access restrictions apply. |

### Documentation lifecycle and exceptions

Understand the logical flow, rather than a formally numbered standard.

| Description | Source / framework | Purpose | Logical flow |
|---|---|---|---|
| **Security documentation life cycle** (1.6) | Organizational policy and governance | Keep requirements effective. | Develop → implement → verify → review and maintain.<br>**Additional detail:** **Develop** — Write the password policy and standard.<br>**Implement** — Configure password settings and inform staff.<br>**Verify** — Check that systems enforce the settings.<br>**Review and maintain** — Revise the password standard when security needs change. |
| **Waivers and exceptions** (1.6) | Organizational governance and authorized risk owner | Control approved exceptions. | Document requirement, rationale, risk and compensating safeguards → authorized approval → record scope, expiry and review. Cannot override legal obligations. |

#### Security documentation lifecycle

| Activity | Purpose | Password policy example |
|---|---|---|
| **Develop** | Define requirements from business and legal needs using clear, consistent, trusted templates. | Write the password policy and standard. |
| **Implement** | Communicate and apply requirements consistently. | Configure password settings and inform staff. |
| **Verify** | Assess or audit actual controls. | Check that systems enforce the settings. |
| **Review and maintain** | Schedule reviews, maintain revision history and update when requirements change. | Revise the password standard when security needs change. |

## 1.7 Business continuity requirements

[Back to main notes — 1.7 Business continuity requirements](CISSP_Domain_1_Security_and_Risk_Management.md#17-business-continuity-requirements)

### Contingency planning and BIA

Know the two NIST sequences; understand the ISO organization-wide BIA flow.

| Description | Source / framework | Purpose | Steps or conceptual flow |
|---|---|---|---|
| **Information system contingency planning** | NIST [SP 800-34 Rev. 1](https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final) | Restore systems after disruption. | **1. Develop the policy statement** — Secure management support. Define scope, authority, roles, resources, backup frequency and storage. Schedule training, tests and reviews. Specify who may activate the plan and authorize emergency payments.<br>**2. Conduct the Business Impact Analysis (BIA)** — Assess how disruption affects critical processes over time. Identify dependencies, recovery priorities and targets. Identify the database, approvers and bank connection needed to meet the payment cutoff.<br>**3. Identify preventive controls** — Patch servers, install fire suppression and use an Uninterruptible Power Supply (UPS) until the generator starts.<br>**4. Create contingency strategies** — Choose backups, redundancy, alternate suppliers and communication paths based on recovery targets. Replicate data across regions, keep separate backups and arrange a second bank connection.<br>**5. Develop the Information System Contingency Plan (ISCP)** — Specify **who acts, when and how**. Include contacts, activation criteria, escalation and recovery procedures. Notify the team, restore payroll, reconcile payments and resume normal operations.<br>**6. Conduct Testing, Training and Exercises (TT&E)** — Test recovery, train staff and rehearse the plan. Record gaps and corrective actions in an after-action report. Simulate a regional outage and check whether payments reach the bank on time.<br>**7. Maintain the plan** — Review periodically and after significant changes. Update contacts, dependencies and procedures. Revise and retest the transfer procedure after switching banks. |
| **System-level Business Impact Analysis (BIA)** | NIST SP 800-34 (step 2 above) | Determine recovery dependencies and priorities. | **1. Determine business processes and recovery criticality.** A delay past the bank cutoff could push salaries to the next business day.<br>**2. Identify resources and dependencies.** Payroll needs approved records, authorized staff, the database and bank connection.<br>**3. Prioritize system recovery.** Restore the database before the payment application; defer the reporting dashboard. |
| **Organization-wide BIA** (1.7) | [ISO/TS 22317](https://www.iso.org/standard/79000.html) — International Organization for Standardization (ISO) | Set business recovery priorities. | Scope and assess → prioritize and map dependencies → set recovery objectives → obtain executive approval. Concise course flow, not official numbered steps. |

#### Seven steps in NIST contingency planning

| [Step](https://nvlpubs.nist.gov/nistpubs/legacy/sp/nistspecialpublication800-34r1.pdf#page=27) | Key decision or action | Payroll example |
|---|---|---|
| **1. Develop the policy statement** | Secure management support. Define scope, authority, roles, resources, backup frequency and storage. Schedule training, tests and reviews. | Specify who may activate the plan and authorize emergency payments. |
| **2. Conduct the Business Impact Analysis (BIA)** | Assess how disruption affects critical processes over time. Identify dependencies, recovery priorities and targets. | Identify the database, approvers and bank connection needed to meet the payment cutoff. |
| **3. Identify preventive controls** | Reduce outage likelihood or impact. | Patch servers, install fire suppression and use an Uninterruptible Power Supply (UPS) until the generator starts. |
| **4. Create contingency strategies** | Choose backups, redundancy, alternate suppliers and communication paths based on recovery targets. | Replicate data across regions, keep separate backups and arrange a second bank connection. |
| **5. Develop the Information System Contingency Plan (ISCP)** | Specify **who acts, when and how**. Include contacts, activation criteria, escalation and recovery procedures. | Notify the team, restore payroll, reconcile payments and resume normal operations. |
| **6. Conduct Testing, Training and Exercises (TT&E)** | Test recovery, train staff and rehearse the plan. Record gaps and corrective actions in an after-action report. | Simulate a regional outage and check whether payments reach the bank on time. |
| **7. Maintain the plan** | Review periodically and after significant changes. Update contacts, dependencies and procedures. | Revise and retest the transfer procedure after switching banks. |

#### Organization-wide BIA (ISO/TS 22317)

| Activity | Purpose |
|---|---|
| **Scope and assess** | Identify critical products, services and activities; assess the impact of disruption over time. |
| **Prioritize and map dependencies** | Determine what must recover first and identify the people, systems, resources and external services needed. |
| **Set recovery objectives** | Establish acceptable downtime and data loss; identify recovery capability gaps. |
| **Obtain executive approval** | Present priorities, targets and gaps to senior management for approval. |

#### Three steps in NIST’s system-level BIA — detailed explanation

1. **Identify mission or business processes and assess recovery criticality.** A delay that crosses the bank cutoff could push salaries to the next business day.
2. **Identify required resources and dependencies.** Payroll needs approved records, authorized staff, the database and a connection to the bank.
3. **Prioritize system recovery.** Restore the database before the payment application. Defer the reporting dashboard.

### Recovery targets

Recognize the difference between RPO, RTO and MTD.

| Description | Source / framework | Purpose | Key distinctions |
|---|---|---|---|
| **Recovery targets** (1.7) | NIST SP 800-34 / BIA | Limit downtime and data loss. | **Recovery Point Objective (RPO)** — acceptable data loss (look backward); **Recovery Time Objective (RTO)** — target system restoration time (look forward); **Maximum Tolerable Downtime (MTD)** — maximum interruption the business can tolerate.<br>**Additional detail:** **Recovery Point Objective (RPO)** — How much recent data can we lose?<br>**Recovery Time Objective (RTO)** — How soon must the system be available? **2 hours** — restore the system by **12:00**.<br>**Maximum Tolerable Downtime (MTD)** — How long can the business process be interrupted? **3 hours** — resume payroll by **13:00**, allowing an hour for reconciliation after a noon restoration. |

#### Recovery targets

| Measure | Question | Example target |
|---|---|---|
| **Recovery Point Objective (RPO)** | How much recent data can we lose? | **15 minutes** — recover records through at least **09:45**. |
| **Recovery Time Objective (RTO)** | How soon must the system be available? | **2 hours** — restore the system by **12:00**. |
| **Maximum Tolerable Downtime (MTD)** | How long can the business process be interrupted? | **3 hours** — resume payroll by **13:00**, allowing an hour for reconciliation after a noon restoration. |

## 1.8 Personnel security policies

[Back to main notes — 1.8 Personnel security policies](CISSP_Domain_1_Security_and_Risk_Management.md#18-personnel-security-policies)

### Personnel lifecycle

Conceptual hiring, onboarding, transfer and termination flows.

| Description | Source / framework | Purpose | Logical flow |
|---|---|---|---|
| **Candidate screening and hiring** (1.8) | Organizational personnel policy; applicable employment/privacy law | Verify candidate suitability. | **Job description** — Define minimum and preferred knowledge, skills, attributes and responsibilities before recruiting.<br>**Screen and interview** — Ask job-related questions; verify résumé, references and qualifications. Use consistent criteria to assess suitability.<br>**Background investigation** — Perform lawful, role-appropriate checks (e.g., employment history, criminal records or other checks relevant to trusted positions). |
| **Personnel security life cycle** (1.8) | Organizational personnel security policy | Manage access throughout employment. | Onboard (approve access) → transfer (adjust access) → terminate (revoke promptly, retrieve assets, rotate shared credentials, remind of obligations).<br>**Additional detail:** **Onboarding** — Complete required screening and agreements, provide security awareness training, obtain policy acknowledgement, then authorize only required access.<br>**Transfer / role change** — Review access; revoke privileges from the former role and grant only those needed for the new role. Prevent privilege accumulation.<br>**Voluntary termination** — Revoke system and facility access at the agreed effective departure time, following termination policy.<br>**Involuntary termination** — Coordinate with Human Resources (HR) and security; revoke access immediately at the approved termination point, before or alongside notification as appropriate. |

### Personnel security principles

Recognition only — distinguish permissions, information and responsibilities.

| Control | Unique purpose |
|---|---|
| **Separation of Duties (SoD)** | Divide sensitive responsibilities across different people. |
| **Least privilege** | Grant only minimum permissions needed. |
| **Need-to-know** | Grant access only to specifically required information. |

## 1.9 Risk management concepts

[Back to main notes — 1.9 Risk management concepts](CISSP_Domain_1_Security_and_Risk_Management.md#19-risk-management-concepts)

### Risk management and assessment

Recall FRAME–ASSESS–RESPOND–MONITOR and the NIST SP 800-30 assessment steps in order. Assessment identifies risk; management decides treatment.

| Description | Source / framework | Purpose | Ordered steps |
|---|---|---|---|
| **Risk management** | National Institute of Standards and Technology (NIST) [SP 800-39](https://csrc.nist.gov/pubs/sp/800/39/final) | Manage risk within tolerance. | **1. Frame** — strategy, context and tolerance.<br>**2. Assess** — identify risks; estimate likelihood and impact.<br>**3. Respond** — choose treatment.<br>**4. Monitor** — check effectiveness and changes.<br>**FARM**; Frame guides the whole cycle. |
| **Risk assessment** | NIST [SP 800-30 Rev. 1](https://csrc.nist.gov/pubs/sp/800/30/r1/final) | Support informed management decisions. | **1. Prepare** — purpose, scope, approach.<br>**2. Conduct** — identify and evaluate risks.<br>**3. Communicate and share results** — report to decision-makers.<br>**4. Maintain** — update the assessment as risk changes. |
| **Conduct a risk assessment** (step 2 above) | NIST SP 800-30 | Determine the level of each risk. | Threat source → threat event → vulnerabilities and predisposing conditions → likelihood → impact → risk.<br>**Additional detail:** **Threat source** — Storm; for an adversary, consider capability, intent and targeting.<br>**Vulnerability** — Payroll server has no backup power.<br>**Predisposing condition** — Site is in a storm-prone region.<br>**Likelihood** — Chance of an outage and resulting payroll disruption, considering controls.<br>**Impact** — Delayed salaries and disruption of dependent services. |

#### Four risk management activities

| Activity | Purpose |
|---|---|
| **Frame** | Set the risk strategy, context, priorities and tolerance. |
| **Assess** | Identify threats and vulnerabilities; estimate likelihood and impact. |
| **Respond** | Choose and implement a risk response. |
| **Monitor** | Verify effectiveness and compliance; reassess as risks change. |

#### Risk assessment

| Step | Purpose |
|---|---|
| 1. **Prepare** | Define assessment purpose, scope and approach. |
| 2. **Conduct** | Identify threats and vulnerabilities; evaluate likelihood and impact. |
| 3. **Communicate and share results** | Report findings to management. |
| 4. **Maintain** | Monitor risks and update the assessment. |

### Risk analysis and responses

Recognize risk analysis methods, quantitative formulas and treatment options.

| Description | Source / framework | Purpose | Key distinctions |
|---|---|---|---|
| **Risk responses** | NIST SP 800-39; course terminology | Decide how to handle risk. | **Mitigate** — reduce risk through controls; **Transfer/share** — shift/share consequences (e.g., insurance); **Avoid** — eliminate risky activity; **Accept** — knowingly retain risk; **Deter** — discourage undesirable actions (a mitigation technique). Authorized management accepts residual risk.<br>**Additional detail:** **Mitigation (reduction)** — Install backup power.<br>**Transfer (assignment)** — Purchase insurance.<br>**Deterrence** — Display a login warning banner.<br>**Avoidance** — Do not deploy an unnecessary internet-facing server.<br>**Acceptance** — Accept remaining outage risk after safeguards. |
| **Risk analysis methods** | CISSP risk management concepts | Choose an estimation method. | **Qualitative** — Quick prioritization using expert judgment and defined categories; useful when monetary data is limited.<br>**Quantitative** — Estimate measurable frequency and financial loss; compare safeguard costs and benefits. Expected annual monetary loss.<br>**Hybrid** — Combine qualitative ranking with quantitative estimates where reliable data exists. Prioritized risks and selected financial estimates.<br>**Delphi technique** — anonymous expert estimates in repeated rounds to reduce bias. |
| **Quantitative risk calculations** | CISSP risk management concepts | Compare expected loss and safeguard benefit. | **Asset Value (AV)** × **Exposure Factor (EF)** = **Single Loss Expectancy (SLE)**; SLE × **Annualized Rate of Occurrence (ARO)** = **Annualized Loss Expectancy (ALE)**. Net annual benefit = ALE before − ALE after − annual safeguard cost. Threat × vulnerability is conceptual; evaluate likelihood and impact.<br>**Additional detail:** **Asset Value (AV)** — Monetary value, including relevant replacement, restoration and business costs.<br>**Exposure Factor (EF)** — Proportion lost per incident.<br>**Annualized Rate of Occurrence (ARO)** — Expected incidents/year (once in 4 years = 0.25). |

#### Risk analysis methods

| Method | When to use | Output |
|---|---|---|
| **Qualitative** | Quick prioritization using expert judgment and defined categories; useful when monetary data is limited. | Low, moderate, high. |
| **Quantitative** | Estimate measurable frequency and financial loss; compare safeguard costs and benefits. | Expected annual monetary loss. |
| **Hybrid** | Combine qualitative ranking with quantitative estimates where reliable data exists. | Prioritized risks and selected financial estimates. |

#### Risk responses

| Response | Unique purpose | Example |
|---|---|---|
| **Mitigation (reduction)** | Reduce likelihood or impact. | Install backup power. |
| **Transfer (assignment)** | Shift specified financial loss or contractual responsibility. | Purchase insurance. |
| **Deterrence** | Discourage harmful action; a form of mitigation. | Display a login warning banner. |
| **Avoidance** | Stop or do not undertake the activity creating the risk. | Do not deploy an unnecessary internet-facing server. |
| **Acceptance** | Make an informed decision to retain risk within authorized limits. | Accept remaining outage risk after safeguards. |

#### Likelihood and impact matrix

| Likelihood ↓ / Impact → | Very low (1) | Low (2) | Moderate (3) | High (4) | Very high (5) |
|---|:---:|:---:|:---:|:---:|:---:|
| **Very high (5)** | 🟨 5 | 🟧 10 | 🟧 15 | 🟥 20 | 🟥 25 |
| **High (4)** | 🟨 4 | 🟨 8 | 🟧 12 | 🟧 16 | 🟥 20 |
| **Moderate (3)** | 🟩 3 | 🟨 6 | 🟨 9 | 🟧 12 | 🟧 15 |
| **Low (2)** | 🟩 2 | 🟨 4 | 🟨 6 | 🟨 8 | 🟧 10 |
| **Very low (1)** | 🟩 1 | 🟩 2 | 🟩 3 | 🟨 4 | 🟨 5 |

### Control selection and assessment

Compare control types, security/privacy assessment methods and the assessment process. Know SP 800-53A steps in order.

| Description | Source / framework | Purpose | Steps or recognition cues |
|---|---|---|---|
| **Control categories** | CISSP control concepts | How controls work. | **Administrative** — policy/process; **Technical/logical** — system enforcement; **Physical** — protect physical access/assets.<br>**Additional detail:** **Administrative (soft/process)** — Configuration standards; manual log review.<br>**Technical (logical)** — Identity and Access Management (IAM); firewalls. |
| **Control functions** | CISSP control concepts | What controls achieve. | **Directive** — guide behavior; **Deterrent** — discourage; **Preventive** — stop; **Detective** — discover; **Corrective** — fix; **Recovery** — restore; **Compensating** — alternative protection when a primary control is unavailable or insufficient. One control can serve multiple functions.<br>**Additional detail:** **Deterrent** — Warning sign or login banner.<br>**Preventive** — Deny unauthorized access.<br>**Detective** — Door alarm or log review.<br>**Corrective** — Guard removes an intruder.<br>**[Compensating](https://csrc.nist.gov/glossary/term/compensating_security_control)** — Gateway enforces Multi-Factor Authentication (MFA) for a legacy application that cannot support it directly.<br>**Directive** — Policy mandates incident reporting.<br>**Recovery** — Restore a server from backup. |
| **Security and privacy control assessment** | NIST [SP 800-53A Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final) | Verify control implementation, effectiveness and compliance. | **1. Prepare** — objectives and scope.<br>**2. Develop assessment plan** — approved plan and test criteria.<br>**3. Conduct** — assess controls and record findings.<br>**4. Analyze results** — evaluate findings and recommend remediation.<br>**PDCA** (Dion: Privacy Drives Continuous Assessment), not Plan–Do–Check–Act. |
| **Control assessment methods** | NIST SP 800-53A; PCI DSS | Obtain evidence. | **Examine** — inspect evidence; **Interview** — ask personnel; **Test (NIST)** — exercise controls; **Observe (PCI DSS)** — watch activities or conditions.<br>**Additional detail:** **Examine** — Review documents, settings, screenshots or logs. Read the inspection log.<br>**Observe** — Watch people, systems or controls in action. Watch the cashier check for tampering.<br>**Interview** — Ask staff to explain the process. Ask how to report a broken seal.<br>**Additional detail:** **Examine** — Review the approval audit log.<br>**Interview** — Ask who can approve bank changes.<br>**Test** — Verify that the system blocks self-approval. |
| **Security vs privacy assessment** | NIST SP 800-53A | Decide which safeguards to assess. | **Security Control Assessment (SCA)** — verify security controls; **Privacy Control Assessment (PCA)** — verify privacy controls. For PTA and PIA see the privacy flow above. |
| **Privacy assessment** (1.9) | Organizational privacy requirements; NIST [SP 800-122](https://csrc.nist.gov/pubs/sp/800/122/final) (PII guidance), SP 800-53A (control assessment) | Identify privacy risks and verify safeguards. | **Privacy Threshold Analysis (PTA)** — screen for Personally Identifiable Information (PII) and decide if a PIA is needed → **Privacy Impact Assessment (PIA)** — assess harm if required → implement controls → **Privacy Control Assessment (PCA)** — verify effectiveness → remediate, retest, monitor.<br>**Additional detail:** **[Security Control Assessment (SCA)](https://csrc.nist.gov/glossary/term/security_control_assessment)** — Verify security control implementation and effectiveness. Check that self-approval of bank changes is blocked.<br>**[Privacy Threshold Analysis (PTA)](https://www.aphis.usda.gov/privacy/pta-pia-sorn)** — Screen for PII and decide whether a Privacy Impact Assessment is required. Will a new report include employees' account numbers?<br>**[Privacy Impact Assessment (PIA)](https://csrc.nist.gov/glossary/term/privacy_impact_assessment)** — Assess likelihood and severity of harm to individuals from personal data processing. Could exposing those numbers lead to fraud?<br>**[Privacy Control Assessment (PCA)](https://csrc.nist.gov/glossary/term/privacy_control_assessment)** — Verify privacy controls work and meet regulatory and policy requirements. Are account numbers hidden from managers in screens and exports? |

#### Three control categories — how they work

| Category | Unique characteristic | Example |
|---|---|---|
| **Administrative (soft/process)** | Policies, procedures and people-based processes. | Configuration standards; manual log review. |
| **Technical (logical)** | Technology-enforced safeguards. | Identity and Access Management (IAM); firewalls. |
| **Physical** | Protect people, facilities and equipment. | Locks, alarms, guards. |

#### Seven control functions — what they do

| Function | Unique purpose | Example |
|---|---|---|
| **Deterrent** | Discourage unauthorized action. | Warning sign or login banner. |
| **Preventive** | Stop unauthorized action before it occurs. | Deny unauthorized access. |
| **Detective** | Identify unauthorized activity. | Door alarm or log review. |
| **Corrective** | Correct a detected problem. | Guard removes an intruder. |
| **[Compensating](https://csrc.nist.gov/glossary/term/compensating_security_control)** | Provide comparable protection when the required control cannot be implemented as specified. | Gateway enforces Multi-Factor Authentication (MFA) for a legacy application that cannot support it directly. |
| **Directive** | Instruct people to follow required behavior. | Policy mandates incident reporting. |
| **Recovery** | Restore data, systems or operations. | Restore a server from backup. |

#### Security and privacy control assessment process

| Step | Unique purpose |
|---|---|
| 1. **Prepare** | Define assessment objectives and scope. |
| 2. **Develop the assessment plan** | Create and approve the plan and objective test criteria. |
| 3. **Conduct** | Assess controls and document findings. |
| 4. **Analyze results** | Evaluate findings and recommend corrective actions. |

#### Conducting the assessment

| Method | How evidence is obtained | Example |
|---|---|---|
| **Examine** | Inspect documentation, logs and configurations. | Review the approval audit log. |
| **Interview** | Ask staff about the control or process. | Ask who can approve bank changes. |
| **Test** | Exercise a control and compare actual with expected results. | Verify that the system blocks self-approval. |

#### Security and privacy control assessment process — detailed explanation

**Memory aid (Dion):** Privacy Drives Continuous Assessment (PDCA) — **Prepare → Develop → Conduct → Analyze**. Different from the Plan–Do–Check–Act cycle.

### Continuous monitoring

Recall SP 800-137's six steps; distinguish the strategy elements and related measurement standard.

| Description | Source / framework | Purpose | Steps or recognition cues |
|---|---|---|---|
| **Information Security Continuous Monitoring (ISCM)** | NIST [SP 800-137](https://csrc.nist.gov/pubs/sp/800/137/final) | Monitor risk and all controls, not just logs. | **1. Define** — strategy based on tolerance.<br>**2. Establish** — scope, method, frequency, metric.<br>**3. Implement** — collect evidence.<br>**4. Analyze and report** — evaluate and communicate.<br>**5. Respond** — act on authorized decisions.<br>**6. Review and update** — improve the program. |
| **Monitoring strategy** | NIST SP 800-137 | Plan monitoring. | **Scope** — what; **Method** — how; **Frequency** — how often; **Metric** — measurement.<br>**Additional detail:** **Scope** — Internet-facing servers.<br>**Method** — Scans and manual validation.<br>**Frequency** — Daily, and after major changes.<br>**Metric** — Percentage of servers without overdue critical patches. |
| **Information security performance measurement** | [ISO/IEC 27004](https://www.iso.org/standard/64120.html) | Evaluate ISMS performance. | Monitoring, measurement, analysis and evaluation; recognize purpose only. |

#### Monitoring strategy

| Element | Question | Patch-management example |
|---|---|---|
| **Scope** | What is monitored? | Internet-facing servers. |
| **Method** | How is it assessed? | Scans and manual validation. |
| **Frequency** | How often? | Daily, and after major changes. |
| **Metric** | How is effectiveness measured? | Percentage of servers without overdue critical patches. |

#### Six-step monitoring cycle (NIST SP 800-137)

| Step | Purpose |
|---|---|
| 1. **Define** | Set the monitoring strategy based on risk tolerance. |
| 2. **Establish** | Determine scope, methods, frequency and metrics. |
| 3. **Implement** | Collect monitoring data. |
| 4. **Analyze and report** | Evaluate and communicate findings. |
| 5. **Respond** | Act on authorized risk decisions. |
| 6. **Review and update** | Improve the monitoring program. |

### Risk management frameworks

Know RMF's seven steps in order; recognize NIST CSF components, tiers and functions, ISO 27001 clause purposes, ISO 31000 principles and COSO ERM. For NIST control publications and ISO 27002 see [Control standards](#control-standards).

| Description | Source / framework | Purpose | Steps or recognition cues |
|---|---|---|---|
| **Risk Management Framework (RMF)** | NIST [SP 800-37 Rev. 2](https://csrc.nist.gov/pubs/sp/800/37/r2/final) | Manage security/privacy risk across the system life cycle. | 1. **Prepare** — Establish risk strategy, responsibilities and common controls.<br>2. **Categorize** — Rate the impact of loss of Confidentiality, Integrity and Availability (CIA) as low, moderate or high.<br>3. **Select** — Select and tailor security/privacy controls based on risks, impact and requirements.<br>4. **Implement** — Deploy controls and document implementation.<br>5. **Assess** — Verify controls are correctly implemented and effective.<br>6. **Authorize** — Authorizing Official (AO) decides whether residual risk is acceptable and whether to authorize operation.<br>7. **Monitor** — Track risk, changes and control effectiveness; revisit earlier steps when needed. |
| **Cybersecurity Framework (CSF) 2.0** | NIST [CSF 2.0](https://doi.org/10.6028/NIST.CSWP.29) | Define cybersecurity outcomes. | **Govern** — strategy and oversight;<br>**Identify** — assets and risks;<br>**Protect** — safeguards;<br>**Detect** — discover events;<br>**Respond** — manage incidents;<br>**Recover** — restore services.<br>CSF 1.1 (Dion) has five functions, without separate Govern. The functions operate together.<br>**Additional detail:** **Govern (2.0)** — Assign payroll ownership.<br>**Identify** — Inventory payroll systems.<br>**Protect** — Access control, training, patching, backups.<br>**Detect** — Alert on an abnormal salary transfer.<br>**Respond** — Suspend the transfer and notify the bank.<br>**Recover** — Restore payroll and reconcile payments. |
| **CSF structure and tiers** | NIST CSF 2.0 | Describe outcomes, rigor and gaps. | **Core** — outcomes; **Tiers** — rigor; **Profiles** — current and target outcomes.<br>**1 Partial** — ad hoc; **2 Risk Informed** — approved but inconsistent; **3 Repeatable** — consistent organization-wide; **4 Adaptive** — improve from lessons and threats. Not mandatory maturity stages. |
| **Information Security Management System (ISMS)** | [ISO/IEC 27001:2022](https://www.iso.org/standard/27001) (ISO / International Electrotechnical Commission) | Certifiable ISMS requirements. | Clauses **4 Context** — scope; **5 Leadership** — management commitment; **6 Planning** — risk assessment/treatment; **7 Support** — resources; **8 Operation** — operate controls; **9 Performance evaluation** — measure and audit; **10 Improvement** — correct and improve.<br>Know the flow and purpose, not detailed clause numbers. |
| **Risk management principles** | ISO 31000:2018 | Create and protect value. | **Integrated** — embed in business;<br>**Structured and comprehensive** — systematic;<br>**Customized** — fit organization;<br>**Inclusive** — involve stakeholders;<br>**Dynamic** — adapt;<br>**Best available information** — use evidence;<br>**Human and cultural factors** — account for behavior;<br>**Continual improvement** — learn and improve. |
| **Enterprise Risk Management (ERM)** | [COSO ERM](https://www.coso.org/enterprise-risk-management) | Integrate risk with strategy and performance. | **Governance and culture** — oversight and conduct;<br>**Strategy and objective-setting** — align goals and appetite;<br>**Performance** — assess, prioritize and respond to risks;<br>**Review and revision** — evaluate and adjust;<br>**Information, communication and reporting** — share risk information. |
| **Enterprise risk management process** (1.9) | [ISO 31000:2018](https://www.iso.org/standard/31000) | Manage any type of risk to create and protect value. | Scope, context and criteria → identify → analyze → evaluate → treat. Communication, monitoring, review and reporting throughout. |

#### Risk management frameworks

| Framework or standard | Unique purpose |
|---|---|
| **NIST Risk Management Framework (RMF)** | Manage system and organizational security/privacy risk through control assessment and authorization. |
| **NIST Cybersecurity Framework (CSF)** | Describe and communicate desired cybersecurity outcomes. |
| **ISO/IEC 27001** | Requirements for a certifiable ISMS. |
| **ISO/IEC 27002** | Guidance for selecting and implementing information security controls. |
| **ISO 31000** | Guidance for managing all types of organizational risk. |
| **COSO Enterprise Risk Management (ERM)** — Committee of Sponsoring Organizations of the Treadway Commission | Integrate enterprise risk with governance, strategy and performance. |
| **Sherwood Applied Business Security Architecture (SABSA)** | Trace security architecture to business objectives. |

#### NIST Cybersecurity Framework (CSF)

| Component | Question answered |
|---|---|
| **Core** | What outcomes should we achieve? Functions → categories → subcategories. |
| **Tiers** | How rigorously do we govern and manage cybersecurity risk? |
| **Organizational Profiles** | Where are we now (current) and where do we want to be (target)? |

#### NIST Cybersecurity Framework (CSF) — Tier

| Tier | Unique characteristic |
|---|---|
| **1 · Partial** | Ad hoc and reactive. |
| **2 · Risk Informed** | Risk practices are approved but inconsistently applied. |
| **3 · Repeatable** | Formal, consistent organization-wide practices. |
| **4 · Adaptive** | Continually adapt using lessons and emerging threats. |

#### NIST Cybersecurity Framework (CSF) — Function

| Function | Unique purpose | Example |
|---|---|---|
| **Govern (2.0)** | Set strategy, policy, responsibility and oversight. | Assign payroll ownership. |
| **Identify** | Understand assets, business functions, data flows and risks. | Inventory payroll systems. |
| **Protect** | Safeguard assets and data. | Access control, training, patching, backups. |
| **Detect** | Discover and analyze security events. | Alert on an abnormal salary transfer. |
| **Respond** | Contain/manage incidents and communicate. | Suspend the transfer and notify the bank. |
| **Recover** | Restore services and communicate recovery. | Restore payroll and reconcile payments. |

#### ISO/IEC 27001:2022 and ISO/IEC 27002:2022

| Standard | Purpose |
|---|---|
| **[ISO/IEC 27001](https://www.iso.org/standard/27001)** | Certifiable requirements for establishing, implementing, maintaining and improving an Information Security Management System (ISMS) to protect CIA and manage risk. |
| **[ISO/IEC 27002](https://www.iso.org/standard/75652.html)** | Guidance on information security controls; not a standalone certification standard. |

#### ISO/IEC 27001:2022 and ISO/IEC 27002:2022 — Clause

| Clause | Unique purpose |
|---|---|
| **4 · Context** | Define context and scope. |
| **5 · Leadership** | Management commitment and policy. |
| **6 · Planning** | Risk assessment and treatment planning. |
| **7 · Support** | Resources and competence. |
| **8 · Operation** | Implement and operate controls. |
| **9 · Performance evaluation** | Measure and audit effectiveness. |
| **10 · Improvement** | Correct deficiencies and improve. |

#### International Organization for Standardization (ISO) 31000:2018

| Principle | Meaning |
|---|---|
| **Integrated** | Embed risk management in business activities. |
| **Structured and comprehensive** | Systematic and consistent approach. |
| **Customized** | Tailored to the organization. |
| **Inclusive** | Involve relevant stakeholders. |
| **Dynamic** | Adapt to changing risks. |
| **Best available information** | Use evidence while recognizing uncertainty. |
| **Human and cultural factors** | Consider behavior and culture. |
| **Continual improvement** | Learn from experience. |

#### Committee of Sponsoring Organizations of the Treadway Commission (COSO)

| Five components | Unique purpose |
|---|---|
| **Governance and culture** | Oversight, responsibilities and expected conduct. |
| **Strategy and objective-setting** | Align objectives with risk appetite. |
| **Performance** | Assess/prioritize risks and choose responses. |
| **Review and revision** | Evaluate performance and adjust the approach. |
| **Information, communication and reporting** | Share risk information with stakeholders. |

### SABSA architecture

Recall four lifecycle stages and six layers/viewpoints, not every matrix cell.

| Description | Source / framework | Purpose | Lifecycle or architecture layers |
|---|---|---|---|
| **Security architecture life cycle** (1.9) | [Sherwood Applied Business Security Architecture (SABSA)](https://sabsa.org/sabsa-executive-summary/) | Trace security design to business needs. | **1. Strategy & Planning** — business requirements.<br>**2. Design** — security architecture.<br>**3. Implement** — build and deploy.<br>**4. Manage & Measure** — operate, evaluate and feed back into planning. |
| **Security architecture layers** | SABSA | Trace business needs into design. | **Contextual** — Business: business needs and risks.<br>**Conceptual** — Architect: security objectives and principles.<br>**Logical** — Designer: technology-independent design.<br>**Physical** — Builder: architecture and technology.<br>**Component** — Tradesman: products and configuration.<br>**Service Management** — Manager: operate and improve.<br>Matrix questions: What, Why, How, Who, Where, When. Learn layers and viewpoints; they are not the four life-cycle steps. |

#### Sherwood Applied Business Security Architecture (SABSA)

| Layer | Viewpoint | Unique purpose |
|---|---|---|
| **Contextual** | Business | Business needs, scope and risks. |
| **Conceptual** | Architect | Security strategy and objectives. |
| **Logical** | Designer | Technology-independent security design. |
| **Physical** | Builder | Architecture and technologies. |
| **Component** | Tradesman | Specific products and configurations. |
| **Service Management** | Manager | Operate and improve security services. |

## 1.10 Threat modeling

[Back to main notes — 1.10 Threat modeling](CISSP_Domain_1_Security_and_Risk_Management.md#110-threat-modeling)

### Threat modeling methods

NIST draft SP 800-154 (data-centric), PASTA (business-driven simulation) and OCTAVE Allegro (information assets and containers). Know the sequences; recognize alternative methods and starting perspectives.

| Description | Source / framework | Purpose | Steps or recognition cues |
|---|---|---|---|
| **Data-centric threat modeling** | NIST draft [SP 800-154](https://csrc.nist.gov/pubs/sp/800/154/ipd) | Model threats to specific data and control gaps. | **1. Identify and characterize system and data** — scope and data flows.<br>**2. Select attack vectors** — plausible ways data could be compromised.<br>**3. Characterize security controls** — map safeguards to vectors.<br>**4. Analyze the model** — identify gaps and remaining risk.<br>**Payroll example:** Trace employee bank details from portal to payment file; select a fraudulent help-desk change request as a threat scenario; map identity verification and independent approval to the threat; check whether the help desk enforces the same approvals as the portal. |
| **Process for Attack Simulation and Threat Analysis (PASTA)** | [PASTA methodology](https://versprite.com/resources/blog/what-is-pasta-threat-modeling/) | Link business objectives, threats and impact. | **1. Define objectives** — business goals.<br>**2. Define technical scope** — systems and boundaries.<br>**3. Application decomposition** — data flows and trust boundaries.<br>**4. Threat analysis** — identify threats.<br>**5. Vulnerability and weakness analysis** — identify weaknesses.<br>**6. Attack modeling and simulation** — validate plausible scenarios.<br>**7. Risk analysis and management** — prioritize treatment by business impact.<br>**Payroll example:** 1. **Define objectives** — Pay the right employee on time.<br>2. **Define technical scope** — Include the portal, help desk system and payment service.<br>3. **Application decomposition** — Trace the data flow from request to approval and mark trust boundaries.<br>4. **Threat analysis** — A fraudster could impersonate an employee to redirect pay.<br>5. **Vulnerability and weakness analysis** — A help desk request can proceed without independent approval.<br>6. **Attack modeling and simulation** — Walk through a fictitious request to see whether the controls would stop it.<br>7. **Risk analysis and management** — Weigh likelihood and financial harm, prioritize fixes and assign an owner. |
| **Operationally Critical Threat, Asset, and Vulnerability Evaluation (OCTAVE) Allegro** | [Carnegie Mellon Software Engineering Institute (SEI)](https://www.sei.cmu.edu/library/introducing-octave-allegro-improving-the-information-security-risk-assessment-process/) | Assess risk to information assets and their containers. | **Phase 1 — Establish drivers:** 1. Set risk measurement criteria.<br>**Phase 2 — Profile assets:** 2. Profile information assets; 3. Identify asset containers.<br>**Phase 3 — Identify threats:** 4. Identify areas of concern; 5. Develop threat scenarios.<br>**Phase 4 — Identify and mitigate risks:** 6. Identify risks; 7. Analyze risks; 8. Select mitigation approach.<br>**Additional detail:** 1. **Establish drivers** — **1**. Define how to rate harm, such as financial loss or missed paydays.<br>2. **Profile assets** — **2**. Describe the data and its protection needs. **3**. Identify the people, systems and physical records that hold it (its **containers**).<br>3. **Identify threats** — **4**. Flag a concern, such as unchecked changes. **5**. Describe a scenario in which a false request redirects pay.<br>4. **Identify and mitigate risks** — **6**. Identify the risk of missed pay. **7**. Rate it using the criteria from step 1. **8**. Choose a response, such as independent approval. |
| **Threat identification approaches** (1.10) | Threat modeling methodologies | Choose a starting point. | **Attacker-focused** — who and motivation; **Asset-focused** — what needs protection; **System-focused** — where system weaknesses exist.<br>**Additional detail:** **Attacker-focused** — A fraudster wants to divert a salary payment.<br>**Asset-focused** — Unauthorized changes threaten the integrity of employees’ bank details.<br>**System-focused** — The portal checks for a second approval, but the help desk workflow skips it. |
| **Alternative threat modeling methods** (1.10) | [Trike](https://trike.sourceforge.net/home.shtml); [Visual, Agile, and Simple Threat (VAST) modeling](https://sei.cmu.edu/blog/threat-modeling-12-available-methods/) | Recognize alternative methods. | **Trike** — risk-based; map who can do what to assets. **VAST** — scalable Agile threat modeling; separates application and operational models. |

#### Three ways to identify threats

| Focus | Starting question | Payroll example |
|---|---|---|
| **Attacker-focused** | Who might cause harm, and what do they want? | A fraudster wants to divert a salary payment. |
| **Asset-focused** | What is valuable, and what harm could it suffer? | Unauthorized changes threaten the integrity of employees’ bank details. |
| **System-focused** | Where could the software or process fail? | The portal checks for a second approval, but the help desk workflow skips it. |

#### NIST data-centric system threat modeling — detailed explanation

1. **Identify and characterize the system and data.** Trace employee bank details from the payroll portal to the payment file.
2. **Select attack vectors.** Choose plausible ways the data could be compromised, such as a fraudulent change request through the help desk.
3. **Characterize security controls.** Map each vector to safeguards such as identity verification and independent approval.
4. **Analyze the model.** Identify gaps and remaining risk. Does the help desk enforce the same approvals as the portal?

## 1.11 Supply Chain Risk Management (SCRM)

[Back to main notes — 1.11 Supply Chain Risk Management (SCRM)](CISSP_Domain_1_Security_and_Risk_Management.md#111-supply-chain-risk-management-scrm)

### Supply chain management

Understand due diligence throughout acquisition; distinguish supplier assessment methods and standards.

| Description | Source / framework | Purpose | Logical flow or recognition cues |
|---|---|---|---|
| **Supplier risk management** (1.11) | NIST [SP 800-161 Rev. 1](https://csrc.nist.gov/pubs/sp/800/161/r1/upd1/final) — Supply Chain Risk Management (SCRM) guidance | Manage third-party risk. | Set minimum requirements → contract/service levels → verify and reassess suppliers. |
| **Supplier assessment methods** (1.11) | NIST SP 800-161 / SCRM | Verify supplier controls. | **On-site assessment** — Visit the supplier, interview staff and observe actual practices.<br>**Documentation review** — Examine policies, procedures and records, such as incident tickets and notification timestamps.<br>**Third-party audit** — An independent auditor evaluates controls and reports findings. Check which services and dates the audit covers.<br>On-site tells where; third-party tells who. |
| **Supply chain standards** (1.11) | NIST [Interagency Report (IR) 7622](https://csrc.nist.gov/pubs/ir/7622/final); [CNSSD 505](https://archive.dni.gov/files/NCSC/documents/supplychain/CNSSD_505_Final2-891B85C3-.pdf); [ISO 28000](https://www.iso.org/standard/79612.html) | Match the source to the environment. | **NIST IR 7622** — federal information systems; **Committee on National Security Systems Directive (CNSSD) 505** — U.S. national security systems; **ISO 28000** — security management systems, including supply chains, across industries. |

## 1.12 Security awareness

[Back to main notes — 1.12 Security awareness](CISSP_Domain_1_Security_and_Risk_Management.md#112-security-awareness)

### Security awareness program

Understand the ongoing conceptual cycle, not a mandated numbered sequence.

| Description | Source / framework | Purpose | Logical flow |
|---|---|---|---|
| **Security awareness program** (1.12) | Organizational policy; ISC2 objective 1.12 | Build secure behavior. | Set objectives → train → measure effectiveness → review/update content (conceptual loop). |
