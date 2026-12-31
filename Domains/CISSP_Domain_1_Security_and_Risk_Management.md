# CISSP Domain 1 — Security and Risk Management

## Security Management Concepts

*Jason Dion · Section 2 · Lecture 5*

Security management helps an organization meet its goals and maintain client trust. Dion highlights three decisions for the **CISSP exam** — which ethical duty applies, how to balance security with business needs, and who should handle a task or incident.

| Lecture | Topic and notes | What to review |
|---|---|---|
| 6 | [1.1 Code of Ethics](#11-professional-ethics) | Apply the ISC2 canons to a dilemma and consider how the decision affects society. |
| 7 | [1.2 Information security concepts](#12-information-security-concepts) | Apply all five properties — confidentiality, integrity, availability, authenticity and non-repudiation. Dion flags these for detailed study. |
| 8 | [1.3 Business alignment](#aligning-security-with-business-objectives) | Choose safeguards that fit the organization’s goals, culture and operations. |
| 9 | [1.3 Roles and responsibilities](#organizational-roles-and-responsibilities) | Identify who is responsible for a given task or incident. |
| 10 | [1.12 Security awareness](#112-security-awareness) | Explain how an awareness program helps employees protect assets and recognize phishing. |
| 11 | [1.12 Social engineering](#social-engineering-methods) | Recognize how impersonation exploits trust to obtain sensitive information. |
| 12 | [1.8 Personnel security policy](#18-personnel-security-policies) | Follow access decisions from pre-employment screening through post-employment restrictions. |
| 13 | [7.15 Personnel safety and security](CISSP_Domain_7_Security_Operations.md#715-personnel-safety-and-security) | Review employee safety in Domain 7. Dion introduces the topic here. |

## 1.1 Professional ethics

### ISC2 Code of Ethics

*Jason Dion · Section 2 · Lecture 6*

**Ethics** are the moral principles that guide professional conduct and decisions.

**CISSP exam focus (Dion).** Know all four canons and apply them to organizational scenarios. Understand the importance of **integrity and accountability** in ethical decisions.

**Code and preamble.** Maintaining high ethical standards toward society, principals and fellow professionals is a condition of ISC2 certification.

- Members must support and follow the Code. Knowing or intentional violations can lead to peer review and possible certification revocation.
- Members who observe another ISC2 member violating the Code must follow the ethics complaint procedure. Failure to do so may itself breach **Canon IV**.

**PAPA** helps recall the four mandatory canons in order — **P**rotect → **A**ct → **P**rovide → **A**dvance.

| Canon | ISC2 wording | Dion’s memory aid |
|---|---|---|
| I | **Protect** society, the common good, necessary public trust and confidence, and the infrastructure. | Protect everything you are responsible for. |
| II | **Act** honorably, honestly, justly, responsibly, and legally. | Act with good intentions. |
| III | **Provide** diligent and competent service to principals. | Provide your best efforts. |
| IV | **Advance** and protect the profession. | Advance your skills and help others develop theirs. |

**Principals** are the employers or clients you serve. **Principles** are the rules or values that guide your conduct.

All four canons are mandatory. Dion emphasizes that the situation determines which canon applies.

| Canon | Application in practice |
|---|---|
| I | Evaluate societal impact, safeguard public welfare and recommend appropriate controls. |
| II | Be honest about security limitations and breaches, own mistakes, and comply with applicable requirements. |
| III | Maintain competence, avoid conflicts of interest and deliver reliable, high-quality service to principals. |
| IV | Share knowledge, mentor others, promote ethical conduct and contribute to the cybersecurity profession. |

**Dion’s example — Cambridge Analytica.** Before permitting access to users’ personal data, assess the purpose, authorization, consent and societal impact. Protect privacy and challenge unauthorized access (Canon I). The settlement details are background to the ethical scenario.

**Section 2 quiz.** A virus on an internal server could spread and disrupt services others rely on. Preventing wider harm to people and infrastructure points to **Canon I**.

### Applying the canons to a software release

- **I — Public safety.** Escalate a defect that could put patients at risk, even if the release is delayed.
- **II — Honest conduct.** Refuse to report a failed safety test as a pass.
- **III — Competent service.** Bring in a qualified specialist if you lack the expertise to validate the fix.
- **IV — The profession.** Teach peers what the team learned while protecting confidential information.

**Exam cue.** If two canons seem relevant, identify the exact duty the question asks about. The danger to patients points to **I**. Falsifying the test report points to **II**. Learning a new technology to deliver competent service points to **III**. Mentoring other professionals points to **IV**. Failure to follow the ethics complaint procedure may also violate **IV**.

[ISC2 Code of Ethics](https://www.isc2.org/ethics) · [CISSP exam outline](https://www.isc2.org/certifications/cissp/cissp-certification-exam-outline)

## 1.2 Information security concepts

*Jason Dion · Section 2 · Lecture 7*

**CISSP exam focus (Dion).** Understand the purpose of all five [security properties](https://www.isc2.org/certifications/cissp/cissp-certification-exam-outline) and recognize their application in scenarios. Detailed cryptographic mechanisms are taught in later lectures.

### Confidentiality, Integrity and Availability (CIA) triad

| Security property | Purpose | Typical controls | Payroll practice question |
|---|---|---|---|
| **Confidentiality** | Prevent unauthorized disclosure (reading or viewing). | Encrypt data at rest, verify identity and enforce access permissions. | Could someone without permission see salary details? |
| **Integrity** | Prevent or detect unauthorized alteration (including accidental changes). | Compare hashes against a trusted reference, restrict modification rights, and use change and configuration management. | Has anyone changed the approved amount without authorization? |
| **Availability** | Ensure timely access for authorized users and processes. | Redundant network links, denial-of-service protection and recovery capabilities. | Can staff access payroll in time to meet the bank cutoff? |

**DAD (Disclosure, Alteration, Destruction/Deletion).** Unauthorized disclosure violates confidentiality, unauthorized alteration violates integrity, and deletion or disruption that prevents timely access violates availability. A Denial of Service (DoS) attack affects availability even when data remains intact.

**Availability example.** Redundant links between the Demilitarized Zone (DMZ) and internal network reduce outage risk. Also consider dependencies such as authentication servers and administrator workstations needed to restore services. Determine how quickly data must be accessible based on business needs.

### Authenticity and non-repudiation

| Security property | Purpose | Typical mechanism | Payroll practice question |
|---|---|---|---|
| **[Authenticity](https://csrc.nist.gov/glossary/term/authenticity)** | Establish that a subject, source or action is genuine. | Authentication verifies a claimed identity or source. | Did the request to change bank details really come from the employee? |
| **[Non-repudiation](https://csrc.nist.gov/glossary/term/non_repudiation)** | Provide evidence linking an action or message to its originator so they cannot credibly deny it later. | Digital signatures, with trustworthy identity binding and key protection. | If the manager later denies approving the change, what evidence proves the approval? |

**Identification vs. authentication.** Entering a username claims an identity (identification). Providing a password or other authentication factor verifies that claim (authentication). Authenticity is the property of being genuine.

**Exam cue.** Hashing checks whether content changed when compared with a trusted digest. Authentication establishes identity or source. A digital signature can support integrity, authenticity and non-repudiation. If the scenario specifically asks for evidence against later denial, choose **non-repudiation**.

## 1.3 Security governance

### Aligning security with business objectives

*Jason Dion · Section 2 · Lecture 8*

**CISSP exam focus (Dion).** Security supports the business, governance flows from the top down, know the purpose and timeframes of the three security plans, and assess security risks in acquisitions, divestitures and other organizational changes.

**Governance** sets direction and accountability, aligns security with business goals, and guides ethical decisions consistent with laws, regulations and standards. **Compliance** verifies adherence to applicable requirements. Security should enable the business while managing risk and avoiding unnecessary disruption. Select safeguards that fit business objectives, culture and operations.

- **Senior management — Define and approve policy.** Set the security vision, objectives, direction and resources. Business leadership retains overall accountability.
- **Middle management — Translate policy into action.** Develop standards, processes, procedures and other artifacts.
- **Security personnel and staff — Implement and operate.** Put approved requirements into practice and follow them.

**Top-down approach.** Senior management support is essential. Integrate security into change management, the System Development Life Cycle (SDLC), software development and Development and Operations (DevOps), with planning, training, assessments and audits.

| Plan | Dion's timeframe | Unique purpose | Payroll example |
|---|---|---|---|
| **Strategic** | **3–5 years** | Long-term vision and business-aligned security goals. | Modernize the organization's payroll platform securely over five years. |
| **Tactical** | **About 1 year (9–12 months)** | Medium-term projects and milestones to achieve strategic goals. | Migrate payroll to a secure cloud platform over the next year. |
| **Operational** | **1–3 months** | Short-term activities that deliver a tactical plan. | Configure access controls and test backup restoration for the migration. |

**Plan flow.** Strategic goals → Tactical projects → Operational tasks. Operational results contribute toward tactical milestones and strategic goals. Plans should adapt as the business changes.

**Payroll example.** Require a second approver for changes to bank details. Let unaffected payments proceed so a suspicious request won’t delay everyone’s pay.

#### Organizational changes

| Process | Security responsibility |
|---|---|
| **Acquisition** | Evaluate the incoming organization's risks, controls, data and compliance before integration. Align acquired systems and responsibilities with organizational security policies. |
| **Divestiture** | Securely transfer or remove data and systems, revoke unnecessary access, and address retention, legal obligations and shared dependencies. |
| **Governance committee** | Oversee purchases, sales and transitions, review legal and regulatory obligations, and coordinate transfer of roles and responsibilities. |

**Exam cue.** A purchase, sale or organizational restructuring triggers review and update of applicable **strategic, tactical and operational security plans**.

### Organizational roles and responsibilities

*Jason Dion · Section 2 · Lecture 9 and quiz*

**CISSP exam focus (Dion).** Know the responsibilities in four categories — executive, security, data and system roles. Pay particular attention to the **data owner, data custodian and data steward**. Authority and accountability originate with executive leadership, while responsibilities are delegated to specialists.

#### Executive roles

| Role | Main responsibility | Example in a payroll system |
|---|---|---|
| **Chief Executive Officer (CEO)** | Overall business leadership, mission, vision and executive accountability for security. Delegates responsibility while retaining accountability. | Sponsors secure payroll and ensures it meets business and compliance objectives. |
| **Chief Financial Officer (CFO)** | Financial strategy, assets and liabilities, accounting, investment and budgets. | Approves payroll security funding in coordination with security leadership. |
| **Chief Information Officer (CIO)** | Organization-wide information technology and information systems vision and strategy. | Sets the strategy for payroll's technology and cloud migration. |
| **Chief Information Security Officer (CISO)** | Security program vision and strategy, top-down security direction, Governance, Risk and Compliance (GRC), and adequate security resources. | Sets payroll security objectives and works with the CFO to fund safeguards. |
| **Board or committee** | Governance oversight and decisions. May commission specialized working groups (tiger teams or trade study teams) to assess proposals and report costs, resources and feasibility. | Reviews a payroll cloud migration proposal and decides whether to proceed or defer. |

The CISO role may not exist in every organization. The CIO or other leadership can designate someone to oversee the security program.

#### Security roles

| Role | Main responsibility | Example in a payroll system |
|---|---|---|
| **Security Manager (Information System Security Manager, ISSM)** | **Manages the program.** Develops the security program and manages people, budgeting and resources. Acts as liaison to executives and translates technical assessment results into business risk and executive summaries. | Assigns staff and resources to protect payroll and presents findings to leadership. |
| **Security Officer (Information System Security Officer, ISSO)** | **Implements and maintains the program.** Coordinates changes, maintenance, patching and upgrades so they preserve security requirements and the CIA triad. | Sets up quarterly access reviews and follows up on missed reviews. |
| **Security Analyst** | **Detects, analyzes and responds** to threats and attacks. Examines audit logs, system logs and security alerts. | Investigates an alert about an unusual export of salary records. |
| **Security Engineer** | **Builds technical controls.** Defines technical security requirements, researches, designs, integrates, deploys and tests security solutions. | Builds and tests the alert for unusual salary exports. |

**Explicit exam cue (Dion).** Detailed risk analysis, vulnerability assessment and other security assessment reports are normally intended for the **Security Manager**, who interprets findings and communicates the business impact in an executive summary to leadership.

#### Data roles

| Role | Main responsibility | Example in a payroll system |
|---|---|---|
| **Data Owner** | **Decides classification and protection.** Understands the impact of data compromise and is accountable for deciding the required level of protection. Can be an executive or another designated owner. | Classifies salaries as confidential and decides who may export them. |
| **Data Custodian** | **Implements protection.** Performs keyboard-level configuration and maintains the safeguards specified by the owner. | Applies approved export permissions and encrypts payroll backups. |
| **Data Steward** | **Provides subject matter expertise.** Advises the owner and custodian on the data's meaning, quality, appropriate use and protection requirements. | Defines gross and net pay, flags inconsistent records, and advises on privacy requirements for payroll data. |

**Quick recall.** Who may export salary data? The **data owner** decides. What does each field mean, and what privacy requirements apply? The **steward** advises. Who enforces the decision? The **custodian** applies the permissions.

#### System roles

| Role | Main responsibility | Example in a payroll system |
|---|---|---|
| **Information System Owner** (additional role) | **Owns one system's lifecycle** from procurement and development through integration, operation and maintenance. | Ensures the payroll system still meets security requirements after an upgrade. |
| **Administrator** | **Operates and maintains the system.** Uses privileged access (such as administrator or root access), and may also perform data custodian duties. | Installs the payroll application and patches its servers. |
| **Auditor** | **Independently verifies compliance** with security policy and may audit performance or other system metrics. | Compares dated approvals with policy deadlines to verify that each quarterly review took place on time. |
| **User** | **Uses the system** and its data for authorized tasks. | A payroll clerk processes salaries using approved access. |

**Exam cue.** When several roles implement security, identify what they implement. The **manager** manages the program, the **officer** coordinates and operates it, the **engineer** builds technical controls, the **custodian** configures data protection, and the **administrator** operates the system. Job titles and reporting structures vary by organization.

[National Institute of Standards and Technology (NIST) Special Publication 800-18, Revision 1, §1.7.2](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-18r1.pdf#page=12)

### Due care and due diligence

*Jason Dion · Section 3 · Lecture 15*

**CISSP exam focus (Dion).** Know both definitions, distinguish them in scenarios, and understand the implications of failing to exercise reasonable care and diligence.

Both concepts have legal and ethical roots and are applied to security governance. Failure to take reasonable precautions or adequately assess and maintain them may contribute to negligence or liability, depending on the circumstances.

| Concept | What to remember | Payroll example |
|---|---|---|
| **[Due care](https://www.law.cornell.edu/wex/due_care)** | **Do protect.** Take reasonable measures to prevent foreseeable harm to people and assets. The prudent-person standard asks what a reasonable person would do in similar circumstances. | Restrict salary exports to authorized staff. |
| **[Due diligence](https://www.law.cornell.edu/wex/due_diligence)** | **Do research and maintain.** Investigate requirements and risks, evaluate safeguards before selection, then monitor, test and improve them to ensure continued effectiveness and compliance. | Check who needs access, then test regularly that others are blocked. |

**Flow to remember**

| Step | Example — 24/7 data center guards |
|---|---|
| 1. Identify the requirement | Provide continuous guard coverage at facility access points. |
| 2. **Due diligence — Research** | Evaluate and select a qualified guard company. |
| 3. **Due care — Protect** | Deploy the guards to fulfill the requirement. |
| 4. **Due diligence — Maintain** | Verify coverage, train guards and improve procedures after incidents. |

**Exam cue.** Due diligence occurs **before and after** due care. Researching control requirements or vendors is due diligence. Implementing the appropriate controls is due care. Reviewing, maintaining and verifying them over time is due diligence.

### Security control frameworks

#### Control Objectives for Information and Related Technology (COBIT)

[COBIT](https://www.isaca.org/resources/cobit) aligns **information technology (IT) governance with business goals**. Managers use it to plan controls and auditors use it to assess them. The publisher is ISACA, formerly the Information Systems Audit and Control Association.

| [COBIT 5 principle](https://www.isaca.org/resources/news-and-trends/industry-news/2014/cobit-5s-flexibility-key-to-success) | Payroll example |
|---|---|
| **1. Meet stakeholder needs** | Measure whether employees receive the correct amount on time. |
| **2. Cover the enterprise end to end** | Review the entire process from hiring through bank transfer. |
| **3. Apply a single integrated framework** | Map security standards and audit requirements to one set of approval rules. |
| **4. Enable a holistic approach** | Combine policies, trained approvers and software that blocks self-approval. |
| **5. Separate governance from management** | The board sets risk limits and reviews results. Management runs approval checks. |

**Exam cue.** [Governance](https://www.isaca.org/resources/news-and-trends/industry-news/2017/using-cobit-in-government-departments) covers **Evaluate, Direct and Monitor (EDM)**. Management **plans, builds, runs and monitors** daily operations.

**Edition check.** The slides use five principles from **COBIT 5**. [COBIT 2019](https://www.isaca.org/resources/news-and-trends/industry-news/2020/cobit-2019-and-cobit-5-comparison) has six governance system principles and three framework principles.

#### COSO — Internal Control Framework

*Committee of Sponsoring Organizations of the Treadway Commission (COSO)*

- **Purpose.** Design and assess effective internal controls, particularly to prevent financial reporting fraud.
- **SOX Section 404.** The [Sarbanes-Oxley Act (SOX)](https://www.sec.gov/files/rules/final/33-8238.htm) requires assessment of internal control over financial reporting (ICFR). COSO is one accepted framework for that assessment.
- **Framework.** [Internal Control—Integrated Framework](https://www.coso.org/guidance-on-ic), introduced in 1992 and updated in 2013.

**Five components**

| Component | Unique responsibility | Payroll example |
|---|---|---|
| **1. Control environment** | Establish ethics, accountability and leadership expectations. | Assign responsibility for accurate payroll. |
| **2. Risk assessment** | Identify and assess risks to objectives. | Assess the risk of salary payment redirection. |
| **3. Control activities** | Implement controls to address risks. | Require independent approval of bank account changes. |
| **4. Information and communication** | Share relevant information with the right people. | Notify employees when bank details change. |
| **5. Monitoring activities** | Check whether controls remain effective and address deficiencies. | Review missing approvals and follow up on exceptions. |

**Exam cue.** SOX Section 404 → internal control over financial reporting → COSO Internal Control.

**Distinguish.** COSO [Enterprise Risk Management (ERM)](#committee-of-sponsoring-organizations-of-the-treadway-commission-coso) (Section 1.9) addresses risk across governance, strategy and performance. COSO Internal Control focuses on the effectiveness of controls.

#### ISO/IEC 27002 — Information security controls

The International Organization for Standardization (ISO) and the International Electrotechnical Commission (IEC) publish two complementary standards. [ISO/IEC 27001](https://www.iso.org/standard/27001) sets **requirements** for an Information Security Management System (ISMS) that organizations can have certified. [ISO/IEC 27002](https://www.iso.org/standard/27002) gives **control implementation guidance**.

**History.** British Standard (BS) 7799-1 → ISO/IEC 17799 → ISO/IEC 27002.

| Edition | Structure |
|---|---|
| [ISO/IEC 27002:2013](https://www.iso.org/standard/54533.html) (Dion's slides) | 114 controls in 14 domains. |
| [ISO/IEC 27002:2022](https://committee.iso.org/files/live/sites/jtc1sc27/files/resources/ISO-IEC%20JTC%201-SC%2027_N22755_SC27%20Journal%20Vol%202%20Issue%202%20%28update%20Dec%202022%29.pdf#page=15) | 93 controls in four themes — **organizational, people, physical and technological**. |

**CISSP review focus.** Understand the purpose of ISO/IEC 27002, how it complements ISO/IEC 27001, and the four 2022 control themes. Individual 2013 clause numbers and their sequence are reference material.

#### NIST SP 800-53 — Control selection and assessment

The National Institute of Standards and Technology (NIST) publishes Special Publication (SP) 800-53, *Security and Privacy Controls for Information Systems and Organizations*, and two companion guides.

| Publication | Question it answers | Payroll example |
|---|---|---|
| **[SP 800-53, Revision 5](https://csrc.nist.gov/pubs/sp/800/53/r5/final) · Catalog** | Which controls exist? Browse **20 families**, including Access Control (AC) and Incident Response (IR). | Apply [AC-5 (Separation of Duties)](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf#page=63) by assigning requests and approvals to different people. |
| **[SP 800-53B](https://csrc.nist.gov/pubs/sp/800/53/b/final) · Baselines** | Where to start? System impact determines the **low, moderate or high** security baseline. The **privacy baseline** applies across impact levels. | Estimate the harm if salary records were altered. |
| **[SP 800-53A](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final) · Assessment** | How do we verify effectiveness? **Examine, interview and test.** | Verify that a test account cannot approve its own change. |

**Control selection.** Tailor the baseline to risks and priorities. Use an **overlay** to adapt controls to a sector, technology or data type.

## 1.4 Laws, regulations and industry standards

*Jason Dion · Section 3 · Lectures 16–20*

### Determining compliance requirements

**CISSP exam focus (Dion).** Know which requirements apply, how to provide the required protection, and how to prove compliance. Requirements may come from a law, regulation, contract or industry standard.

| Step | Security responsibility |
|---|---|
| **1. Identify obligations** | Identify the industry, data type, applicable laws, regulations, standards and contractual terms. Consider all relevant jurisdictions for international contracts. |
| **2. Apply safeguards** | Translate the obligations into appropriate security controls and business processes. |
| **3. Demonstrate compliance** | Maintain evidence: security policies, plans, procedures, assessments and audit records. |

**Noncompliance:** Contractual consequences, administrative or civil penalties (fines, lawsuits), or criminal penalties (including imprisonment) when criminal law is violated.

**Exam cue.** Implementing a control is not enough; the organization must be able to demonstrate compliance.

### Key laws and regulations

**CISSP exam focus (Dion).** Recognize each law by its purpose, affected industry and protected information. Give particular attention to privacy, payment card security and the General Data Protection Regulation (GDPR).

#### Privacy and healthcare

| U.S. law | Unique purpose / exam cue |
|---|---|
|  [Federal Trade Commission Act (FTC Act)](https://www.ftc.gov/legal-library/browse/statutes/federal-trade-commission-act) | **Unfair or deceptive practices.** For example, misleading promises about protection of Personally Identifiable Information (PII). |
|  [Privacy Act of 1974](https://www.justice.gov/opcl/privacy-act-1974) | **Federal agency personal records.** Restricts disclosure; permits individuals to request access and corrections. |
|  [Electronic Communications Privacy Act (ECPA)](https://bja.ojp.gov/program/it/privacy-civil-liberties/authorities/statutes/1285) | **Electronic communications.** Restricts interception and access to stored communications, including calls and email, subject to exceptions. |
|  [Health Insurance Portability and Accountability Act (HIPAA)](https://www.hhs.gov/hipaa/for-professionals/security/laws-regulations/index.html) | **Protected Health Information (PHI).** Privacy Rule: PHI in any form. Security Rule: electronic PHI. |
|  [Health Information Technology for Economic and Clinical Health Act (HITECH)](https://www.hhs.gov/hipaa/for-professionals/privacy/guidance/business-associates/factsheet/index.html) | **HIPAA business associates.** Direct liability for certain duties, including breach notification. |
|  [Genetic Information Nondiscrimination Act (GINA)](https://www.genome.gov/about-genomics/policy-issues/Genetic-Discrimination) | **Genetic information.** Prohibits genetic discrimination in employment and health insurance. |

#### Finance and financial reporting

| U.S. law | Unique purpose / exam cue |
|---|---|
|  [Gramm-Leach-Bliley Act of 1999 (GLBA)](https://www.ftc.gov/business-guidance/resources/how-comply-privacy-consumer-financial-information-rule-gramm-leach-bliley-act) | **Customer financial information.** Protect it, provide privacy notices and allow an opt-out before certain sharing with nonaffiliated third parties, subject to exceptions. |
|  [Sarbanes-Oxley Act (SOX)](https://www.sec.gov/newsroom/press-releases/2003-66-sec-implements-internal-control-provisions-sarbanes-oxley-act-adopts-investment-company-rd-safe) | **Financial reporting integrity.** Protects investors through internal controls over financial reporting at public companies. |

#### Cybercrime, trade secrets and national security

| U.S. law | Unique purpose / exam cue |
|---|---|
|  [Computer Fraud and Abuse Act of 1986 (CFAA)](https://www.justice.gov/jm/jm-9-48000-computer-fraud) | **Computer crime.** Obtaining information without authorization or by exceeding authorized access, computer fraud and damage to protected computers. |
|  [National Information Infrastructure Protection Act of 1996 (NIIPA)](https://www.govinfo.gov/content/pkg/PLAW-104publ294/pdf/PLAW-104publ294.pdf#page=5) | **Expanded the CFAA.** Covers computers used in interstate or foreign commerce or communication. |
|  [Economic Espionage Act of 1996 (EEA)](https://www.justice.gov/archives/jm/criminal-resource-manual-1122-introduction-economic-espionage-act) | **Trade secret theft.** Criminalizes theft for commercial gain or to benefit a foreign government. |
|  [USA PATRIOT Act of 2001](https://www.govinfo.gov/content/pkg/PLAW-107publ56/pdf/PLAW-107publ56.pdf#page=2) — Uniting and Strengthening America by Providing Appropriate Tools Required to Intercept and Obstruct Terrorism | **Counterterrorism.** Expanded surveillance and information sharing for investigations. |

#### U.S. federal information security

| U.S. law | Unique purpose / exam cue |
|---|---|
|  [Computer Security Act of 1987 (CSA)](https://www.govinfo.gov/content/pkg/STATUTE-101/pdf/STATUTE-101-Pg1724.pdf) | **Security planning and training.** Required security plans for federal systems handling sensitive information and security training for personnel. |
|  [Federal Information Security **Management** Act of 2002 (FISMA)](https://csrc.nist.gov/topics/laws-and-regulations/laws/FISMA) | **Risk-based security program.** Each federal agency establishes a program, including systems operated on its behalf by contractors. |
|  [Federal Information Security **Modernization** Act of 2014 (FISMA)](https://csrc.nist.gov/Projects/risk-management/fisma-background) | **Updated FISMA 2002.** Emphasizes continuous monitoring and incident reporting. The [Department of Homeland Security (DHS)](https://www.govinfo.gov/content/pkg/CRPT-117srpt1/pdf/CRPT-117srpt1.pdf#page=98) has operational implementation responsibilities for civilian federal cybersecurity. |

### Personal Information Protection and Electronic Documents Act (PIPEDA)

[Canadian federal private-sector privacy law](https://www.priv.gc.ca/en/privacy-topics/privacy-laws-in-canada/the-personal-information-protection-and-electronic-documents-act-pipeda/pipeda_brief/) — generally requires **meaningful consent** to collect, use or disclose personal information in commercial activities. A substantially similar provincial law may apply instead for activities within that province.

### General Data Protection Regulation (GDPR)

European Union (EU) privacy regulation. Adopted in 2016; applicable since **25 May 2018**.

**CISSP exam focus (Dion).** Understand the controller/processor distinction and individual rights.

#### Scope and roles

| Concept | What to remember |
|---|---|
| **[Jurisdiction](https://commission.europa.eu/law/law-topic/data-protection/data-protection-explained_en)** | Processing linked to an EU establishment. May also apply to organizations outside the EU that offer goods/services to people in the EU or monitor their behavior there. |
| **Data subject** | Individual whose personal data is processed. |
| **Controller** | Determines **why and how** to process the data (e.g., employer deciding payroll processing). |
| **Processor** | Processes the data **on the controller’s instructions** (e.g., outsourced payroll provider). |

#### Data subject rights

| [Right](https://commission.europa.eu/law/law-topic/data-protection/information-individuals_en) | Meaning |
|---|---|
| **Be informed** | Know how and why personal data is processed. |
| **Access** | Obtain information about and a copy of personal data. |
| **Rectification** | Correct inaccurate or incomplete data. |
| **Erasure (right to be forgotten)** | Request deletion when legal conditions are met. |
| **Restriction** | Limit processing under specified conditions. |
| **Portability** | Receive eligible data in a reusable format and transfer it to another controller. |
| **Objection** | Object to specified processing, including direct marketing. |
| **Automated decisions** | Safeguards against certain decisions made solely by automated processing. |

**Exam cue.** The right to erasure is not absolute. A legal duty to retain payroll records can override it. [GDPR rights have conditions and exceptions](https://eur-lex.europa.eu/eli/reg/2016/679).

**Do not confuse:** GDPR is the EU privacy regulation; the EU-US Privacy Shield was a separate transfer mechanism, invalidated in 2020 ([EU Commission](https://commission.europa.eu/law/law-topic/data-protection/international-dimension-data-protection/eu-us-data-transfers_en)).

### Payment Card Industry Data Security Standard (PCI DSS)

*Jason Dion · Section 5 · Lecture 32 — Understanding PCI DSS; Section 6 · Lecture 39 — PCI DSS Assessment*

**Purpose:** Protect payment card data from unauthorized access and disclosure. PCI DSS is an **industry standard, not itself a law or regulation**, generally enforced through acquiring-bank or card-brand contracts. Some laws also require compliance, e.g., [Nevada law §603A.215](https://www.leg.state.nv.us/Division/Legal/LawLibrary/NRs/NRS-603A.html#NRS603ASec215).

**CISSP exam focus (Dion).** Know the difference between Cardholder Data (CHD) and Sensitive Authentication Data (SAD), the Cardholder Data Environment (CDE) and its scope, and recognize the 12 high-level requirements in scenarios. Detailed sub-requirements and supporting guidance documents need not be memorized. Older firewall/default-password wording maps to current requirements 1 and 2.

#### Account data and scope

| Account data | Includes | Merchant storage after authorization |
|---|---|---|
| **Cardholder Data (CHD)** | Full **Primary Account Number (PAN)** (card number), alone or with cardholder name, expiration date or service code. | Retain only what business/legal obligations require, for as long as needed. [Stored PAN must be unreadable](https://www.pcisecuritystandards.org/faqs/1222/). |
| **Sensitive Authentication Data (SAD)** | Full magnetic-stripe track data or chip equivalent, card verification code (e.g., **Card Verification Value (CVV)**), and **Personal Identification Number (PIN)** or PIN block. | [Do not retain after authorization](https://www.pcisecuritystandards.org/faqs/1533/) — **even if encrypted** or stored separately from the PAN. |

**[Cardholder Data Environment (CDE)](https://www.pcisecuritystandards.org/glossary/)** — People, processes and systems that **store, process or transmit** CHD/SAD, plus systems with unrestricted connectivity to them.

**[PCI DSS scope](https://www.pcisecuritystandards.org/standards/PCI-DSS/)** — The CDE **and** people, processes and systems that can affect its security. Example: an identity server authenticating payment administrators is in scope even if it never handles card data.

**Outsourced payment gateway.** Using a third-party payment processor can reduce the merchant's scope but [does not remove its PCI DSS responsibilities](https://www.pcisecuritystandards.org/faqs/does-pci-dss-apply-to-merchants-who-outsource-all-payment-processing-operations-and-never-store-process-or-transmit-cardholder-data/). Protect payment data sent to the provider, check the provider's compliance and define shared responsibilities.

**Exam traps.** Service code = CHD; card verification code = SAD. A merchant cannot save the verification code for repeat purchases. An ordinary bank account number is not a PAN; [PCI DSS applies to payment card data](https://www.pcisecuritystandards.org/faqs/1335/), not bank account data generally.

#### Six goals and 12 requirements

| Goal | # | [Requirement / purpose](https://www.pcisecuritystandards.org/wp-content/uploads/2022/09/1.3-PCI-DSS-v4.0-Highlights_APPROVED_5.26.pdf#page=6) |
|---|---:|---|
| Secure networks and systems | **1** | Install and maintain network security controls (e.g., firewalls). |
| | **2** | Harden system components, including changing default passwords. |
| Protect account data | **3** | Protect stored account data. |
| | **4** | Protect cardholder data in transit over open, public networks using strong cryptography. |
| Manage vulnerabilities | **5** | Protect systems and networks against malware. |
| | **6** | Develop and maintain secure systems and software. |
| Control access | **7** | Restrict access by business need-to-know. |
| | **8** | Identify and authenticate users. |
| | **9** | Restrict physical access to cardholder data. |
| Monitor and test | **10** | Log and monitor access to systems and cardholder data. |
| | **11** | Regularly test security of systems and networks. |
| Maintain a security policy | **12** | Support information security with organization-wide policies and programs. |

**Due care** — implement appropriate controls and document the approved procedures. **Due diligence** — regularly verify their effectiveness and keep controls and documentation current; documentation alone is not proof of effectiveness.

#### Ongoing compliance and assessment

**Exam focus (Lecture 39).** Know the four-step ongoing compliance process, three assessment methods, Report on Compliance (ROC) vs. Self-Assessment Questionnaire (SAQ), and merchant levels. Be familiar with the assessment sequence; detailed testing procedures and attestation forms are not a memorization priority.

**ARRM (Dion’s memory aid)** — Assess → Remediate → Report → Monitor and maintain. The [PCI DSS Quick Reference Guide](https://www.pcisecuritystandards.org/document_library/) describes ongoing compliance:

1. **Assess** — First confirm scope: inventory all locations where payment data is stored, processed or transmitted (including backups, logs, archives and interfaces). Assess the CDE and systems that affect its security against applicable requirements.
2. **Remediate** — Prioritize findings by severity, fix control gaps, remove unnecessary stored data securely and retest.
3. **Report** — Document original findings and fixes honestly, even when resolved before submission. Submit the required ROC or SAQ and supporting evidence to the requesting party.
4. **Monitor and maintain** — Verify controls remain effective and compliant during daily operations and after changes.

**Assessment flow:** Confirm scope → assess against applicable requirements → complete the appropriate report → submit required documentation → address remaining findings. Do not confuse this reporting workflow with the ongoing ARRM cycle.

#### Assessment methods

| Method | How to verify | Payment terminal example |
|---|---|---|
| **Examine** | Review documents, settings, screenshots or logs. | Read the inspection log. |
| **Observe** | Watch people, systems or controls in action. | Watch the cashier check for tampering. |
| **Interview** | Ask staff to explain the process. | Ask how to report a broken seal. |

**Exam trap.** [PCI DSS](https://www.pcisecuritystandards.org/documents/PCI-DSS-v4-0-SAQ-D-Merchant.pdf#page=5) uses **examine, observe and interview**. [National Institute of Standards and Technology (NIST) Special Publication (SP) 800-53A](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final) uses **examine, interview and test**. Testing compares actual and expected behavior.

#### Merchant levels and validation

| Report | Purpose |
|---|---|
| **Report on Compliance (ROC)** | Formal, detailed assessment report documenting compliance with applicable requirements; required for Level 1 merchants under the usual validation model. |
| **Self-Assessment Questionnaire (SAQ)** | Standardized self-assessment and reporting method for eligible merchants and service providers. It is not automatically an independent assessment. |

**Qualified Security Assessor (QSA)** — A PCI-approved assessor qualified to evaluate compliance. An **Internal Security Assessor (ISA)** may also be permitted under applicable payment-brand rules.

Under [Mastercard’s rules](https://www.mastercard.com/content/mccom/global/en/business/cybersecurity-fraud-prevention/site-data-protection-pci.html), count Mastercard and Maestro transactions over the past **52 weeks**; apply the first matching level. Visa criteria or Mastercard risk decisions can also determine the level.

| Level | Transaction volume | Typical annual validation |
|---|---|---|
| **1** | Over **6,000,000** across all channels | Report on Compliance (ROC); assessor requirements are set by the payment brand. |
| **2** | **1,000,001–6,000,000** across all channels | Self-Assessment Questionnaire (SAQ); some forms require assessor validation. |
| **3** | **20,001–1,000,000** e-commerce transactions | Self-Assessment Questionnaire (SAQ) if validation is required. |
| **4** | All remaining merchants | Self-Assessment Questionnaire (SAQ) if validation is required. |

**Exam cue (Dion):** Level 1 → ROC; levels 2–4 → generally SAQ. Memorize the volume bands, but distinguish the course’s simplified rule from actual brand-specific validation requirements. Level 3 uses e-commerce volume, not all channels.

**Real-world qualification:** [SAQ eligibility](https://www.pcisecuritystandards.org/faqs/1215/) and validation obligations depend on the payment brand and acquirer. Mastercard permits an ISA in certain assessments, requires assessor involvement for certain Level 2 SAQs, and does not generally require Level 3 or 4 merchants to validate directly to Mastercard. All applicable merchants must still comply. A merchant may also choose an ROC where permitted.

**Example.** Exactly 1,000,000 online payments and no other transactions = Level 3 by volume. One additional in-store payment = Level 2 (1,000,001 total).

### Basel II banking framework

[Basel II](https://www.bis.org/committees/bcbs/history) is an international banking framework that requires banks to maintain adequate **capital to absorb financial losses** arising from their risks. Capital acts as a financial cushion when things go wrong.

#### Three types of risk

| Risk | Meaning | Banking example |
|---|---|---|
| **Credit risk** | Borrower fails to repay a debt. | Customer defaults on a home loan. |
| **Market risk** | Losses from changes in market prices or rates. | Bank's investments fall in value. |
| **Operational risk** | Losses due to failed people, processes, systems or external events. | Cyberattack, internal fraud or payment-system failure. |

#### Three pillars — Maintain → Verify → Disclose

| Pillar | Purpose | Banking example |
|---|---|---|
| **1. Minimum capital requirements** | **Maintain** adequate capital against relevant risks. | Bank holds capital to absorb losses from loan defaults, market changes and system failures. |
| **2. Supervisory review** | **Verify** that risk management and capital adequacy are appropriate. | Regulator reviews the bank's risk management and capital. |
| **3. Market discipline** | **Disclose** risk and capital information to promote transparency. | Bank publishes risk exposure and capital adequacy so investors can assess its financial health. |

**CISSP exam cue.** Banking risk and capital adequacy = **Basel II**. Cyberattack or system failure causing bank losses = **operational risk**. Protecting payment card data = **PCI DSS**. Focus on the purpose, three risk types and three pillars rather than detailed capital calculations.

### Intellectual property (IP) and licensing

**CISSP exam focus (Dion).** Distinguish what each protection method covers, understand licensing and its security implications, and recognize international IP protection. Practice due care and due diligence when safeguarding confidential IP.

| Protection | Unique purpose | Video app example |
|---|---|---|
| [Patent](https://www.wipo.int/en/web/patents/faq_patents) | **Invention.** Disclosure in exchange for the right to exclude others for a limited time. | Patentable video compression technique. |
| [Trademark](https://www.uspto.gov/trademarks/basics/what-trademark) | **Brand identity.** Identifies the source of goods or services; a service mark identifies services. | App name, logo or slogan. |
| [Copyright](https://www.copyright.gov/register/tx-programs.html) | **Original expression**, not the underlying idea. | Source code, tutorials, blog articles. |
| [Trade secret](https://www.wipo.int/en/web/trade-secrets/tradesecrets_faqs) | **Confidential know-how** with value because it is secret. Requires reasonable measures to maintain secrecy. | Restricted recommendation formula. |
| [License](https://www.wipo.int/en/web/business/assignment-licensing) | **Permission to use**, subject to terms; ownership stays with the owner. | Install the app on five devices. |

**Exam distinctions — video compression software**

| Concept | What happens in practice |
|---|---|
| **Copyright vs. patent** | Copyright protects the actual source code, not the compression method itself. A competitor independently writing different code to perform the same function does not infringe copyright merely by using that function. However, using a method covered by a valid patent can infringe the patent even if the competitor developed it independently. [Patent eligibility](https://www.wipo.int/web-publications/wipo-guide-to-trade-secrets-and-innovation/en/part-vii-trade-secrets-and-digital-objects.html) depends on the invention and jurisdiction. |
| **Trade secret vs. patent** | Keep the new compression method confidential using access restrictions and Non-Disclosure Agreements (NDAs) until patent disclosure, or continue protecting it as a trade secret. Trade secret protection does not prevent lawful independent discovery; patent protection can. Once the method is publicly disclosed, it is no longer a trade secret. |

**Copyright duration (U.S.).** For most individual authors' works created from 1978 onward, protection lasts for the author's [life plus 70 years](https://www.copyright.gov/help/faq/faq-duration.html), subject to exceptions.

**Attribution vs. permission.** Attribution = **acknowledgement** (giving credit to the creator). Permission = **authorization** (the right to reuse the work).

| Example: republishing a copyrighted Jason Dion training video | What it means |
|---|---|
| Upload it and name Jason Dion as the creator. | Attribution only; no permission. |
| Obtain the copyright holder's authorization to republish it. | Permission; follow any license conditions, including attribution if required. |

**Exam cue.** Giving credit does not authorize reuse. Obtain permission or a license (e.g., an applicable Creative Commons license), unless a legal exception such as fair use applies.

#### License types

| Type | What to remember |
|---|---|
| **Perpetual license** | Continued use of the licensed version without a recurring subscription, subject to terms; updates and support may be separate. |
| **End User License Agreement (EULA)** | Defines permitted usage and restrictions. |
| **[Creative Commons (CC)](https://creativecommons.org/share-your-work/use-remix/cc-licenses/)** | Permits reuse of copyrighted work subject to license conditions (e.g., attribution). |

**Security cue.** Check third-party software and cloud-service terms for permitted usage, data collection and sharing. Free services may still impose privacy or security risks.

**Corporate espionage** — Secretly obtaining protected information without authorization; unlike legitimate competitive research using public or authorized sources.

#### International roles

| Organization | Unique role |
|---|---|
| [World Intellectual Property Organization (WIPO)](https://www.wipo.int/en/web/respect-for-ip/member-states-assistance) | Technical assistance and training on IP protection. |
| [World Trade Organization (WTO)](https://www.wto.org/english/tratop_e/TRIPs_e/intel2_e.htm) | Agreement on Trade-Related Aspects of Intellectual Property Rights (TRIPS) sets minimum protection standards. WTO handles disputes between member governments over those obligations. |

### Export and import controls (EX/IM)

**Purpose:** Prevent unauthorized transfers of controlled technologies and sensitive information across borders. Applies to hardware, software, technical information, data and computing services, including overseas outsourcing.

| Before a transfer | What to check |
|---|---|
| Identify | Classify the item, destination, end user and intended use. |
| Obtain approval | Check exporting/importing countries' rules, obtain necessary licenses and consult applicable authorities if uncertain. |
| Implement controls | Administrative (approvals, contracts), technical (access restrictions) and physical (shipment, facility restrictions). |

#### Wassenaar Arrangement

[Wassenaar Arrangement](https://www.wassenaar.org/about-us/) coordinates export controls on conventional arms and **dual-use goods and technologies** (civilian and military uses), including preventing their acquisition by terrorists. Each participating country makes licensing decisions under its own laws.

**CISSP exam focus (Dion).** Know the purpose of export/import controls and transborder data flow. For Wassenaar, focus on **Category 5 only**.

| [Category](https://www.wassenaar.org/control-lists/) | Remember |
|---|---|
| **5, Part 1** | **Telecommunications** equipment and technology. |
| **5, Part 2** | **Information security**, including controlled encryption products. |

Other categories are reference material.

### Transborder data flow

| Concept | What to remember |
|---|---|
| **[Cross-border transfer](https://www.edpb.europa.eu/sme/be-compliant/international-data-transfers_en)** | Identify where data goes and who can access it. Check applicable jurisdictions' transfer rules. |
| **[Data localization](https://www.oecd.org/en/publications/economic-implications-of-data-regulation_aa285504-en/full-report/component-5.html)** | Laws may require local storage, local processing or both. Verify where cloud and outsourced services store and process data. |
| **Data trading** | Buying/selling data may be lawful or illicit. Check privacy, authorization and transfer restrictions. |

**Exam cue.** If a German employer stores payroll data in Germany but grants an Indian vendor remote access, that access can still count as an international transfer even without a download.

### Cybercrime and threat actors

**CISSP exam focus (Dion).** Distinguish cybercrime from a data breach, recognize threat actor and attack types, and understand intentional disruption, intentional destruction and hacktivism.

| Concept | Distinguishing feature |
|---|---|
| **Cybercrime** | Criminal conduct using or targeting computing systems (e.g., unauthorized intrusion or service disruption). |
| **Data breach** | Unauthorized access to or disclosure of protected information; may result from an external attacker, insider or mistake. |

**Exam cue.** A cybercrime can disrupt service without exposing data; a data breach can occur without criminal intent.

#### Threat actors

| Actor | Distinguishing feature |
|---|---|
| **Attacker** | Seeks unauthorized access, disruption or destruction. |
| **Hacker** | May perform authorized security testing or unauthorized activity. |
| **Script kiddie** | Uses ready-made tools with limited technical understanding. |
| **Insider threat** | Has legitimate internal access and causes harm intentionally or unintentionally. |
| **State actor** | Acts on behalf of a government. Cyber warfare involves nation-state conflict in cyberspace. |
| **Hacktivist** | Hacking motivated by a political, ideological or religious cause. |

#### Attack types

| Attack type | Distinguishing feature |
|---|---|
| **Passive** | Gathers information without altering the target (e.g., eavesdropping). |
| **Active** | Attempts exploitation, unauthorized access/modification or disruption. |
| **[Zero-day](https://csrc.nist.gov/glossary/term/Zero_Day_Attack)** | Exploits a previously unknown vulnerability, typically before a fix is available. |

#### Crime categories

| Crime | Unique objective | Example |
|---|---|---|
| **Intentional disruption** | Prevent authorized access to a service or resource. | Denial-of-service attack. |
| **Intentional destruction** | Deliberately destroy organizational assets/data. | Maliciously wiping records. |
| **Hacktivism** | Advance a political, ideological or religious cause. | Website defacement or doxxing. |

#### Attack examples and security impact

| Attack | What happens | Security impact |
|---|---|---|
| **Denial of Service (DoS)** | Disrupts or overwhelms a service. | **Availability** |
| [Distributed Denial of Service (DDoS)](https://www.cyber.gc.ca/en/guidance/security-considerations-edge-devices-itsm80101) | Many devices, often compromised bots or zombies, overwhelm a service. | **Availability** |
| [Domain Name System (DNS) cache poisoning](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-81r3.pdf#page=37) | False DNS record directs a legitimate name to the wrong Internet Protocol (IP) address. | **Integrity**; availability may also be affected. |
| [Website defacement](https://attack.mitre.org/techniques/T1491/002/) | Unauthorized change to website content. | **Integrity** |
| [Doxxing](https://www.cisa.gov/sites/default/files/2024-06/personal-security-considerations-action-guide-critical-infrastructure-workers_06-07-2024_508.pdf#page=7) | Public exposure of private information without consent. | **Confidentiality** |

**Exam traps:**
- Political slogan replacing a homepage: motive = hacktivism; method = defacement; affected property = integrity.
- Approved [media sanitization](https://csrc.nist.gov/pubs/sp/800/88/r2/final) protects confidentiality; unauthorized data destruction harms organizational assets.

## 1.5 Investigation types and requirements

**Exam cue.** One incident can trigger several investigations. Identify the **question being asked**. Suppose someone redirects an employee’s salary to another bank account.

| Investigation | Focus | Payroll example |
|---|---|---|
| **Administrative** | Internal policy violation | Did the clerk skip the required second approval? |
| **Criminal** | Suspected crime | Did someone deliberately redirect the payment to steal it? |
| **Civil** | Dispute between parties seeking a remedy | Can the employer recover its losses from the payroll provider for breach of contract? |
| **Regulatory** | Compliance with a law or regulation | Did the provider meet the data protection regulator’s requirements for safeguarding bank details? |

The [CISSP exam outline](https://www.isc2.org/certifications/cissp/cissp-certification-exam-outline) also lists **industry standards**. For example, payment card industry rules may require a [forensic investigation](https://www.pcisecuritystandards.org/program_training_and_qualification/pci_forensic_investigator/) after a suspected cardholder data breach.

### Security’s role in an investigation

- **[Preserve and collect evidence](https://csrc.nist.gov/pubs/sp/800/86/final)** — Secure the account change request and audit logs. Protect the originals and verify working copies.
- **[Chain of custody](https://csrc.nist.gov/glossary/term/chain_of_custody)** — Record who handled each item, when they collected or transferred it, and why.
- **[Testimonial evidence](https://csrc.nist.gov/glossary/term/digital_forensics)** — Explain what you observed, how you collected the records and what they show.

**Civil case.** If the employer sues the payroll provider, the **[plaintiff](https://www.uscourts.gov/about-federal-courts/types-cases/civil-cases)** (employer) brings the claim. The **[defendant](https://www.almd.uscourts.gov/jurors/commonly-used-terms)** (provider) responds to it. [Both sides preserve relevant evidence](https://www.flmd.uscourts.gov/node/1293), even when it weakens their own case.

## 1.6 Security policies, standards, procedures and guidelines

*Jason Dion · Section 3 · Lecture 21 — Security Compliance Artifacts*

**CISSP exam focus (Dion).** Understand the purpose of each document, the three policy types, and how documents are developed, implemented, reviewed and maintained. You do **not** need to know how to write each document from scratch.

Security documents define expected behavior, make control implementation consistent across the organization, and provide evidence of compliance. They are administrative controls.

### Security document hierarchy

| Document | Unique purpose | Healthcare web server example |
|---|---|---|
| **Policy — Why** | High-level, mandatory management direction: what must be achieved and why. | Protect patient information in accordance with the Health Insurance Portability and Accountability Act (HIPAA). |
| **Standard — What** | Mandatory, consistent requirements to satisfy the policy. | Require a Web Application Firewall (WAF), access control and server hardening. |
| **Baseline — Minimum** | Approved minimum security controls or configuration required by a standard. Stronger controls may be added. | Approved hardened web-server configuration used as the starting point for new servers. |
| **Procedure — How** | Detailed, step-by-step instructions to implement a requirement consistently. | Steps for configuring the WAF and restricting access. |
| **Guideline — Recommended approach** | Flexible best-practice advice where mandatory requirements or procedures do not specify how to proceed. | Recommended secure approach for transferring records to an archive server. |

**Flow:** External requirements and business objectives → policy → standards → baselines and procedures. Guidelines provide supporting recommendations; they do not override mandatory requirements.

**Exam cue.** A baseline becomes a formal requirement once approved. Changes to it follow change and configuration management, including stakeholder approval. A guideline is recommended rather than mandatory unless adopted into a binding requirement.

### Three types of security policies

| Policy type | Scope | Example |
|---|---|---|
| **Organizational policy** (enterprise-wide) | Overall security objectives, governance and roles/responsibilities. | Define who is accountable for information security across the organization. |
| **Issue-specific policy** (functional) | A particular issue or activity affecting the organization. | Incident reporting and response expectations. |
| **System-specific policy** | A particular information system, component or device. | Who may administer the healthcare web server and what access restrictions apply. |

**Exam cue.** Organization-wide direction = organizational; one issue or activity = issue-specific; a particular system = system-specific.

### Security documentation lifecycle

| Activity | Purpose | Password policy example |
|---|---|---|
| **Develop** | Define requirements from business and legal needs using clear, consistent, trusted templates. | Write the password policy and standard. |
| **Implement** | Communicate and apply requirements consistently. | Configure password settings and inform staff. |
| **Verify** | Assess or audit actual controls. | Check that systems enforce the settings. |
| **Review and maintain** | Schedule reviews, maintain revision history and update when requirements change. | Revise the password standard when security needs change. |

**Exam cue.** Understand development and review; this is not a formal sequence to memorize. Documentation alone does not prove control effectiveness.

**Due care:** Implement appropriate safeguards. **Due diligence:** Review, test and keep documents and safeguards current. See [Due care and due diligence](#due-care-and-due-diligence).

### Waivers and exceptions

An exception permits a defined deviation from an internal requirement through formal approval. It is not a security professional's unilateral decision.

1. Document the requirement, reason for the exception, risk and proposed compensating safeguards.
2. Obtain approval and risk acceptance from the authorized stakeholder within organizational risk tolerance.
3. Record the decision, scope and expiry/review date; monitor and revisit the exception.

**Exam trap.** Internal risk acceptance cannot override a legal or regulatory obligation. If an applicable law or regulation cannot be met, seek legal/compliance guidance and any permitted external waiver or alternative rather than accepting noncompliance internally.

## 1.7 Business continuity requirements

**Business continuity (BC)** keeps critical work going during and after a disruption. If the payroll system fails, employees still need to be paid on time.

### Standards, rules and guidance

| Reference | What to remember |
|---|---|
| [International Organization for Standardization (ISO) 22301](https://www.iso.org/standard/22301) | International requirements for a **Business Continuity Management System (BCMS)**. |
| [International Organization for Standardization (ISO) Technical Specification (TS) 22317:2021](https://www.iso.org/standard/79000.html) | Guidance for establishing and maintaining a documented **Business Impact Analysis (BIA)** process. |
| [Financial Industry Regulatory Authority (FINRA) Rule 4370](https://www.finra.org/rules-guidance/rulebooks/finra-rules/4370) | **FINRA member firms** must maintain a written Business Continuity Plan (BCP), review it annually, update it after material changes and provide emergency contacts. |
| [National Institute of Standards and Technology (NIST) Special Publication (SP) 800-34, Revision 1](https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final) | Contingency planning guidance for **U.S. federal information systems**. |

### Seven steps in NIST contingency planning

| [Step](https://nvlpubs.nist.gov/nistpubs/legacy/sp/nistspecialpublication800-34r1.pdf#page=27) | Key decision or action | Payroll example |
|---|---|---|
| **1. Develop the policy statement** | Secure management support. Define scope, authority, roles, resources, backup frequency and storage. Schedule training, tests and reviews. | Specify who may activate the plan and authorize emergency payments. |
| **2. Conduct the Business Impact Analysis (BIA)** | Assess how disruption affects critical processes over time. Identify dependencies, recovery priorities and targets. | Identify the database, approvers and bank connection needed to meet the payment cutoff. |
| **3. Identify preventive controls** | Reduce outage likelihood or impact. | Patch servers, install fire suppression and use an Uninterruptible Power Supply (UPS) until the generator starts. |
| **4. Create contingency strategies** | Choose backups, redundancy, alternate suppliers and communication paths based on recovery targets. | Replicate data across regions, keep separate backups and arrange a second bank connection. |
| **5. Develop the Information System Contingency Plan (ISCP)** | Specify **who acts, when and how**. Include contacts, activation criteria, escalation and recovery procedures. | Notify the team, restore payroll, reconcile payments and resume normal operations. |
| **6. Conduct Testing, Training and Exercises (TT&E)** | Test recovery, train staff and rehearse the plan. Record gaps and corrective actions in an after-action report. | Simulate a regional outage and check whether payments reach the bank on time. |
| **7. Maintain the plan** | Review periodically and after significant changes. Update contacts, dependencies and procedures. | Revise and retest the transfer procedure after switching banks. |

Start the BIA early in the **System Development Life Cycle (SDLC)**. Match the plan’s detail to the system’s security requirements and impact level.

**Exam cue.** Start with **policy**. The **BIA** sets priorities and deadlines. The **strategy** selects a recovery method. The **plan** gives step-by-step instructions.

### Business Impact Analysis (BIA)

A BIA estimates **how harm grows as an outage continues**. Business owners use it to prioritize recovery and set limits on downtime and data loss.

#### Three steps in NIST’s system-level BIA

[NIST SP 800-34, Section 3.2](https://nvlpubs.nist.gov/nistpubs/legacy/sp/nistspecialpublication800-34r1.pdf#page=29) breaks the BIA (**step 2** of contingency planning) into three activities.

1. **Identify mission or business processes and assess recovery criticality.** A delay that crosses the bank cutoff could push salaries to the next business day.
2. **Identify required resources and dependencies.** Payroll needs approved records, authorized staff, the database and a connection to the bank.
3. **Prioritize system recovery.** Restore the database before the payment application. Defer the reporting dashboard.

#### Organization-wide BIA (ISO/TS 22317)

[ISO/TS 22317:2021](https://www.iso.org/standard/79000.html) guides the organization-wide analysis. For CISSP, understand the purpose and logical flow rather than memorizing the course's exact seven-step sequence.

| Activity | Purpose |
|---|---|
| **Scope and assess** | Identify critical products, services and activities; assess the impact of disruption over time. |
| **Prioritize and map dependencies** | Determine what must recover first and identify the people, systems, resources and external services needed. |
| **Set recovery objectives** | Establish acceptable downtime and data loss; identify recovery capability gaps. |
| **Obtain executive approval** | Present priorities, targets and gaps to senior management for approval. |

**Example.** Payroll must resume in two hours, but its bank connection takes four hours to restore. Flag the dependency gap for a management decision.

### Recovery targets

Suppose payroll fails at **10:00**. Use these [recovery measures](https://nvlpubs.nist.gov/nistpubs/legacy/sp/nistspecialpublication800-34r1.pdf#page=31) to judge the response.

| Measure | Question | Example target |
|---|---|---|
| **Recovery Point Objective (RPO)** | How much recent data can we lose? | **15 minutes** — recover records through at least **09:45**. |
| **Recovery Time Objective (RTO)** | How soon must the system be available? | **2 hours** — restore the system by **12:00**. |
| **Maximum Tolerable Downtime (MTD)** | How long can the business process be interrupted? | **3 hours** — resume payroll by **13:00**, allowing an hour for reconciliation after a noon restoration. |

**Practice check.** Payroll returns at **11:30** with records through **09:30**. The team **meets the RTO** (90 minutes offline) but **misses the RPO** (30 minutes of data lost). Measure the RPO backward from the outage and the RTO forward.

### Which plan applies?

- **Business Continuity Plan (BCP)** — Sustains business processes, such as paying employees through an approved manual procedure.
- **Continuity of Operations (COOP) Plan** — Sustains mission-essential functions. The impact analysis starts with the **function**.
- **Disaster Recovery Plan (DRP)** — [NIST SP 800-34, Table 2-2](https://nvlpubs.nist.gov/nistpubs/legacy/sp/nistspecialpublication800-34r1.pdf#page=25) defines the DRP around moving operations to an **alternate site**.
- **Information System Contingency Plan (ISCP)** — Restores a **specific system** at the original or alternate site. The impact analysis prioritizes its components and dependencies.

## 1.8 Personnel security policies

*Jason Dion · Section 2 · Lecture 12 — Personnel Security Policies*

**CISSP exam focus (Dion).** Understand the three personnel control principles, the security benefits of candidate screening and hiring, employee agreements, and onboarding and offboarding. Apply personnel security throughout the employment lifecycle, including role changes.

### Personnel security principles

| Control | Unique responsibility | Payroll example |
|---|---|---|
| **Separation of Duties (SoD)** | Divide sensitive tasks among different people so no individual has excessive control. | One employee requests a bank-account change; another approves it. |
| **Least privilege** | Grant only the minimum permissions needed to perform assigned duties. | A payroll clerk can update payroll records but cannot administer the server. |
| **Need-to-know** | Grant access only to the specific information required for assigned duties. | A clerk can view records for their assigned employees, not everyone in the company. |

**Exam cue.** SoD divides **responsibilities**; least privilege limits **permissions**; need-to-know limits **information access**.

### Candidate screening and hiring

| Activity | Security purpose |
|---|---|
| **Job description** | Define minimum and preferred knowledge, skills, attributes and responsibilities before recruiting. |
| **Screen and interview** | Ask job-related questions; verify résumé, references and qualifications. Use consistent criteria to assess suitability. |
| **Background investigation** | Perform lawful, role-appropriate checks (e.g., employment history, criminal records or other checks relevant to trusted positions). |

**Exam cue.** Follow privacy, employment and anti-discrimination requirements. Publicly available information is not automatically unrestricted for hiring decisions. Use only relevant, legally permitted checks.

### Employment agreements and policies

Have employees acknowledge and sign applicable agreements before granting access. Document responsibilities, compliance obligations and consequences of violations. A signed acknowledgement provides evidence that the employee accepted the requirements.

| Agreement or policy | Unique purpose | Example |
|---|---|---|
| **Non-Disclosure Agreement (NDA)** | Protect confidential information, including after employment ends, according to its terms. Identify protected information, permitted disclosures and duration. | Employee cannot disclose a confidential design to a new employer. |
| **Non-compete agreement** | Restrict specified competitive employment or activities after departure, where legally enforceable. | Employee may be restricted from joining a defined competitor for a specified period. |
| **Acceptable Use Policy (AUP)** | Define permitted and prohibited use of organizational assets. | Prohibit unauthorized software installation on company laptops. |
| **Gift policy** | Limit gifts given or received to prevent improper influence, bribery and conflicts of interest. | Reject a supplier's gift that exceeds the permitted limit. |
| **Conflict of interest policy** | Identify and disclose personal interests that may compromise unbiased business decisions. | Disclose a family relationship with a potential supplier and follow the required approval process. |

**Exam cue.** NDA restricts **disclosure of information**; a non-compete restricts **competitive activities**. Non-compete enforceability varies by jurisdiction; do not memorize a fixed duration.

### Employment lifecycle — onboarding, transfers and offboarding

| Stage | Key security action |
|---|---|
| **Onboarding** | Complete required screening and agreements, provide security awareness training, obtain policy acknowledgement, then authorize only required access. |
| **Transfer / role change** | Review access; revoke privileges from the former role and grant only those needed for the new role. Prevent privilege accumulation. |
| **Voluntary termination** | Revoke system and facility access at the agreed effective departure time, following termination policy. |
| **Involuntary termination** | Coordinate with Human Resources (HR) and security; revoke access immediately at the approved termination point, before or alongside notification as appropriate. |

#### Offboarding checklist

- Revoke logical and physical access, including accounts, active sessions, tokens, keys and badges.
- Collect organizational property, such as laptops and mobile devices.
- Change shared passwords or other shared access credentials the departing employee knew, according to the required time in the termination policy.
- Remind the employee of continuing NDA and other applicable obligations; complete required exit documentation.
- Conduct the process with dignity, confidentiality and appropriate witnesses. Dion recommends two or more people witnessing involuntary termination to reduce disputes and confrontation.

**Exam cue.** Prioritize timely access revocation; do not wait for the employee to return equipment. Use least privilege and formal authorization throughout the lifecycle. Similar security and access requirements should be included in applicable vendor, consultant and contractor agreements (see [Supply Chain Risk Management](#111-supply-chain-risk-management-scrm)).

## 1.9 Risk management concepts

*Jason Dion · Sections 4–6 · Lectures 23–26, 29–34, 36–39*

### Purpose and exam focus

*Lecture 23 — Risk Management Concepts*

**Risk management** identifies, assesses, responds to and monitors risks to reduce them to an acceptable level and support business objectives.

- **Risk appetite** — overall amount and types of risk the organization is willing to take to achieve its objectives.
- **Risk tolerance** — acceptable limits for a particular risk or objective.
- **Risk ownership** — senior management establishes appetite and tolerance; authorized business/risk owners choose responses and accept residual risk. Security professionals assess risk and recommend controls.
- **Due care** — implement reasonable protection; **due diligence** — assess, monitor and improve that protection over time.

### Risk formula

**Risk = Threat × Vulnerability** (Dion's conceptual formula, not a numerical calculation).

| Concept | Unique meaning | Payroll example |
|---|---|---|
| [**Threat**](https://csrc.nist.gov/glossary/term/threat) | Potential cause of harm. | Power outage. |
| [**Vulnerability**](https://csrc.nist.gov/glossary/term/vulnerability) | Weakness that permits harm. | No backup power. |
| [**Risk**](https://csrc.nist.gov/glossary/term/risk) | Potential loss when a threat exploits a weakness. | Delayed salary payments. |

**Exam cue.** A risk scenario requires a relevant threat and vulnerability. Assess the risk level using **likelihood and impact**. Unknown threats or weaknesses may still exist.

### Four risk management activities

[National Institute of Standards and Technology (NIST) Special Publication (SP) 800-39](https://csrc.nist.gov/pubs/sp/800/39/final) — **Frame → Assess → Respond → Monitor**. Framing guides the other activities throughout the cycle.

| Activity | Purpose |
|---|---|
| **Frame** | Set the risk strategy, context, priorities and tolerance. |
| **Assess** | Identify threats and vulnerabilities; estimate likelihood and impact. |
| **Respond** | Choose and implement a risk response. |
| **Monitor** | Verify effectiveness and compliance; reassess as risks change. |

### Risk assessment

*Lecture 34 — Understanding Risk Assessments*

**Purpose:** Provide management with evidence for informed risk decisions. Risk assessment identifies, analyzes and evaluates risks; risk analysis estimates likelihood and impact. Dion notes that the terms are often used interchangeably on the exam.

[NIST SP 800-30, Revision 1](https://csrc.nist.gov/pubs/sp/800/30/r1/final) — four steps in order:

| Step | Unique purpose |
|---|---|
| 1. **Prepare** | Define purpose, scope, assumptions, constraints, information sources and assessment approach. |
| 2. **Conduct** | Identify and analyze risks; determine and prioritize their level. |
| 3. **Communicate and share results** | Present findings, uncertainties and business impact to decision-makers. |
| 4. **Maintain** | Monitor risk and update the assessment when conditions change. |

**Conducting the assessment:** Threat source → threat event → vulnerabilities and predisposing conditions → likelihood → impact → risk.

| Factor | Example |
|---|---|
| **Threat source** | Storm; for an adversary, consider capability, intent and targeting. |
| **Threat event** | Power outage. |
| **Vulnerability** | Payroll server has no backup power. |
| **Predisposing condition** | Site is in a storm-prone region. |
| **Likelihood** | Chance of an outage and resulting payroll disruption, considering controls. |
| **Impact** | Delayed salaries and disruption of dependent services. |

Combine likelihood and impact; compare risks with business risk tolerance. The assessment informs a decision, but does not authorize the assessor to accept risk.

### Risk analysis methods

*Lecture 36 — Conducting Risk Assessments*

| Method | When to use | Output |
|---|---|---|
| **Qualitative** | Quick prioritization using expert judgment and defined categories; useful when monetary data is limited. | Low, moderate, high. |
| **Quantitative** | Estimate measurable frequency and financial loss; compare safeguard costs and benefits. | Expected annual monetary loss. |
| **Hybrid** | Combine qualitative ranking with quantitative estimates where reliable data exists. | Prioritized risks and selected financial estimates. |

**Delphi technique** — experts submit anonymous, independent estimates in repeated rounds. A facilitator summarizes responses to help the group reach consensus without peer or authority bias.

#### Cost–benefit analysis (CBA)

**Example from Dion:** A web server is worth \$30,000; an incident causes 50% loss. A Web Application Firewall (WAF) costing \$30,000/year reduces expected incidents from 10 to 3 per year.

| Measure | Formula or meaning | Before | After |
|---|---|---:|---:|
| **Asset Value (AV)** | Monetary value, including relevant replacement, restoration and business costs. | \$30,000 | \$30,000 |
| **Exposure Factor (EF)** | Proportion lost per incident. | 50% | 50% |
| **Single Loss Expectancy (SLE)** | AV × EF | \$15,000 | \$15,000 |
| **Annualized Rate of Occurrence (ARO)** | Expected incidents/year (once in 4 years = 0.25). | 10 | 3 |
| **Annualized Loss Expectancy (ALE)** | SLE × ARO | \$150,000 | \$45,000 |

**Annual Cost of Safeguard (ACS)** = \$30,000/year.

- **Annual loss avoided** = ALE before − ALE after = \$105,000.
- **Net annual benefit** = (ALE before − ALE after) − ACS = **\$75,000**.
- **Total annual expected cost after treatment** = residual ALE + ACS = \$75,000.

**Exam cues.** The WAF reduces **frequency (ARO)**, not loss per incident (SLE). The break-even safeguard cost is \$105,000/year. ALE estimates expected loss, not guaranteed loss.

For discretionary controls, weigh **cost, benefit and security**. Spend less than the expected benefit where practical; consider business impact and mandatory requirements, not just the purchase price of the asset.

### Risk responses

*Lecture 24 — Risk Response and Monitoring*

| Response | Unique purpose | Example |
|---|---|---|
| **Mitigation (reduction)** | Reduce likelihood or impact. | Install backup power. |
| **Transfer (assignment)** | Shift specified financial loss or contractual responsibility. | Purchase insurance. |
| **Deterrence** | Discourage harmful action; a form of mitigation. | Display a login warning banner. |
| **Avoidance** | Stop or do not undertake the activity creating the risk. | Do not deploy an unnecessary internet-facing server. |
| **Acceptance** | Make an informed decision to retain risk within authorized limits. | Accept remaining outage risk after safeguards. |

- **Mitigation vs. avoidance:** Reduce risk vs. remove the activity creating the specific risk.
- **Transfer** does not transfer ultimate organizational accountability.
- **[Residual risk](https://csrc.nist.gov/glossary/term/residual_risk)** — risk remaining after treatment. Management accepts it explicitly or chooses further treatment; ignoring risk is not sound acceptance.

### Risk monitoring and continuous improvement

Monitor control effectiveness and compliance; reassess likelihood, impact and cost–benefit periodically and after changes; improve controls and retest. For example, review the WAF's effectiveness when a new application is deployed.

#### Risk maturity and heat maps

A [Risk Maturity Model (RMM)](https://www.rims.org/resources-and-tools/tools/risk-maturity-model) assesses how well an organization manages risk. Dion's maturity heat map shows **proactivity × effectiveness**, with color indicating average coverage. A typical risk heat map instead shows **likelihood × impact**.

#### Likelihood and impact matrix

Ratings from 1 to 5 give an illustrative **semi-quantitative** score (not a monetary loss estimate).

| Likelihood ↓ / Impact → | Very low (1) | Low (2) | Moderate (3) | High (4) | Very high (5) |
|---|:---:|:---:|:---:|:---:|:---:|
| **Very high (5)** | 🟨 5 | 🟧 10 | 🟧 15 | 🟥 20 | 🟥 25 |
| **High (4)** | 🟨 4 | 🟨 8 | 🟧 12 | 🟧 16 | 🟥 20 |
| **Moderate (3)** | 🟩 3 | 🟨 6 | 🟨 9 | 🟧 12 | 🟧 15 |
| **Low (2)** | 🟩 2 | 🟨 4 | 🟨 6 | 🟨 8 | 🟧 10 |
| **Very low (1)** | 🟩 1 | 🟩 2 | 🟩 3 | 🟨 4 | 🟨 5 |

**Exam cue.** Likelihood 5 × impact 3 = 15; reversing them gives the same score but more severe consequences. Re-score risks when conditions change; prioritize risks outside tolerance. Color thresholds depend on organizational criteria.

### Defense in depth and security controls

*Lecture 25 — Controls and Countermeasures*

[**Defense in depth**](https://csrc.nist.gov/glossary/term/defense_in_depth) — use multiple layers of protection so that failure of one does not expose the asset. Controls must reduce risk, support the business and comply with governance.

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

**Exam distinctions:**

- Category is **how** a control works; function is **what** it achieves. The same control can have multiple functions.
- Visible guard = deterrent; door alarm = detective; responding guard = corrective.
- Policy instructs = directive; stated penalties discourage = deterrent.
- MFA is normally preventive; it is compensating when used as an alternative to a required control that cannot be implemented directly.
- Corrective fixes a problem; recovery restores operations.

### Information Security Continuous Monitoring (ISCM)

*Lecture 26 — Continuous Monitoring*

Maintain ongoing awareness of security posture by assessing **all three control categories** against current threats and vulnerabilities. Security Information and Event Management (SIEM) and logs contribute evidence, but ISCM is not merely log monitoring. Continuous means frequent enough to respond to risk, not necessarily real-time.

#### Monitoring strategy

| Element | Question | Patch-management example |
|---|---|---|
| **Scope** | What is monitored? | Internet-facing servers. |
| **Method** | How is it assessed? | Scans and manual validation. |
| **Frequency** | How often? | Daily, and after major changes. |
| **Metric** | How is effectiveness measured? | Percentage of servers without overdue critical patches. |

Document these elements and targets in the continuous monitoring plan. Consider production, recovery and third-party environments as applicable.

#### Six-step monitoring cycle (NIST SP 800-137)

[NIST SP 800-137](https://csrc.nist.gov/pubs/sp/800/137/final) — know the steps in order.

| Step | Purpose |
|---|---|
| 1. **Define** | Set the strategy based on risk tolerance and asset criticality. |
| 2. **Establish** | Define scope, methods, frequencies, metrics and targets. |
| 3. **Implement** | Collect monitoring data and evidence. |
| 4. **Analyze and report** | Evaluate results and communicate findings to management. |
| 5. **Respond** | Act on authorized risk decisions and verify corrective actions. |
| 6. **Review and update** | Adjust the strategy and program as risks change; repeat. |

**Related standard:** [ISO/IEC 27004](https://www.iso.org/standard/64120.html) (International Organization for Standardization / International Electrotechnical Commission) — monitoring, measurement, analysis and evaluation of information security performance and Information Security Management System (ISMS) effectiveness.

**Exam focus (Dion):** Know the purpose and six steps of ISCM. The three tiers (organization → mission/business processes → information systems) explain the flow of strategy and monitoring feedback; detailed tier responsibilities need not be memorized.

### Control assessments

*Lectures 37–38 — Control Assessments and Privacy Control Assessments*

A control assessment verifies whether a control is correctly implemented, effective and meets requirements. Assess before production and throughout the system life cycle.

**Privacy focus:** [Personally Identifiable Information (PII)](https://csrc.nist.gov/glossary/term/personally_identifiable_information) identifies a person alone or in combination with other data. Dion emphasizes the General Data Protection Regulation (GDPR) and Health Insurance Portability and Accountability Act (HIPAA).

| Assessment | Unique purpose | Payroll example |
|---|---|---|
| **[Security Control Assessment (SCA)](https://csrc.nist.gov/glossary/term/security_control_assessment)** | Verify security control implementation and effectiveness. | Check that self-approval of bank changes is blocked. |
| **[Privacy Threshold Analysis (PTA)](https://www.aphis.usda.gov/privacy/pta-pia-sorn)** | Screen for PII and decide whether a Privacy Impact Assessment is required. | Will a new report include employees' account numbers? |
| **[Privacy Impact Assessment (PIA)](https://csrc.nist.gov/glossary/term/privacy_impact_assessment)** | Assess likelihood and severity of harm to individuals from personal data processing. | Could exposing those numbers lead to fraud? |
| **[Privacy Control Assessment (PCA)](https://csrc.nist.gov/glossary/term/privacy_control_assessment)** | Verify privacy controls work and meet regulatory and policy requirements. | Are account numbers hidden from managers in screens and exports? |

**Privacy flow:** Suspect PII → PTA → PIA (if required) → select and implement controls → PCA → remediate, retest and monitor.

#### Privacy impact assessment checklist

[NIST SP 800-122](https://csrc.nist.gov/pubs/sp/800/122/final) — throughout the System Development Life Cycle (SDLC), ask: What personal data is collected, why and how is it used? Who receives it, where is it stored and how is it protected? Could less data be collected or shared? Document risks, alternatives and decisions.

#### Control evaluation

Evaluate **cost** (proportionate to expected benefit), **benefit** (business problem solved) and **security** (risk reduction and compliance). Mandatory controls still apply.

#### Security and privacy control assessment process

[NIST SP 800-53A, Revision 5](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final) uses the same four activities for security and privacy assessments; the first two are pre-assessment activities.

**Memory aid (Dion):** Privacy Drives Continuous Assessment (PDCA) — **Prepare → Develop → Conduct → Analyze**. Different from the Plan–Do–Check–Act cycle.

| Step | What happens |
|---|---|
| 1. **Prepare** | Define objectives, scope, schedule and stakeholders; collect security/privacy plans and evidence. |
| 2. **Develop the assessment plan** | Identify controls, procedures, test criteria and resources. Obtain approval before testing. |
| 3. **Conduct** | Follow the approved plan, test controls, document findings and prepare the assessment report. |
| 4. **Analyze results** | Evaluate deficiencies and risks; recommend remediation, prioritize by severity, update plans and obtain management decisions. |

**Assessment planning:** Specify objectives and scope, personnel, objective pass/fail criteria, repeatable procedures, dependencies and reference standards. Protect assessment artifacts containing PII. Escalate out-of-scope findings before expanding tests.

#### Conducting the assessment

| Method | How evidence is obtained | Example |
|---|---|---|
| **Examine** | Inspect documentation, logs and configurations. | Review the approval audit log. |
| **Interview** | Ask staff about the control or process. | Ask who can approve bank changes. |
| **Test** | Exercise a control and compare actual with expected results. | Verify that the system blocks self-approval. |

**Exam trap:** NIST uses examine, interview and **test**; Payment Card Industry Data Security Standard (PCI DSS) uses examine, interview and **observe**. A scan alone does not establish compliance.

#### Privacy remediation and monitoring

- **Assessment report** — scope, approach, evidence, actual vs. expected results, findings, risks and business impact.
- **[Plan of Action and Milestones (POA&M)](https://pages.nist.gov/OSCAL/learn/concepts/layer/assessment/poam/)** — tracks corrective actions prioritized by severity, owners, deadlines and resources (including applicable regulatory deadlines).
- **Retest and monitor** — verify fixes using repeatable tests and Key Performance Indicators (KPIs). Example: after removing account numbers from a manager's payroll export, measure the percentage of exports exposing prohibited fields (target 0%).

The assessor reports findings and recommends action; management makes risk decisions. Detailed assessment role assignments, collaboration tools and report templates are not memorization priorities.

### Risk management frameworks

*Lectures 29–33 — Risk and security frameworks*

| Framework or standard | Unique purpose |
|---|---|
| **NIST Risk Management Framework (RMF)** | Manage system and organizational security/privacy risk through control assessment and authorization. |
| **NIST Cybersecurity Framework (CSF)** | Describe and communicate desired cybersecurity outcomes. |
| **ISO/IEC 27001** | Requirements for a certifiable ISMS. |
| **ISO/IEC 27002** | Guidance for selecting and implementing information security controls. |
| **ISO 31000** | Guidance for managing all types of organizational risk. |
| **COSO Enterprise Risk Management (ERM)** — Committee of Sponsoring Organizations of the Treadway Commission | Integrate enterprise risk with governance, strategy and performance. |
| **Sherwood Applied Business Security Architecture (SABSA)** | Trace security architecture to business objectives. |

*Lectures 32 and 39:* [PCI DSS requirements and assessments](#payment-card-industry-data-security-standard-pci-dss) are consolidated in Section 1.4.

#### National Institute of Standards and Technology (NIST) Risk Management Framework (RMF)

*Lecture 29*

[NIST SP 800-37, Revision 2](https://csrc.nist.gov/pubs/sp/800/37/r2/final) integrates security and privacy throughout the system life cycle. Revision 2 added **Prepare** to the earlier six steps.

| Step | Purpose |
|---|---|
| 1. **Prepare** | Establish risk strategy, responsibilities and common controls. |
| 2. **Categorize** | Rate the impact of loss of Confidentiality, Integrity and Availability (CIA) as low, moderate or high. |
| 3. **Select** | Select and tailor security/privacy controls based on risks, impact and requirements. |
| 4. **Implement** | Deploy controls and document implementation. |
| 5. **Assess** | Verify controls are correctly implemented and effective. |
| 6. **Authorize** | Authorizing Official (AO) decides whether residual risk is acceptable and whether to authorize operation. |
| 7. **Monitor** | Track risk, changes and control effectiveness; revisit earlier steps when needed. |

- **Inherited (common) controls:** A hosted server may inherit access controls and fire suppression from the data center. Identify the provider, verify coverage and address gaps.
- **Authorization to Operate (ATO):** The AO, not the assessor, authorizes operation. No universal authorization duration. The [authorization package](https://csrc.nist.gov/pubs/sp/800/37/r2/final) includes security/privacy plans, assessment reports, POA&M and an executive summary.
- **Exam trap:** SP 800-39 **Assess** estimates risk; RMF **Assess** evaluates controls. Know all seven RMF steps in order.

#### NIST Cybersecurity Framework (CSF)

*Lecture 30*

The CSF helps organizations manage and communicate cybersecurity risk and outcomes. It is generally voluntary unless required. CSF defines outcomes; RMF defines a risk management and authorization process. They can be used together.

**Three components**

| Component | Question answered |
|---|---|
| **Core** | What outcomes should we achieve? Functions → categories → subcategories. |
| **Tiers** | How rigorously do we govern and manage cybersecurity risk? |
| **Organizational Profiles** | Where are we now (current) and where do we want to be (target)? |

**Profile example:** Current — only administrators use MFA. Target — all payroll users use MFA. The gap guides improvement priorities. Informative references map outcomes to supporting standards and controls.

**[Four tiers](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.1302.pdf)**

| Tier | Unique characteristic |
|---|---|
| **1 · Partial** | Ad hoc and reactive. |
| **2 · Risk Informed** | Risk practices are approved but inconsistently applied. |
| **3 · Repeatable** | Formal, consistent organization-wide practices. |
| **4 · Adaptive** | Continually adapt using lessons and emerging threats. |

Tiers describe rigor; they are not maturity ratings, assurance levels or percentages of implementation. Tier 4 is not mandatory.

**Core functions:** [CSF 1.1](https://nvlpubs.nist.gov/nistpubs/cswp/nist.cswp.04162018.pdf), used by Dion, has five functions; [CSF 2.0](https://doi.org/10.6028/NIST.CSWP.29) adds **Govern**, previously part of Identify. Functions work together continuously, not as a fixed sequence.

| Function | Unique purpose | Example |
|---|---|---|
| **Govern (2.0)** | Set strategy, policy, responsibility and oversight. | Assign payroll ownership. |
| **Identify** | Understand assets, business functions, data flows and risks. | Inventory payroll systems. |
| **Protect** | Safeguard assets and data. | Access control, training, patching, backups. |
| **Detect** | Discover and analyze security events. | Alert on an abnormal salary transfer. |
| **Respond** | Contain/manage incidents and communicate. | Suspend the transfer and notify the bank. |
| **Recover** | Restore services and communicate recovery. | Restore payroll and reconcile payments. |

**Exam cues:** Creating backups = Protect; restoring from backup = Recover. In CSF 2.0, improvement from exercises is **Identify → Improvement**; putting response/recovery plans into action is Respond/Recover. Know components, tiers and functions, not detailed category or control mappings.

#### ISO/IEC 27001:2022 and ISO/IEC 27002:2022

*Lecture 31*

| Standard | Purpose |
|---|---|
| **[ISO/IEC 27001](https://www.iso.org/standard/27001)** | Certifiable requirements for establishing, implementing, maintaining and improving an Information Security Management System (ISMS) to protect CIA and manage risk. |
| **[ISO/IEC 27002](https://www.iso.org/standard/75652.html)** | Guidance on information security controls; not a standalone certification standard. |

**Remember:** 27001 defines ISMS requirements; 27002 provides control guidance. Clauses 4–10 contain mandatory management-system requirements (0–3 are introductory).

| Clause | Unique purpose |
|---|---|
| **4 · Context** | Define organizational context, interested parties, requirements and scope. |
| **5 · Leadership** | Management commitment, policy and responsibilities. |
| **6 · Planning** | Security objectives, risk assessment and risk treatment planning. |
| **7 · Support** | Resources, competence, awareness, communication and documentation. |
| **8 · Operation** | Implement and operate controls; assess and treat risk. |
| **9 · Performance evaluation** | Monitor, measure, audit and conduct management review. |
| **10 · Improvement** | Correct nonconformities, address causes and verify corrective actions. |

**Annex A and the [Statement of Applicability (SoA)](https://committee.iso.org/files/live/sites/jtc1sc27/files/resources/ISO-IECJTC1-SC27-WG1_N3298_Auditing%20Practices%20Note%20-%20SoA.pdf).** Annex A has 93 reference controls across four themes: organizational, people, physical and technological. Select necessary controls based on risk and obligations, compare with Annex A (Clause 6.1.3) to avoid omissions, and document necessary controls, inclusion/exclusion justification and implementation status in the SoA. Not every Annex A control is mandatory.

**Exam focus:** Know the scope → leadership → plan → support → operate → evaluate → improve flow, not individual subclauses or controls. Clause 9 finds a gap; Clause 10 fixes its cause and verifies the correction.

#### International Organization for Standardization (ISO) 31000:2018

[ISO 31000](https://www.iso.org/standard/31000) provides guidance for managing any type of risk. Goal: **create and protect value**.

**Eight principles (Clause 4)**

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

**Framework (Clause 5):** Leadership and commitment drive integration, design, implementation, evaluation and improvement.

**Process (Clause 6):** Scope, context and criteria → risk assessment (identify → analyze → evaluate) → treatment. Communication, monitoring, review, recording and reporting occur throughout.

**Exam focus (Dion):** Know the principles and the overall purpose; no need to memorize detailed framework or process steps.

#### Committee of Sponsoring Organizations of the Treadway Commission (COSO)

[COSO Enterprise Risk Management (ERM)](https://www.coso.org/enterprise-risk-management) integrates risk with strategy and business performance.

| Five components | Unique purpose |
|---|---|
| **Governance and culture** | Oversight, responsibilities and expected conduct. |
| **Strategy and objective-setting** | Align objectives with risk appetite. |
| **Performance** | Assess/prioritize risks and choose responses. |
| **Review and revision** | Evaluate performance and adjust the approach. |
| **Information, communication and reporting** | Share risk information with stakeholders. |

**Exam trap:** COSO ERM manages enterprise risk; COSO's separate [Internal Control—Integrated Framework](https://www.coso.org/internal-control) supports internal control over financial reporting under Sarbanes-Oxley Act (SOX) Section 404. See Section 1.3.

#### Sherwood Applied Business Security Architecture (SABSA)

*Lecture 33*

[SABSA](https://sabsa.org/sabsa-executive-summary/) is a business-driven, risk-focused enterprise security architecture methodology. **Traceability** connects every security requirement and design decision to a business objective. It integrates existing standards rather than replacing them.

**Life cycle:** Strategy & Planning → Design → Implement → Manage & Measure (feedback to planning).

| Layer | Viewpoint | Unique purpose |
|---|---|---|
| **Contextual** | Business | Business needs, scope and risks — pay employees accurately and on time. |
| **Conceptual** | Architect | Security objectives and principles — ensure integrity and separation of duties. |
| **Logical** | Designer | Product-independent security services and rules — independent approval workflow. |
| **Physical** | Builder | Actual architecture and technologies — payroll application, identity service and protected database. |
| **Component** | Tradesman | Specific products, configuration and integration — configure roles and approval rules. |
| **Service Management** | Manager | Operate, monitor and improve security services — review logs and track performance. |

**SABSA matrix:** Six layers × six questions — **What** (assets), **Why** (motivation), **How** (processes), **Who** (people), **Where** (location), **When** (time). Understand how requirements trace from business needs to implementation.

**Exam focus (Dion):** Know the six layers, their viewpoints and unique purposes, life cycle and matrix concept; not every matrix cell.

## 1.10 Threat modeling

### Threat intelligence

[Threat intelligence](https://csrc.nist.gov/pubs/sp/800/150/final) combines external reports with internal evidence to improve **situational awareness** and guide defenses.

- An **Indicator of Compromise (IoC)** is a clue to investigate, such as a domain linked to fraudulent payroll emails.
- **Tactics, Techniques and Procedures (TTPs)** describe an attacker’s goal, method and specific actions. If fraudsters impersonate employees to redirect pay, verify account changes through a trusted channel.

### When to model threats

[Threat modeling](https://devguide.owasp.org/en/04-design/01-threat-modeling/) identifies what could go wrong and prioritizes safeguards. The **attack surface** includes all the ways someone could access or influence a system.

- **Proactive** — Anticipate threats during design and reduce the attack surface **before deployment**. Limit who can request bank changes and require a second approver.
- **Reactive** — Update the model **after deployment** in response to new evidence. An incident may reveal that help desk requests also need a second approver.

### Three ways to identify threats

| Focus | Starting question | Payroll example |
|---|---|---|
| **Attacker-focused** | Who might cause harm, and what do they want? | A fraudster wants to divert a salary payment. |
| **Asset-focused** | What is valuable, and what harm could it suffer? | Unauthorized changes threaten the integrity of employees’ bank details. |
| **System-focused** | Where could the software or process fail? | The portal checks for a second approval, but the help desk workflow skips it. |

### Threat modeling methodologies

#### NIST data-centric system threat modeling

The [National Institute of Standards and Technology (NIST) draft Special Publication 800-154](https://csrc.nist.gov/pubs/sp/800/154/ipd) follows **specific data** through a system.

1. **Identify and characterize the system and data.** Trace employee bank details from the payroll portal to the payment file.
2. **Select attack vectors.** Choose plausible ways the data could be compromised, such as a fraudulent change request through the help desk.
3. **Characterize security controls.** Map each vector to safeguards such as identity verification and independent approval.
4. **Analyze the model.** Identify gaps and remaining risk. Does the help desk enforce the same approvals as the portal?

#### Process for Attack Simulation and Threat Analysis (PASTA)

[PASTA](https://versprite.com/resources/blog/what-is-pasta-threat-modeling/) links **business objectives** to technical threats and business consequences in **seven stages**.

| Stage | Payroll example |
|---|---|
| 1. **Define objectives** | Pay the right employee on time. |
| 2. **Define technical scope** | Include the portal, help desk system and payment service. |
| 3. **Application decomposition** | Trace the data flow from request to approval and mark trust boundaries. |
| 4. **Threat analysis** | A fraudster could impersonate an employee to redirect pay. |
| 5. **Vulnerability and weakness analysis** | A help desk request can proceed without independent approval. |
| 6. **Attack modeling and simulation** | Walk through a fictitious request to see whether the controls would stop it. |
| 7. **Risk analysis and management** | Weigh likelihood and financial harm, prioritize fixes and assign an owner. |

#### OCTAVE Allegro

[Operationally Critical Threat, Asset, and Vulnerability Evaluation (OCTAVE) Allegro](https://www.sei.cmu.edu/library/introducing-octave-allegro-improving-the-information-security-risk-assessment-process/) assesses risk to **information assets** in **four phases and eight steps**.

| Phase | Steps |
|---|---|
| 1. **Establish drivers** | **1**. Define how to rate harm, such as financial loss or missed paydays. |
| 2. **Profile assets** | **2**. Describe the data and its protection needs. **3**. Identify the people, systems and physical records that hold it (its **containers**). |
| 3. **Identify threats** | **4**. Flag a concern, such as unchecked changes. **5**. Describe a scenario in which a false request redirects pay. |
| 4. **Identify and mitigate risks** | **6**. Identify the risk of missed pay. **7**. Rate it using the criteria from step 1. **8**. Choose a response, such as independent approval. |

#### Other methods

| Method | Exam cue |
|---|---|
| [**Trike**](https://trike.sourceforge.net/home.shtml) | Open-source, risk-based method. Map **who may do what to each asset**. |
| [**Visual, Agile, and Simple Threat (VAST) modeling**](https://sei.cmu.edu/blog/threat-modeling-12-available-methods/) | Supports **Agile development** at scale with separate application and operational threat models. |

## 1.11 Supply Chain Risk Management (SCRM)

*Jason Dion · Section 4 · Lecture 27*

Assess each supplier, vendor and service provider for security risks and potential disruptions. Prioritize those with sensitive data access or whose failure could interrupt critical operations.

### Supply chain risks

| Risk | Example | Safeguard |
|---|---|---|
| **Unintentional failure** | Inadequate personnel screening, weak security practices or unreliable deliveries. | Check screening procedures and qualify a backup supplier. |
| **Product tampering or counterfeiting** | A supplier delivers an altered or counterfeit component. | Buy from approved sources and verify authenticity before use. |
| **Service provider exposure** | A provider exposes sensitive data or intellectual property, or an outage disrupts operations. | Limit access and test recovery arrangements. |

### Security requirements and acquisition

1. **Before purchase**, define minimum security requirements for goods and services. Include applicable legal and regulatory obligations in the acquisition policy.
2. **In the contract**, specify supplier duties. Use a **Service Level Agreement (SLA)** for measurable targets, such as notifying the customer within four hours of confirming an incident.
3. **During service**, [verify compliance](https://csrc.nist.gov/pubs/sp/800/161/r1/upd1/final) and reassess suppliers when their access, services or risk changes.

### Supplier assessments

| Method | Evidence to look for |
|---|---|
| **On-site assessment** | Visit the supplier, interview staff and observe actual practices. |
| **Documentation review** | Examine policies, procedures and records, such as incident tickets and notification timestamps. |
| **Third-party audit** | An independent auditor evaluates controls and reports findings. Check which services and dates the audit covers. |

**Exam cue.** “On-site” tells you **where** the assessment happens. “Third-party” tells you **who** performs it. An independent auditor can do both an on-site visit and a documentation review.

### Supply chain frameworks

| Reference | Exam focus |
|---|---|
| [National Institute of Standards and Technology Interagency Report (NIST IR) 7622](https://csrc.nist.gov/pubs/ir/7622/final) | *Notional Supply Chain Risk Management Practices for Federal Information Systems*. |
| [Committee on National Security Systems Directive (CNSSD) 505](https://archive.dni.gov/files/NCSC/documents/supplychain/CNSSD_505_Final2-891B85C3-.pdf) | Supply chain risk management requirements for **United States national security systems**. |
| [International Organization for Standardization (ISO) 28000:2022](https://www.iso.org/standard/79612.html) | **Security management system** requirements, including supply chain security, across industries. |

## 1.12 Security awareness

*Jason Dion · Section 2*

- **Main goal** — Build safer habits. Senior management leads the change.
- **Responsibilities** — Teach staff their security duties.
- **Compliance** — Meet [Governance, Risk and Compliance (GRC)](https://www.isc2.org/landing/governance-risk-compliance) requirements.
- **Examples** — Posters, banners and flyers in busy areas, weekly newsletters, blog updates, videos, seminars and webinars.
- **Security champion** — Promotes the program within the team on management’s behalf.
- **Gamification** — Uses points, badges or challenges to encourage participation.

**Lecture 5 focus.** Security awareness helps staff recognize social engineering, including phishing and impersonation.

**Payroll example.** An email claims to be from an employee asking to redirect their salary. Staff should verify the request through a trusted channel and report suspected phishing.

### Social engineering methods

| Method | What to look for |
|---|---|
| **Pretexting** | A **made-up story** to gain trust or create guilt. |
| **Quid pro quo** | An **exchange**. Someone offers help or a reward in return for sensitive information or access. |
| **Spam over Internet Telephony (SPIT)** | Unsolicited **internet calls**, often prerecorded. |
| **Spam over Instant Messaging (SPIM)** | Unsolicited **chat messages**, often with a link. |

**Exam cue.** A fake bank alert sent to thousands of chat users combines **pretexting** (the story) and **SPIM** (the channel).
