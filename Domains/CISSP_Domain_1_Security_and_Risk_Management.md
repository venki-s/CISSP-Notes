# CISSP Domain 1 — Security and Risk Management

**Read these notes in objective order.** Understand the concept and the sequence, review the highlighted exam cues, then open the relevant [Domain 1 Reference Tables](CISSP_Domain_1_Reference_Tables.md) link when you need detailed steps or comparisons. The main notes intentionally contain no tables.

## Reading route

- [1.1 Professional ethics](#11-professional-ethics)
- [1.2 Information security concepts](#12-information-security-concepts)
- [1.3 Security governance](#13-security-governance)
- [1.4 Laws, regulations and industry standards](#14-laws-regulations-and-industry-standards)
- [1.5 Investigation types and requirements](#15-investigation-types-and-requirements)
- [1.6 Security policies, standards, procedures and guidelines](#16-security-policies-standards-procedures-and-guidelines)
- [1.7 Business continuity requirements](#17-business-continuity-requirements)
- [1.8 Personnel security policies](#18-personnel-security-policies)
- [1.9 Risk management concepts](#19-risk-management-concepts)
- [1.10 Threat modeling](#110-threat-modeling)
- [1.11 Supply Chain Risk Management (SCRM)](#111-supply-chain-risk-management-scrm)
- [1.12 Security awareness](#112-security-awareness)

## Security Management Concepts

*Jason Dion · Section 2 · Lecture 5*

Security management helps an organization meet its goals and maintain client trust. Dion highlights three decisions for the **CISSP exam** — which ethical duty applies, how to balance security with business needs, and who should handle a task or incident.

- **Lecture 6 —** [1.1 Code of Ethics](#11-professional-ethics). Apply the ISC2 canons to a dilemma and consider how the decision affects society.
- **Lecture 7 —** [1.2 Information security concepts](#12-information-security-concepts). Apply all five properties — confidentiality, integrity, availability, authenticity and non-repudiation. Dion flags these for detailed study.
- **Lecture 8 —** [1.3 Business alignment](#aligning-security-with-business-objectives). Choose safeguards that fit the organization’s goals, culture and operations.
- **Lecture 9 —** [1.3 Roles and responsibilities](#organizational-roles-and-responsibilities). Identify who is responsible for a given task or incident.
- **Lecture 10 —** [1.12 Security awareness](#112-security-awareness). Explain how an awareness program helps employees protect assets and recognize phishing.
- **Lecture 11 —** [1.12 Social engineering](#social-engineering-methods). Recognize how impersonation exploits trust to obtain sensitive information.
- **Lecture 12 —** [1.8 Personnel security policy](#18-personnel-security-policies). Follow access decisions from pre-employment screening through post-employment restrictions.
- **Lecture 13 —** [7.15 Personnel safety and security](CISSP_Domain_7_Security_Operations.md#715-personnel-safety-and-security). Review employee safety in Domain 7. Dion introduces the topic here.

---

## 1.1 Professional ethics

**Study flow:** Professional obligations → four canons → apply the correct duty to a scenario.

### ISC2 Code of Ethics

*Jason Dion · Section 2 · Lecture 6*

**Ethics** are the moral principles that guide professional conduct and decisions.

> **CISSP exam focus (Dion):** Know all four canons and apply them to organizational scenarios. Understand the importance of **integrity and accountability** in ethical decisions.

**Code and preamble.** Maintaining high ethical standards toward society, principals and fellow professionals is a condition of ISC2 certification.

- Members must support and follow the Code. Knowing or intentional violations can lead to peer review and possible certification revocation.
- Members who observe another ISC2 member violating the Code must follow the ethics complaint procedure. Failure to do so may itself breach **Canon IV**.

**PAPA** helps recall the four mandatory canons in order — **P**rotect → **A**ct → **P**rovide → **A**dvance.

- **I —** **Protect** society, the common good, necessary public trust and confidence, and the infrastructure. *Dion:* Protect everything you are responsible for.
- **II —** **Act** honorably, honestly, justly, responsibly, and legally. *Dion:* Act with good intentions.
- **III —** **Provide** diligent and competent service to principals. *Dion:* Provide your best efforts.
- **IV —** **Advance** and protect the profession. *Dion:* Advance your skills and help others develop theirs.

**Principals** are the employers or clients you serve. **Principles** are the rules or values that guide your conduct.

All four canons are mandatory. Dion emphasizes that the situation determines which canon applies.

**Application:** I — public welfare and societal impact; II — honest, lawful conduct and accountability; III — competence, reliability and avoiding conflicts of interest; IV — mentoring and advancing the profession.

**Dion’s example — Cambridge Analytica.** Before permitting access to users’ personal data, assess the purpose, authorization, consent and societal impact. Protect privacy and challenge unauthorized access (Canon I). The settlement details are background to the ethical scenario.

> **Section 2 quiz:** A virus on an internal server could spread and disrupt services others rely on. Preventing wider harm to people and infrastructure points to **Canon I**.

**Reference table:** [Four ethical canons](CISSP_Domain_1_Reference_Tables.md#ethical-canons).

### Ethics complaints — standing of the complainant

Under [ISC2's Ethical Complaint Procedures](https://www.isc2.org/ethics), who can file a complaint depends on the canon allegedly violated. The complainant must claim to have been harmed by the alleged conduct.

- **Canons I and II** — Any member of the public.
- **Canon III** — Principals (those with an employer or contractor relationship with the certificate holder).
- **Canon IV** — Other certified or licensed professionals who also subscribe to a professional code of ethics.

Complaints must identify the relevant canon and be submitted in writing as a sworn affidavit.

> **Exam cue (practice question):** I and II → Public; III → Principals; IV → Professionals. Disclosing confidential CISSP exam content violates Canon IV; a qualifying professional can file an ethics complaint.

### Applying the canons to a software release

- **I — Public safety.** Escalate a defect that could put patients at risk, even if the release is delayed.
- **II — Honest conduct.** Refuse to report a failed safety test as a pass.
- **III — Competent service.** Bring in a qualified specialist if you lack the expertise to validate the fix.
- **IV — The profession.** Teach peers what the team learned while protecting confidential information.

> **Exam cue:** If two canons seem relevant, identify the exact duty the question asks about. The danger to patients points to **I**. Falsifying the test report points to **II**. Learning a new technology to deliver competent service points to **III**. Mentoring other professionals points to **IV**. Failure to follow the ethics complaint procedure may also violate **IV**.

[ISC2 Code of Ethics](https://www.isc2.org/ethics) · [CISSP exam outline](https://www.isc2.org/certifications/cissp/cissp-certification-exam-outline)

---

## 1.2 Information security concepts

**Study flow:** Confidentiality, integrity and availability → authenticity and non-repudiation → identify the property affected.

*Jason Dion · Section 2 · Lecture 7*

> **CISSP exam focus (Dion):** Understand the purpose of all five [security properties](https://www.isc2.org/certifications/cissp/cissp-certification-exam-outline) and recognize their application in scenarios. Detailed cryptographic mechanisms are taught in later lectures.

### Confidentiality, Integrity and Availability (CIA) triad

- **Confidentiality** — Prevent unauthorized disclosure (reading or viewing). **Controls:** Encrypt data at rest, verify identity and enforce access permissions. **Exam question:** Could someone without permission see salary details?
- **Integrity** — Prevent or detect unauthorized alteration (including accidental changes). **Controls:** Compare hashes against a trusted reference, restrict modification rights, and use change and configuration management. **Exam question:** Has anyone changed the approved amount without authorization?
- **Availability** — Ensure timely access for authorized users and processes. **Controls:** Redundant network links, denial-of-service protection and recovery capabilities. **Exam question:** Can staff access payroll in time to meet the bank cutoff?

**DAD (Disclosure, Alteration, Destruction/Deletion).** Unauthorized disclosure violates confidentiality, unauthorized alteration violates integrity, and deletion or disruption that prevents timely access violates availability. A Denial of Service (DoS) attack affects availability even when data remains intact.

**Availability example.** Redundant links between the Demilitarized Zone (DMZ) and internal network reduce outage risk. Also consider dependencies such as authentication servers and administrator workstations needed to restore services. Determine how quickly data must be accessible based on business needs.

### Authenticity and non-repudiation

- **[Authenticity](https://csrc.nist.gov/glossary/term/authenticity)** — Establish that a subject, source or action is genuine. **Mechanism:** Authentication verifies a claimed identity or source. **Exam question:** Did the request to change bank details really come from the employee?
- **[Non-repudiation](https://csrc.nist.gov/glossary/term/non_repudiation)** — Provide evidence linking an action or message to its originator so they cannot credibly deny it later. **Mechanism:** Digital signatures, with trustworthy identity binding and key protection. **Exam question:** If the manager later denies approving the change, what evidence proves the approval?

**Identification vs. authentication.** Entering a username claims an identity (identification). Providing a password or other authentication factor verifies that claim (authentication). Authenticity is the property of being genuine.

> **Exam cue:** Hashing checks whether content changed when compared with a trusted digest. Authentication establishes identity or source. A digital signature can support integrity, authenticity and non-repudiation. If the scenario specifically asks for evidence against later denial, choose **non-repudiation**.

**Reference table:** [Five security properties](CISSP_Domain_1_Reference_Tables.md#five-security-properties).

---

## 1.3 Security governance

**Study flow:** Business objectives and governance → planning → roles → due care and diligence → frameworks.

### Aligning security with business objectives

*Jason Dion · Section 2 · Lecture 8*

> **CISSP exam focus (Dion):** Security supports the business, governance flows from the top down, know the purpose and timeframes of the three security plans, and assess security risks in acquisitions, divestitures and other organizational changes.

**Governance** sets direction and accountability, aligns security with business goals, and guides ethical decisions consistent with laws, regulations and standards. **Compliance** verifies adherence to applicable requirements. Security should enable the business while managing risk and avoiding unnecessary disruption. Select safeguards that fit business objectives, culture and operations.

- **Senior management — Define and approve policy.** Set the security vision, objectives, direction and resources. Business leadership retains overall accountability.
- **Middle management — Translate policy into action.** Develop standards, processes, procedures and other artifacts.
- **Security personnel and staff — Implement and operate.** Put approved requirements into practice and follow them.

**Top-down approach.** Senior management support is essential. Integrate security into change management, the System Development Life Cycle (SDLC), software development and Development and Operations (DevOps), with planning, training, assessments and audits.

**Planning sequence:** Strategic (3–5 years: long-term vision) → Tactical (9–12 months/about 1 year: projects and milestones) → Operational (1–3 months: short-term implementation).

**Plan flow.** Strategic goals → Tactical projects → Operational tasks. Operational results contribute toward tactical milestones and strategic goals. Plans should adapt as the business changes.

**Payroll example.** Require a second approver for changes to bank details. Let unaffected payments proceed so a suspicious request won’t delay everyone’s pay.

**Reference table:** [Governance and planning](CISSP_Domain_1_Reference_Tables.md#governance-and-planning).

#### Organizational changes

- **Acquisition** — Evaluate the incoming organization's risks, controls, data and compliance before integration. Align acquired systems and responsibilities with organizational security policies.
- **Divestiture** — Securely transfer or remove data and systems, revoke unnecessary access, and address retention, legal obligations and shared dependencies.
- **Governance committee** — Oversee purchases, sales and transitions, review legal and regulatory obligations, and coordinate transfer of roles and responsibilities.

> **Exam cue — Acquisition vs. divestiture:** Acquisition focuses on consolidating security functions and policies and integrating security tools. Divestiture focuses on separation, with particular emphasis on protecting intellectual property and confidential information as the business unit becomes independent. Intellectual property protection matters in both, but is a greater concern during divestiture in this comparison.

> **Exam cue:** A purchase, sale or organizational restructuring triggers review and update of applicable **strategic, tactical and operational security plans**.

### Organizational roles and responsibilities

*Jason Dion · Section 2 · Lecture 9 and quiz*

> **CISSP exam focus (Dion):** Know the responsibilities in four categories — executive, security, data and system roles. Pay particular attention to the **data owner, data custodian and data steward**. Authority and accountability originate with executive leadership, while responsibilities are delegated to specialists.

#### Executive roles

- **Chief Executive Officer (CEO)** — Overall business leadership, mission, vision and executive accountability for security. Delegates responsibility while retaining accountability.  
  *Example:* Sponsors secure payroll and ensures it meets business and compliance objectives.
- **Chief Financial Officer (CFO)** — Financial strategy, assets and liabilities, accounting, investment and budgets.  **Example:** Approves payroll security funding in coordination with security leadership.
- **Chief Information Officer (CIO)** — Organization-wide information technology and information systems vision and strategy.  
  *Example:* Sets the strategy for payroll's technology and cloud migration.
- **Chief Information Security Officer (CISO)** — Security program vision and strategy, top-down security direction, Governance, Risk and Compliance (GRC), and adequate security resources.  
  *Example:* Sets payroll security objectives and works with the CFO to fund safeguards.
- **Board or committee** — Governance oversight and decisions. May commission specialized working groups (tiger teams or trade study teams) to assess proposals and report costs, resources and feasibility.  
  *Example:* Reviews a payroll cloud migration proposal and decides whether to proceed or defer.

The CISO role may not exist in every organization. The CIO or other leadership can designate someone to oversee the security program.

#### Security roles

- **Security Manager (Information System Security Manager, ISSM)** — **Manages the program.** Develops the security program and manages people, budgeting and resources. Acts as liaison to executives and translates technical assessment results into business risk and executive summaries.  
  *Example:* Assigns staff and resources to protect payroll and presents findings to leadership.
- **Security Officer (Information System Security Officer, ISSO)** — **Implements and maintains the program.** Coordinates changes, maintenance, patching and upgrades so they preserve security requirements and the CIA triad.  
  *Example:* Sets up quarterly access reviews and follows up on missed reviews.
- **Security Analyst** — **Detects, analyzes and responds** to threats and attacks. Examines audit logs, system logs and security alerts.  
  *Example:* Investigates an alert about an unusual export of salary records.
- **Security Engineer** — **Builds technical controls.** Defines technical security requirements, researches, designs, integrates, deploys and tests security solutions.  
  *Example:* Builds and tests the alert for unusual salary exports.

**Explicit exam cue (Dion).** Detailed risk analysis, vulnerability assessment and other security assessment reports are normally intended for the **Security Manager**, who interprets findings and communicates the business impact in an executive summary to leadership.

#### Data roles

- **Data Owner** — **Decides classification and protection.** Understands the impact of data compromise and is accountable for deciding the required level of protection. Can be an executive or another designated owner.  
  *Example:* Classifies salaries as confidential and decides who may export them.
- **Data Custodian** — **Implements protection.** Performs keyboard-level configuration and maintains the safeguards specified by the owner.  
  *Example:* Applies approved export permissions and encrypts payroll backups.
- **Data Steward** — **Provides subject matter expertise.** Advises the owner and custodian on the data's meaning, quality, appropriate use and protection requirements.  
  *Example:* Defines gross and net pay, flags inconsistent records, and advises on privacy requirements for payroll data.

**Quick recall.** Who may export salary data? The **data owner** decides. What does each field mean, and what privacy requirements apply? The **steward** advises. Who enforces the decision? The **custodian** applies the permissions.

#### System roles

- **Information System Owner** (additional role) — **Owns one system's lifecycle** from procurement and development through integration, operation and maintenance.  
  *Example:* Ensures the payroll system still meets security requirements after an upgrade.
- **Administrator** — **Operates and maintains the system.** Uses privileged access (such as administrator or root access), and may also perform data custodian duties.  
  *Example:* Installs the payroll application and patches its servers.
- **Auditor** — **Independently verifies compliance** with security policy and may audit performance or other system metrics.  
  *Example:* Compares dated approvals with policy deadlines to verify that each quarterly review took place on time.
- **User** — **Uses the system** and its data for authorized tasks.  **Example:** A payroll clerk processes salaries using approved access.

> **Exam cue:** When several roles implement security, identify what they implement. The **manager** manages the program, the **officer** coordinates and operates it, the **engineer** builds technical controls, the **custodian** configures data protection, and the **administrator** operates the system. Job titles and reporting structures vary by organization.

[National Institute of Standards and Technology (NIST) Special Publication 800-18, Revision 1, §1.7.2](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-18r1.pdf#page=12)

**Reference table:** [Roles and responsibilities](CISSP_Domain_1_Reference_Tables.md#organizational-roles).

### Due care and due diligence

*Jason Dion · Section 3 · Lecture 15*

> **CISSP exam focus (Dion):** Know both definitions, distinguish them in scenarios, and understand the implications of failing to exercise reasonable care and diligence.

Both concepts have legal and ethical roots and are applied to security governance. Failure to take reasonable precautions or adequately assess and maintain them may contribute to negligence or liability, depending on the circumstances.

- **[Due care](https://www.law.cornell.edu/wex/due_care)** — **Do protect.** Take reasonable measures to prevent foreseeable harm to people and assets. The prudent-person standard asks what a reasonable person would do in similar circumstances.  
  *Example:* Restrict salary exports to authorized staff.
- **[Due diligence](https://www.law.cornell.edu/wex/due_diligence)** — **Do research and maintain.** Investigate requirements and risks, evaluate safeguards before selection, then monitor, test and improve them to ensure continued effectiveness and compliance.  
  *Example:* Check who needs access, then test regularly that others are blocked.

**Flow to remember**

**Sequence:** Identify requirement → Research (due diligence) → Protect (due care) → Maintain and verify (due diligence).

> **Exam cue:** Due diligence occurs **before and after** due care. Researching control requirements or vendors is due diligence. Implementing the appropriate controls is due care. Reviewing, maintaining and verifying them over time is due diligence.

**Reference table:** [Governance and planning — due care/due diligence](CISSP_Domain_1_Reference_Tables.md#governance-and-planning).

### Security control frameworks

#### Control Objectives for Information and Related Technology (COBIT)

[COBIT](https://www.isaca.org/resources/cobit) aligns **information technology (IT) governance with business goals**. Managers use it to plan controls and auditors use it to assess them. The publisher is ISACA, formerly the Information Systems Audit and Control Association.

**[Five COBIT 5 principles](https://www.isaca.org/resources/news-and-trends/industry-news/2014/cobit-5s-flexibility-key-to-success):** Meet stakeholder needs; cover the enterprise end to end; apply a single integrated framework; enable a holistic approach; separate governance from management. These are principles, not steps.

> **Exam cue:** [Governance](https://www.isaca.org/resources/news-and-trends/industry-news/2017/using-cobit-in-government-departments) covers **Evaluate, Direct and Monitor (EDM)**. Management **plans, builds, runs and monitors** daily operations.

**Edition check.** The slides use five principles from **COBIT 5**. [COBIT 2019](https://www.isaca.org/resources/news-and-trends/industry-news/2020/cobit-2019-and-cobit-5-comparison) has six governance system principles and three framework principles.

#### COSO — Internal Control Framework

*Committee of Sponsoring Organizations of the Treadway Commission (COSO)*

- **Purpose.** Design and assess effective internal controls, particularly to prevent financial reporting fraud.
- **SOX Section 404.** The [Sarbanes-Oxley Act (SOX)](https://www.sec.gov/files/rules/final/33-8238.htm) requires assessment of internal control over financial reporting (ICFR). COSO is one accepted framework for that assessment.
- **Framework.** [Internal Control—Integrated Framework](https://www.coso.org/guidance-on-ic), introduced in 1992 and updated in 2013.

**Five components**

**Five components:** Control environment; risk assessment; control activities; information and communication; monitoring activities. They work together, rather than forming a fixed sequence.

> **Exam cue:** SOX Section 404 → internal control over financial reporting → COSO Internal Control.

**Distinguish.** COSO [Enterprise Risk Management (ERM)](#committee-of-sponsoring-organizations-of-the-treadway-commission-coso) (Section 1.9) addresses risk across governance, strategy and performance. COSO Internal Control focuses on the effectiveness of controls.

**Reference table:** [COBIT, COSO and other governance frameworks](CISSP_Domain_1_Reference_Tables.md#governance-frameworks).

#### ISO/IEC 27002 — Information security controls

The International Organization for Standardization (ISO) and the International Electrotechnical Commission (IEC) publish two complementary standards. [ISO/IEC 27001](https://www.iso.org/standard/27001) sets **requirements** for an Information Security Management System (ISMS) that organizations can have certified. [ISO/IEC 27002](https://www.iso.org/standard/27002) gives **control implementation guidance**.

**History.** British Standard (BS) 7799-1 → ISO/IEC 17799 → ISO/IEC 27002.

- [ISO/IEC 27002:2013](https://www.iso.org/standard/54533.html) (Dion's slides) — 114 controls in 14 domains.
- [ISO/IEC 27002:2022](https://committee.iso.org/files/live/sites/jtc1sc27/files/resources/ISO-IEC%20JTC%201-SC%2027_N22755_SC27%20Journal%20Vol%202%20Issue%202%20%28update%20Dec%202022%29.pdf#page=15) — 93 controls in four themes — **organizational, people, physical and technological**.

**CISSP review focus.** Understand the purpose of ISO/IEC 27002, how it complements ISO/IEC 27001, and the four 2022 control themes. Individual 2013 clause numbers and their sequence are reference material.

#### NIST SP 800-53 — Control selection and assessment

The National Institute of Standards and Technology (NIST) publishes Special Publication (SP) 800-53, *Security and Privacy Controls for Information Systems and Organizations*, and two companion guides.

- **[SP 800-53, Revision 5](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — Catalog:** 20 control families (e.g., Access Control and Incident Response).
- **[SP 800-53B](https://csrc.nist.gov/pubs/sp/800/53/b/final) — Baselines:** Low, moderate or high security baseline determined by system impact; privacy baseline applies across impact levels.
- **[SP 800-53A](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final) — Assessment:** Examine, interview and test controls.

**Example:** AC-5 (Separation of Duties) from SP 800-53 specifies separation of requests and approvals. Select applicable baseline controls, then assess whether a test account can approve its own change.

**Control selection.** Tailor the baseline to risks and priorities. Use an **overlay** to adapt controls to a sector, technology or data type.

**Reference table:** [ISO and NIST control standards](CISSP_Domain_1_Reference_Tables.md#control-standards).

---

## 1.4 Laws, regulations and industry standards

**Study flow:** Determine obligations → identify applicable laws and privacy duties → PCI DSS and banking → intellectual property and transfers → cybercrime.

*Jason Dion · Section 3 · Lectures 16–20*

### Determining compliance requirements

> **CISSP exam focus (Dion):** Know which requirements apply, how to provide the required protection, and how to prove compliance. Requirements may come from a law, regulation, contract or industry standard.

**Sequence:** Identify applicable obligations → Apply safeguards → Demonstrate compliance with evidence.

**Noncompliance:** Contractual consequences, administrative or civil penalties (fines, lawsuits), or criminal penalties (including imprisonment) when criminal law is violated.

> **Exam cue:** Implementing a control is not enough; the organization must be able to demonstrate compliance.

**Reference table:** [Compliance and export controls](CISSP_Domain_1_Reference_Tables.md#compliance-and-export-controls).

### Key laws and regulations

> **CISSP exam focus (Dion):** Recognize each law by its purpose, affected industry and protected information. Give particular attention to privacy, payment card security and the General Data Protection Regulation (GDPR).

#### U.S. sources of law (exam cue)

- **Statutory law** — Laws enacted by Congress; codified general and permanent federal statutes are found in the [U.S. Code (USC)](https://uscode.house.gov/).
- **Administrative law** — Regulations issued by federal agencies under statutory authority; look in the [Code of Federal Regulations (CFR)](https://www.ecfr.gov/). New and amended rules are published in the Federal Register.
- **Common law** — Principles developed through judicial decisions and precedents; look at court rulings.

> **Remember:** Congress → USC; federal agency regulations → CFR; courts → judicial precedents.

#### Privacy and healthcare

- [Federal Trade Commission Act (FTC Act)](https://www.ftc.gov/legal-library/browse/statutes/federal-trade-commission-act) — **Unfair or deceptive practices.** For example, misleading promises about protection of Personally Identifiable Information (PII).
- [Privacy Act of 1974](https://www.justice.gov/opcl/privacy-act-1974) — **Federal agency personal records.** Restricts disclosure; permits individuals to request access and corrections.
- [Electronic Communications Privacy Act (ECPA)](https://bja.ojp.gov/program/it/privacy-civil-liberties/authorities/statutes/1285) — **Electronic communications.** Restricts interception and access to stored communications, including calls and email, subject to exceptions.
- [Communications Assistance for Law Enforcement Act of 1994 (CALEA)](https://docs.fcc.gov/public/attachments/FCC-04-187A1.pdf#page=21) — **Lawful interception.** Requires covered telecommunications providers to maintain capabilities to assist legally authorized surveillance. **Exam cue:** CALEA enables lawful wiretapping; ECPA protects communications against unauthorized interception and access.
- [Health Insurance Portability and Accountability Act (HIPAA)](https://www.hhs.gov/hipaa/for-professionals/security/laws-regulations/index.html) — **Protected Health Information (PHI).** Privacy Rule: PHI in any form. Security Rule: electronic PHI.
- [Health Information Technology for Economic and Clinical Health Act (HITECH)](https://www.hhs.gov/hipaa/for-professionals/privacy/guidance/business-associates/factsheet/index.html) — **HIPAA business associates.** Direct liability for certain duties, including breach notification.
- [Genetic Information Nondiscrimination Act (GINA)](https://www.genome.gov/about-genomics/policy-issues/Genetic-Discrimination) — **Genetic information.** Prohibits genetic discrimination in employment and health insurance.
- [Family Educational Rights and Privacy Act (FERPA)](https://studentprivacy.ed.gov/faq/what-ferpa) — **Student education records.** Protects the privacy of records at covered educational institutions; parents or eligible students have rights to access, request corrections and control certain disclosures. Rights transfer to the student at age 18 or upon attending a postsecondary institution.

> **Exam cue:** Student education records → FERPA; healthcare information → HIPAA; financial customer privacy → GLBA.

#### Finance and financial reporting

- [Gramm-Leach-Bliley Act of 1999 (GLBA)](https://www.ftc.gov/business-guidance/resources/how-comply-privacy-consumer-financial-information-rule-gramm-leach-bliley-act) — **Customer financial information.** Protect it, provide privacy notices and allow an opt-out before certain sharing with nonaffiliated third parties, subject to exceptions.
- [Sarbanes-Oxley Act (SOX)](https://www.sec.gov/newsroom/press-releases/2003-66-sec-implements-internal-control-provisions-sarbanes-oxley-act-adopts-investment-company-rd-safe) — **Financial reporting integrity.** Protects investors through internal controls over financial reporting at public companies.
  **Exam cue:** Section 404 requires assessment of internal control over financial reporting (ICFR), including relevant Information Technology (IT) controls and transaction flows. Example: trace a sales transaction through the application and database into the financial records; assess controls that ensure authorized, accurate and complete reporting. See [Public Company Accounting Oversight Board (PCAOB) AS 2201, paragraphs 36–37](https://pcaobus.org/standards/auditing/documents/auditing_standards_audits_fybeginning_on_or_after_december_15_2024.pdf#page=150).

#### Cybercrime, trade secrets and national security

- [Computer Fraud and Abuse Act of 1986 (CFAA)](https://www.justice.gov/jm/jm-9-48000-computer-fraud) — **Computer crime.** Obtaining information without authorization or by exceeding authorized access, computer fraud and damage to protected computers.
- [National Information Infrastructure Protection Act of 1996 (NIIPA)](https://www.govinfo.gov/content/pkg/PLAW-104publ294/pdf/PLAW-104publ294.pdf#page=5) — **Expanded the CFAA.** Covers computers used in interstate or foreign commerce or communication.
- [Economic Espionage Act of 1996 (EEA)](https://www.justice.gov/archives/jm/criminal-resource-manual-1122-introduction-economic-espionage-act) — **Trade secret theft.** Criminalizes theft for commercial gain or to benefit a foreign government.
- [USA PATRIOT Act of 2001](https://www.govinfo.gov/content/pkg/PLAW-107publ56/pdf/PLAW-107publ56.pdf#page=2) — Uniting and Strengthening America by Providing Appropriate Tools Required to Intercept and Obstruct Terrorism — **Counterterrorism.** Expanded surveillance and information sharing for investigations.

#### U.S. federal information security

- [Computer Security Act of 1987 (CSA)](https://www.govinfo.gov/content/pkg/STATUTE-101/pdf/STATUTE-101-Pg1724.pdf) — **Security planning and training.** Required security plans for federal systems handling sensitive information and security training for personnel.
- [Federal Information Security **Management** Act of 2002 (FISMA)](https://csrc.nist.gov/topics/laws-and-regulations/laws/FISMA) — **Risk-based security program.** Each federal agency establishes a program, including systems operated on its behalf by contractors.
- [Federal Information Security **Modernization** Act of 2014 (FISMA)](https://csrc.nist.gov/Projects/risk-management/fisma-background) — **Updated FISMA 2002.** Emphasizes continuous monitoring and incident reporting. The [Department of Homeland Security (DHS)](https://www.govinfo.gov/content/pkg/CRPT-117srpt1/pdf/CRPT-117srpt1.pdf#page=98) has operational implementation responsibilities for civilian federal cybersecurity.

### Personal Information Protection and Electronic Documents Act (PIPEDA)

[Canadian federal private-sector privacy law](https://www.priv.gc.ca/en/privacy-topics/privacy-laws-in-canada/the-personal-information-protection-and-electronic-documents-act-pipeda/pipeda_brief/) — generally requires **meaningful consent** to collect, use or disclose personal information in commercial activities. A substantially similar provincial law may apply instead for activities within that province.

### Privacy laws by jurisdiction (exam cue)

- **South Africa — Protection of Personal Information Act (POPIA):** Governs personal information processing within its scope.
- **China — Personal Information Protection Law (PIPL):** Governs personal information processing under Chinese law.
- **Canada — Personal Information Protection and Electronic Documents Act (PIPEDA):** Canadian federal private-sector privacy law.
- **European Union (EU) — General Data Protection Regulation (GDPR):** Governs personal data processing within its scope.
- **Global payment card industry — Payment Card Industry Data Security Standard (PCI DSS):** Industry security standard for payment card data, not a national privacy law.

> **Exam cue:** Match the jurisdiction to its privacy law; assess actual applicability in cross-border scenarios rather than assuming privacy laws never apply outside their home jurisdiction.

### General Data Protection Regulation (GDPR)

European Union (EU) privacy regulation. Adopted in 2016; applicable since **25 May 2018**.

> **CISSP exam focus (Dion):** Understand the controller/processor distinction and individual rights.

#### Scope and roles

- **[Jurisdiction](https://commission.europa.eu/law/law-topic/data-protection/data-protection-explained_en)** — Processing linked to an EU establishment. May also apply to organizations outside the EU that offer goods/services to people in the EU or monitor their behavior there.
- **Data subject** — Individual whose personal data is processed.
- **Controller** — Determines **why and how** to process the data (e.g., employer deciding payroll processing).
- **Processor** — Processes the data **on the controller’s instructions** (e.g., outsourced payroll provider).

#### Data subject rights

**[Eight GDPR data subject rights](https://commission.europa.eu/law/law-topic/data-protection/information-individuals_en):**
- **Be informed** — Know how and why personal data is processed.
- **Access** — Obtain information about and a copy of personal data.
- **Rectification** — Correct inaccurate or incomplete data.
- **Erasure (right to be forgotten)** — Request deletion when legal conditions are met.
- **Restriction** — Limit processing under specified conditions.
- **Portability** — Receive eligible data in a reusable format and transfer it to another controller.
- **Objection** — Object to specified processing, including direct marketing.
- **Automated decisions** — Safeguards against certain decisions made solely by automated processing.

> **Exam cue:** The right to erasure is not absolute. A legal duty to retain payroll records can override it. [GDPR rights have conditions and exceptions](https://eur-lex.europa.eu/eli/reg/2016/679).

**Do not confuse:** GDPR is the EU privacy regulation; the EU-US Privacy Shield was a separate transfer mechanism, invalidated in 2020 ([EU Commission](https://commission.europa.eu/law/law-topic/data-protection/international-dimension-data-protection/eu-us-data-transfers_en)).

### Payment Card Industry Data Security Standard (PCI DSS)

*Jason Dion · Section 5 · Lecture 32 — Understanding PCI DSS; Section 6 · Lecture 39 — PCI DSS Assessment*

**Purpose:** Protect payment card data from unauthorized access and disclosure. PCI DSS is an **industry standard, not itself a law or regulation**, generally enforced through acquiring-bank or card-brand contracts. Some laws also require compliance, e.g., [Nevada law §603A.215](https://www.leg.state.nv.us/Division/Legal/LawLibrary/NRs/NRS-603A.html#NRS603ASec215).

> **CISSP exam focus (Dion):** Know the difference between Cardholder Data (CHD) and Sensitive Authentication Data (SAD), the Cardholder Data Environment (CDE) and its scope, and recognize the 12 high-level requirements in scenarios. Detailed sub-requirements and supporting guidance documents need not be memorized. Older firewall/default-password wording maps to current requirements 1 and 2.

#### Account data and scope

- **Cardholder Data (CHD)** — Full **Primary Account Number (PAN)** (card number), alone or with cardholder name, expiration date or service code. **Storage:** Retain only what business/legal obligations require, for as long as needed. [Stored PAN must be unreadable](https://www.pcisecuritystandards.org/faqs/1222/).
- **Sensitive Authentication Data (SAD)** — Full magnetic-stripe track data or chip equivalent, card verification code (e.g., **Card Verification Value (CVV)**), and **Personal Identification Number (PIN)** or PIN block. **Storage:** [Do not retain after authorization](https://www.pcisecuritystandards.org/faqs/1533/) — **even if encrypted** or stored separately from the PAN.

**[Cardholder Data Environment (CDE)](https://www.pcisecuritystandards.org/glossary/)** — People, processes and systems that **store, process or transmit** CHD/SAD, plus systems with unrestricted connectivity to them.

**[PCI DSS scope](https://www.pcisecuritystandards.org/standards/PCI-DSS/)** — The CDE **and** people, processes and systems that can affect its security. Example: an identity server authenticating payment administrators is in scope even if it never handles card data.

**Outsourced payment gateway.** Using a third-party payment processor can reduce the merchant's scope but [does not remove its PCI DSS responsibilities](https://www.pcisecuritystandards.org/faqs/does-pci-dss-apply-to-merchants-who-outsource-all-payment-processing-operations-and-never-store-process-or-transmit-cardholder-data/). Protect payment data sent to the provider, check the provider's compliance and define shared responsibilities.

> **Exam traps:** Service code = CHD; card verification code = SAD. A merchant cannot save the verification code for repeat purchases. An ordinary bank account number is not a PAN; [PCI DSS applies to payment card data](https://www.pcisecuritystandards.org/faqs/1335/), not bank account data generally.

#### Six goals and 12 requirements

**[Six PCI DSS goals and 12 requirements](https://www.pcisecuritystandards.org/wp-content/uploads/2022/09/1.3-PCI-DSS-v4.0-Highlights_APPROVED_5.26.pdf#page=6)** (requirements, not workflow steps):

- Secure networks and systems — 1. install and maintain network security controls (e.g., firewalls); 2. harden system components, including changing default passwords.
- Protect account data — 3. stored account data; 4. strong cryptography over open, public networks.
- Manage vulnerabilities — 5. malware protection; 6. secure systems and software.
- Control access — 7. need-to-know; 8. identify/authenticate; 9. physical access.
- Monitor and test — 10. logs and monitoring; 11. security testing.
- Maintain security policy — 12. organization-wide policies and programs.

**Due care** — implement appropriate controls and document the approved procedures. **Due diligence** — regularly verify their effectiveness and keep controls and documentation current; documentation alone is not proof of effectiveness.

**Reference table:** [Six PCI DSS goals and 12 requirements](CISSP_Domain_1_Reference_Tables.md#pci-dss-requirements).

#### Ongoing compliance and assessment

> **Exam focus (Lecture 39):** Know the four-step ongoing compliance process, three assessment methods, Report on Compliance (ROC) vs. Self-Assessment Questionnaire (SAQ), and merchant levels. Be familiar with the assessment sequence; detailed testing procedures and attestation forms are not a memorization priority.

**ARRM (Dion’s memory aid): Assess → Remediate → Report → Monitor and maintain.** See the [PCI DSS Quick Reference Guide](https://www.pcisecuritystandards.org/document_library/) and the reference table for step details.

**Assessment flow:** Confirm scope → assess against applicable requirements → complete the appropriate report → submit required documentation → address remaining findings. Do not confuse this reporting workflow with the ongoing ARRM cycle.

**Reference table:** [PCI DSS compliance and assessment workflows](CISSP_Domain_1_Reference_Tables.md#pci-dss-assessment-and-validation).

#### Assessment methods

**Examine** (inspect evidence); **Observe** (watch controls in action); **Interview** (ask personnel).

> **Exam trap:** [PCI DSS](https://www.pcisecuritystandards.org/documents/PCI-DSS-v4-0-SAQ-D-Merchant.pdf#page=5) uses **examine, observe and interview**. [National Institute of Standards and Technology (NIST) Special Publication (SP) 800-53A](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final) uses **examine, interview and test**. Testing compares actual and expected behavior.

**Reference table:** [Assessment methods — PCI versus NIST](CISSP_Domain_1_Reference_Tables.md#control-selection-and-assessment).

#### Merchant levels and validation

- **Report on Compliance (ROC)** — formal, detailed assessment report; typically Level 1.
- **Self-Assessment Questionnaire (SAQ)** — self-assessment for eligible entities; not automatically independent.

**Qualified Security Assessor (QSA)** — A PCI-approved assessor qualified to evaluate compliance. An **Internal Security Assessor (ISA)** may also be permitted under applicable payment-brand rules.

Under [Mastercard’s rules](https://www.mastercard.com/content/mccom/global/en/business/cybersecurity-fraud-prevention/site-data-protection-pci.html), count Mastercard and Maestro transactions over the past **52 weeks**; apply the first matching level. Visa criteria or Mastercard risk decisions can also determine the level.

**Merchant levels (Dion/Mastercard example):** Level 1 > 6 million all-channel transactions (ROC); Level 2 > 1 million through 6 million all-channel (generally SAQ; some SAQ forms require assessor validation); Level 3 > 20,000 through 1 million e-commerce (generally SAQ); Level 4 — remaining merchants (generally SAQ).

> **Exam cue (Dion):** Level 1 → ROC; levels 2–4 → generally SAQ. Memorize the volume bands, but distinguish the course’s simplified rule from actual brand-specific validation requirements. Level 3 uses e-commerce volume, not all channels.

**Real-world qualification:** [SAQ eligibility](https://www.pcisecuritystandards.org/faqs/1215/) and validation obligations depend on the payment brand and acquirer. Mastercard permits an ISA in certain assessments, requires assessor involvement for certain Level 2 SAQs, and does not generally require Level 3 or 4 merchants to validate directly to Mastercard. All applicable merchants must still comply. A merchant may also choose an ROC where permitted.

**Example.** Exactly 1,000,000 online payments and no other transactions = Level 3 by volume. One additional in-store payment = Level 2 (1,000,001 total).

**Reference table:** [PCI DSS reporting and merchant levels](CISSP_Domain_1_Reference_Tables.md#pci-dss-assessment-and-validation).

### Basel II banking framework

[Basel II](https://www.bis.org/committees/bcbs/history) is an international banking framework that requires banks to maintain adequate **capital to absorb financial losses** arising from their risks. Capital acts as a financial cushion when things go wrong.

#### Three types of risk

- **Credit risk** — Borrower fails to repay a debt.  **Example:** Customer defaults on a home loan.
- **Market risk** — Losses from changes in market prices or rates.  **Example:** Bank's investments fall in value.
- **Operational risk** — Losses due to failed people, processes, systems or external events.  **Example:** Cyberattack, internal fraud or payment-system failure.

#### Three pillars — Maintain → Verify → Disclose

**Minimum capital requirements** (Maintain); **Supervisory review** (Verify); **Market discipline** (Disclose). These are three pillars, not a mandatory sequence.

> **CISSP exam cue:** Banking risk and capital adequacy = **Basel II**. Cyberattack or system failure causing bank losses = **operational risk**. Protecting payment card data = **PCI DSS**. Focus on the purpose, three risk types and three pillars rather than detailed capital calculations.

**Reference table:** [Basel II pillars](CISSP_Domain_1_Reference_Tables.md#basel-ii-banking-framework).

### Intellectual property (IP) and licensing

> **CISSP exam focus (Dion):** Distinguish what each protection method covers, understand licensing and its security implications, and recognize international IP protection. Practice due care and due diligence when safeguarding confidential IP.

- [Patent](https://www.wipo.int/en/web/patents/faq_patents) — **Invention.** Disclosure in exchange for the right to exclude others for a limited time.  
  *Example:* Patentable video compression technique.
- [Trademark](https://www.uspto.gov/trademarks/basics/what-trademark) — **Brand identity.** Identifies the source of goods or services; a service mark identifies services.  
  *Example:* App name, logo or slogan.
- [Copyright](https://www.copyright.gov/register/tx-programs.html) — **Original expression**, not the underlying idea.  **Example:** Source code, tutorials, blog articles.
- [Trade secret](https://www.wipo.int/en/web/trade-secrets/tradesecrets_faqs) — **Confidential know-how** with value because it is secret. Requires reasonable measures to maintain secrecy.  
  *Example:* Restricted recommendation formula.
- [License](https://www.wipo.int/en/web/business/assignment-licensing) — **Permission to use**, subject to terms; ownership stays with the owner.  
  *Example:* Install the app on five devices.

**U.S. intellectual property laws — exam distinctions (official practice question)**

- **[Copyright Act](https://www.copyright.gov/title17/)** — Protects original creative expression and establishes copyright holders' rights. Example: unauthorized copying or distribution of a training video.
- **[Digital Millennium Copyright Act (DMCA)](https://www.copyright.gov/512/)** — Amended the Copyright Act; Section 512 establishes notice-and-takedown procedures and conditional safe harbors for online service providers dealing with users' copyright infringement. Example: a hosting platform receives a copyright holder's valid takedown notice about a user's unauthorized video upload; respond expeditiously as required for the applicable safe harbor.
- **[Lanham Act](https://uscode.house.gov/us/usc/t15/s1125/)** — U.S. federal trademark law; protects brand identifiers and addresses misleading representations about the origin, affiliation or sponsorship of goods and services. Example: a competitor uses a confusingly similar brand name or logo.

> **Exam cue:** Original creative work or unauthorized copying → Copyright Act; online service provider receiving a copyright infringement complaint → DMCA; trademark, brand identity or misleading source/affiliation → Lanham Act.

**U.S. IP registration authorities (exam cue):** A logo or brand name → trademark; a new invention or manufacturing process → patent. Both are handled by the **U.S. Patent and Trademark Office (USPTO)**. Copyright registration for original creative works is handled by the **U.S. Copyright Office**, part of the Library of Congress.

**Exam distinctions — video compression software**

- **Trademark vs. software protection** — A trademark protects the **identity of the product** (name, logo or brand), not its functionality or source code. The software itself may be protected by copyright, patent (if eligible) or trade secret.

- **Copyright vs. patent** — Copyright protects the actual source code, not the compression method itself. A competitor independently writing different code to perform the same function does not infringe copyright merely by using that function. However, using a method covered by a valid patent can infringe the patent even if the competitor developed it independently. [Patent eligibility](https://www.wipo.int/web-publications/wipo-guide-to-trade-secrets-and-innovation/en/part-vii-trade-secrets-and-digital-objects.html) depends on the invention and jurisdiction.
- **Trade secret vs. patent** — Keep the new compression method confidential using access restrictions and Non-Disclosure Agreements (NDAs) until patent disclosure, or continue protecting it as a trade secret. Trade secret protection does not prevent lawful independent discovery; patent protection can. Once the method is publicly disclosed, it is no longer a trade secret.

**Copyright duration (U.S.).** For most individual authors' works created from 1978 onward, protection lasts for the author's [life plus 70 years](https://www.copyright.gov/help/faq/faq-duration.html), subject to exceptions.

**Attribution vs. permission.** Attribution = **acknowledgement** (giving credit to the creator). Permission = **authorization** (the right to reuse the work).

- Uploading the video and crediting Jason Dion — attribution only, not permission.
- Obtaining the copyright holder's authorization — permission; follow license conditions, including attribution if required.

**Reference table:** [Intellectual property and licensing](CISSP_Domain_1_Reference_Tables.md#intellectual-property-and-licensing).

> **Exam cue:** Giving credit does not authorize reuse. Obtain permission or a license (e.g., an applicable Creative Commons license), unless a legal exception such as fair use applies.

#### License types

- **Perpetual license** — Continued use of the licensed version without a recurring subscription, subject to terms; updates and support may be separate.
- **End User License Agreement (EULA)** — Defines permitted usage and restrictions.
- **Subscription license** — Permits software use for a defined period, usually renewed through recurring payments.
- **Enterprise License Agreement (ELA)** — An organization negotiates licensing scope, customized terms and pricing with a vendor, often for organization-wide or volume use.

> **Exam cue:** Negotiated, customized licensing terms and discounted enterprise pricing → ELA; standard end-user usage terms and restrictions → EULA. Perpetual and subscription describe the duration/payment model; ELA and EULA describe the agreement, so these categories can overlap.
- **[Creative Commons (CC)](https://creativecommons.org/share-your-work/use-remix/cc-licenses/)** — Permits reuse of copyrighted work subject to license conditions (e.g., attribution).

**Security cue.** Check third-party software and cloud-service terms for permitted usage, data collection and sharing. Free services may still impose privacy or security risks.

**Corporate espionage** — Secretly obtaining protected information without authorization; unlike legitimate competitive research using public or authorized sources.

#### International roles

- [World Intellectual Property Organization (WIPO)](https://www.wipo.int/en/web/respect-for-ip/member-states-assistance) — Technical assistance and training on IP protection.
- [World Trade Organization (WTO)](https://www.wto.org/english/tratop_e/TRIPs_e/intel2_e.htm) — Agreement on Trade-Related Aspects of Intellectual Property Rights (TRIPS) sets minimum protection standards. WTO handles disputes between member governments over those obligations.

### Export and import controls (EX/IM)

**Purpose:** Prevent unauthorized transfers of controlled technologies and sensitive information across borders. Applies to hardware, software, technical information, data and computing services, including overseas outsourcing.

**Sequence:** Identify item, destination, end user and intended use → Check applicable rules and obtain approval/licenses → Apply administrative, technical and physical controls.

If uncertain, consult the applicable government authority. Administrative controls include approvals and contracts; technical controls include access restrictions; physical controls include shipment and facility restrictions.

#### Wassenaar Arrangement

[Wassenaar Arrangement](https://www.wassenaar.org/about-us/) coordinates export controls on conventional arms and **dual-use goods and technologies** (civilian and military uses), including preventing their acquisition by terrorists. Each participating country makes licensing decisions under its own laws.

> **CISSP exam focus (Dion):** Know the purpose of export/import controls and transborder data flow. For Wassenaar, focus on **Category 5 only**.

**[Category 5](https://www.wassenaar.org/control-lists/):** Part 1 — telecommunications equipment and technology; Part 2 — information security, including controlled cryptographic technology.

**Dion’s Lecture 18 exam emphasis:** Telecommunications, cryptography and **cyber weapons** are important export-control concerns. Cyber weapons are broader than Category 5 Part 2 alone; determine the applicable category and national export rules.

Other categories are reference material.

**Reference table:** [Export controls and Wassenaar Category 5](CISSP_Domain_1_Reference_Tables.md#compliance-and-export-controls).

### Transborder data flow

- **[Cross-border transfer](https://www.edpb.europa.eu/sme/be-compliant/international-data-transfers_en)** — Identify where data goes and who can access it. Check applicable jurisdictions' transfer rules.
- **[Data localization](https://www.oecd.org/en/publications/economic-implications-of-data-regulation_aa285504-en/full-report/component-5.html)** — Laws may require local storage, local processing or both. Verify where cloud and outsourced services store and process data.
- **Data trading** — Buying/selling data may be lawful or illicit. Check privacy, authorization and transfer restrictions.

> **Exam cue:** If a German employer stores payroll data in Germany but grants an Indian vendor remote access, that access can still count as an international transfer even without a download.

#### GDPR international data transfer mechanisms (practice question)

- **[Binding Corporate Rules (BCRs)](https://commission.europa.eu/law/law-topic/data-protection/international-dimension-data-protection/binding-corporate-rules-bcr_en)** — Approved and enforceable privacy rules for international transfers within a multinational corporate group.
- **[Standard Contractual Clauses (SCCs)](https://commission.europa.eu/law/law-topic/data-protection/international-dimension-data-protection/standard-contractual-clauses-scc_en)** — European Commission-approved contractual clauses providing safeguards for transfers to organizations outside the European Economic Area. Appropriate for transfers between independent business partners; additional assessment and safeguards may be required.
- **EU–US Safe Harbor** — Former transfer mechanism; invalidated in 2015.
- **EU–US Privacy Shield** — Replaced Safe Harbor; invalidated in 2020.
- **[EU–US Data Privacy Framework (DPF)](https://commission.europa.eu/law/law-topic/data-protection/international-dimension-data-protection/eu-us-data-transfers_en)** — Adequacy-based transfer mechanism introduced in 2023 for eligible, participating US organizations.

> **Exam cue:** Intra-group international transfer → BCR; transfer between independent business partners → SCC (where appropriate); Safe Harbor and Privacy Shield → obsolete. The DPF is distinct from Privacy Shield.

### Cybercrime and threat actors

> **CISSP exam focus (Dion):** Distinguish cybercrime from a data breach, recognize threat actor and attack types, and understand intentional disruption, intentional destruction and hacktivism.

- **Cybercrime** — Criminal conduct using or targeting computing systems (e.g., unauthorized intrusion or service disruption).
- **Data breach** — Unauthorized access to or disclosure of protected information; may result from an external attacker, insider or mistake.

> **Exam cue:** A cybercrime can disrupt service without exposing data; a data breach can occur without criminal intent.

#### Threat actors

- **Attacker** — Seeks unauthorized access, disruption or destruction.
- **Hacker** — May perform authorized security testing or unauthorized activity.
- **Script kiddie** — Uses ready-made tools with limited technical understanding.
- **Insider threat** — Has legitimate internal access and causes harm intentionally or unintentionally.
- **State actor** — Acts on behalf of a government. Cyber warfare involves nation-state conflict in cyberspace.
- **Hacktivist** — Hacking motivated by a political, ideological or religious cause.

#### Attack types

- **Passive** — Gathers information without altering the target (e.g., eavesdropping).
- **Active** — Attempts exploitation, unauthorized access/modification or disruption.
- **[Zero-day](https://csrc.nist.gov/glossary/term/Zero_Day_Attack)** — Exploits a previously unknown vulnerability, typically before a fix is available.

#### Crime categories

- **Intentional disruption** — Prevent authorized access to a service or resource.  **Example:** Denial-of-service attack.
- **Intentional destruction** — Deliberately destroy organizational assets/data.  **Example:** Maliciously wiping records.
- **Hacktivism** — Advance a political, ideological or religious cause.  **Example:** Website defacement or doxxing.

#### Attack examples and security impact

- **Denial of Service (DoS)** — Disrupts or overwhelms a service.  **Security impact:** **Availability**
- [Distributed Denial of Service (DDoS)](https://www.cyber.gc.ca/en/guidance/security-considerations-edge-devices-itsm80101) — Many devices, often compromised bots or zombies, overwhelm a service.  **Security impact:** **Availability**
- [Domain Name System (DNS) cache poisoning](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-81r3.pdf#page=37) — False DNS record directs a legitimate name to the wrong Internet Protocol (IP) address.  **Security impact:** **Integrity**; availability may also be affected.
- [Website defacement](https://attack.mitre.org/techniques/T1491/002/) — Unauthorized change to website content.  **Security impact:** **Integrity**
- [Doxxing](https://www.cisa.gov/sites/default/files/2024-06/personal-security-considerations-action-guide-critical-infrastructure-workers_06-07-2024_508.pdf#page=7) — Public exposure of private information without consent.  **Security impact:** **Confidentiality**

> **Exam traps:** - Political slogan replacing a homepage: motive = hacktivism; method = defacement; affected property = integrity.
- Approved [media sanitization](https://csrc.nist.gov/pubs/sp/800/88/r2/final) protects confidentiality; unauthorized data destruction harms organizational assets.

---

## 1.5 Investigation types and requirements

**Study flow:** Identify the investigation type → preserve and handle evidence → communicate findings.

> **Exam cue:** One incident can trigger several investigations. Identify the **question being asked**. Suppose someone redirects an employee’s salary to another bank account.

- **Administrative** — Internal policy violation. **Example:** Did the clerk skip the required second approval?
- **Criminal** — Suspected crime. **Example:** Did someone deliberately redirect the payment to steal it?
- **Civil** — Dispute between parties seeking a remedy. **Example:** Can the employer recover its losses from the payroll provider for breach of contract?
- **Regulatory** — Compliance with a law or regulation. **Example:** Did the provider meet the data protection regulator’s requirements for safeguarding bank details?

The [CISSP exam outline](https://www.isc2.org/certifications/cissp/cissp-certification-exam-outline) also lists **industry standards**. For example, payment card industry rules may require a [forensic investigation](https://www.pcisecuritystandards.org/program_training_and_qualification/pci_forensic_investigator/) after a suspected cardholder data breach.

**Reference table:** [Investigation types](CISSP_Domain_1_Reference_Tables.md#investigation-types).

### Security’s role in an investigation

- **[Preserve and collect evidence](https://csrc.nist.gov/pubs/sp/800/86/final)** — Secure the account change request and audit logs. Protect the originals and verify working copies.
- **[Chain of custody](https://csrc.nist.gov/glossary/term/chain_of_custody)** — Record who handled each item, when they collected or transferred it, and why.
- **[Testimonial evidence](https://csrc.nist.gov/glossary/term/digital_forensics)** — Explain what you observed, how you collected the records and what they show.

**Civil case.** If the employer sues the payroll provider, the **[plaintiff](https://www.uscourts.gov/about-federal-courts/types-cases/civil-cases)** (employer) brings the claim. The **[defendant](https://www.almd.uscourts.gov/jurors/commonly-used-terms)** (provider) responds to it. [Both sides preserve relevant evidence](https://www.flmd.uscourts.gov/node/1293), even when it weakens their own case.

**Reference table:** [Investigation evidence handling](CISSP_Domain_1_Reference_Tables.md#investigation-evidence-handling).

---

## 1.6 Security policies, standards, procedures and guidelines

**Study flow:** Document hierarchy → policy scope → development and implementation → exceptions and review.

*Jason Dion · Section 3 · Lecture 21 — Security Compliance Artifacts*

> **CISSP exam focus (Dion):** Understand the purpose of each document, the three policy types, and how documents are developed, implemented, reviewed and maintained. You do **not** need to know how to write each document from scratch.

Security documents define expected behavior, make control implementation consistent across the organization, and provide evidence of compliance. They are administrative controls.

### Security document hierarchy

- **Policy — Why:** mandatory high-level management direction.
- **Standard — What:** mandatory, consistent requirements.
- **Baseline — Minimum:** approved minimum controls/configuration; stronger controls may be added.
- **Procedure — How:** mandatory step-by-step implementation instructions where specified.
- **Guideline — Recommended approach:** flexible advice; does not override requirements.

**Flow:** External requirements and business objectives → policy → standards → baselines and procedures. Guidelines provide supporting recommendations; they do not override mandatory requirements.

> **Exam cue:** A baseline becomes a formal requirement once approved. Changes to it follow change and configuration management, including stakeholder approval. A guideline is recommended rather than mandatory unless adopted into a binding requirement.

### Three types of security policies

**Organizational policy** — enterprise-wide direction; **Issue-specific policy** — a topic or activity; **System-specific policy** — a particular system or device.

> **Exam cue:** Organization-wide direction = organizational; one issue or activity = issue-specific; a particular system = system-specific.

**Reference table:** [Security document hierarchy and policy types](CISSP_Domain_1_Reference_Tables.md#security-document-types).

### Security documentation lifecycle

**Sequence:** Develop → Implement → Verify → Review and maintain.

> **Exam cue:** Understand development and review; this is not a formal sequence to memorize. Documentation alone does not prove control effectiveness.

**Due care:** Implement appropriate safeguards. **Due diligence:** Review, test and keep documents and safeguards current. See [Due care and due diligence](#due-care-and-due-diligence).

### Waivers and exceptions

An exception permits a defined deviation from an internal requirement through formal approval. It is not a security professional's unilateral decision.

1. Document the requirement, reason for the exception, risk and proposed compensating safeguards.
2. Obtain approval and risk acceptance from the authorized stakeholder within organizational risk tolerance.
3. Record the decision, scope and expiry/review date; monitor and revisit the exception.

> **Exam trap:** Internal risk acceptance cannot override a legal or regulatory obligation. If an applicable law or regulation cannot be met, seek legal/compliance guidance and any permitted external waiver or alternative rather than accepting noncompliance internally.

**Reference table:** [Documentation lifecycle and exceptions](CISSP_Domain_1_Reference_Tables.md#documentation-lifecycle-and-exceptions).

---

## 1.7 Business continuity requirements

**Study flow:** Continuity requirements → contingency planning → business impact analysis → recovery targets → appropriate plan.

**Business continuity (BC)** keeps critical work going during and after a disruption. If the payroll system fails, employees still need to be paid on time.

### Standards, rules and guidance

- [International Organization for Standardization (ISO) 22301](https://www.iso.org/standard/22301) — International requirements for a **Business Continuity Management System (BCMS)**.
- [International Organization for Standardization (ISO) Technical Specification (TS) 22317:2021](https://www.iso.org/standard/79000.html) — Guidance for establishing and maintaining a documented **Business Impact Analysis (BIA)** process.
- [Financial Industry Regulatory Authority (FINRA) Rule 4370](https://www.finra.org/rules-guidance/rulebooks/finra-rules/4370) — **FINRA member firms** must maintain a written Business Continuity Plan (BCP), review it annually, update it after material changes and provide emergency contacts.
- [National Institute of Standards and Technology (NIST) Special Publication (SP) 800-34, Revision 1](https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final) — Contingency planning guidance for **U.S. federal information systems**.

### Seven steps in NIST contingency planning

[NIST SP 800-34 — seven contingency planning steps](https://nvlpubs.nist.gov/nistpubs/legacy/sp/nistspecialpublication800-34r1.pdf#page=27):

**Sequence:** Develop the policy statement → Conduct BIA → Identify preventive controls → Create contingency strategies → Develop the Information System Contingency Plan (ISCP) → Conduct Testing, Training and Exercises (TT&E) → Maintain the plan.

Start the BIA early in the **System Development Life Cycle (SDLC)**. Match the plan’s detail to the system’s security requirements and impact level.

> **Exam cue:** Start with **policy**. The **BIA** sets priorities and deadlines. The **strategy** selects a recovery method. The **plan** gives step-by-step instructions.

**Reference table:** [NIST contingency planning and BIA steps](CISSP_Domain_1_Reference_Tables.md#contingency-planning-and-bia).

### Business Impact Analysis (BIA)

A BIA estimates **how harm grows as an outage continues**. Business owners use it to prioritize recovery and set limits on downtime and data loss.

#### Three steps in NIST’s system-level BIA

[NIST SP 800-34, Section 3.2](https://nvlpubs.nist.gov/nistpubs/legacy/sp/nistspecialpublication800-34r1.pdf#page=29) breaks the BIA (**step 2** of contingency planning) into three activities.

**Sequence:** Determine business processes and recovery criticality → Identify required resources and dependencies → Prioritize system recovery.

#### Organization-wide BIA (ISO/TS 22317)

[ISO/TS 22317:2021](https://www.iso.org/standard/79000.html) guides the organization-wide analysis. For CISSP, understand the purpose and logical flow rather than memorizing the course's exact seven-step sequence.

**Sequence:** Scope and assess → Prioritize and map dependencies → Set recovery objectives → Obtain executive approval.

**Example.** Payroll must resume in two hours, but its bank connection takes four hours to restore. Flag the dependency gap for a management decision.

**Reference table:** [Contingency planning and BIA](CISSP_Domain_1_Reference_Tables.md#contingency-planning-and-bia).

### Recovery targets

Suppose payroll fails at **10:00**. Use these [recovery measures](https://nvlpubs.nist.gov/nistpubs/legacy/sp/nistspecialpublication800-34r1.pdf#page=31) to judge the response.

- **Recovery Point Objective (RPO):** acceptable data loss. 15 minutes → recover records through at least 09:45.
- **Recovery Time Objective (RTO):** target restoration time. 2 hours → system available by 12:00.
- **Maximum Tolerable Downtime (MTD):** maximum business interruption. 3 hours → resume payroll by 13:00, including time for reconciliation.

> **Practice check:** Payroll returns at **11:30** with records through **09:30**. The team **meets the RTO** (90 minutes offline) but **misses the RPO** (30 minutes of data lost). Measure the RPO backward from the outage and the RTO forward.

**Reference table:** [Recovery targets — RPO, RTO and MTD](CISSP_Domain_1_Reference_Tables.md#recovery-targets).

### Which plan applies?

- **Business Continuity Plan (BCP)** — Sustains business processes, such as paying employees through an approved manual procedure.
- **Continuity of Operations (COOP) Plan** — Sustains mission-essential functions. The impact analysis starts with the **function**.
- **Disaster Recovery Plan (DRP)** — [NIST SP 800-34, Table 2-2](https://nvlpubs.nist.gov/nistpubs/legacy/sp/nistspecialpublication800-34r1.pdf#page=25) defines the DRP around moving operations to an **alternate site**.
- **Information System Contingency Plan (ISCP)** — Restores a **specific system** at the original or alternate site. The impact analysis prioritizes its components and dependencies.

---

## 1.8 Personnel security policies

**Study flow:** Personnel controls → screening and hiring → agreements → onboarding, transfers and termination.

*Jason Dion · Section 2 · Lecture 12 — Personnel Security Policies*

> **CISSP exam focus (Dion):** Understand the three personnel control principles, the security benefits of candidate screening and hiring, employee agreements, and onboarding and offboarding. Apply personnel security throughout the employment lifecycle, including role changes.

### Personnel security principles

- **Separation of Duties (SoD)** — Divide sensitive tasks among different people so no individual has excessive control.  **Example:** One employee requests a bank-account change; another approves it.
- **Least privilege** — Grant only the minimum permissions needed to perform assigned duties.  **Example:** A payroll clerk can update payroll records but cannot administer the server.
- **Need-to-know** — Grant access only to the specific information required for assigned duties.  **Example:** A clerk can view records for their assigned employees, not everyone in the company.

> **Exam cue:** SoD divides **responsibilities**; least privilege limits **permissions**; need-to-know limits **information access**.

**Reference table:** [Personnel security principles](CISSP_Domain_1_Reference_Tables.md#personnel-security-principles).

### Candidate screening and hiring

**Sequence:** Define job criteria → Screen and interview → Conduct lawful, role-appropriate background checks.

> **Exam cue:** Follow privacy, employment and anti-discrimination requirements. Publicly available information is not automatically unrestricted for hiring decisions. Use only relevant, legally permitted checks.

**Reference table:** [Personnel screening and lifecycle](CISSP_Domain_1_Reference_Tables.md#personnel-lifecycle).

### Employment agreements and policies

Have employees acknowledge and sign applicable agreements before granting access. Document responsibilities, compliance obligations and consequences of violations. A signed acknowledgement provides evidence that the employee accepted the requirements.

- **Non-Disclosure Agreement (NDA)** — Protect confidential information, including after employment ends, according to its terms. Identify protected information, permitted disclosures and duration.  
  *Example:* Employee cannot disclose a confidential design to a new employer.
- **Non-compete agreement** — Restrict specified competitive employment or activities after departure, where legally enforceable.  
  *Example:* Employee may be restricted from joining a defined competitor for a specified period.
- **Acceptable Use Policy (AUP)** — Define permitted and prohibited use of organizational assets.  **Example:** Prohibit unauthorized software installation on company laptops.
- **Gift policy** — Limit gifts given or received to prevent improper influence, bribery and conflicts of interest.  **Example:** Reject a supplier's gift that exceeds the permitted limit.
- **Conflict of interest policy** — Identify and disclose personal interests that may compromise unbiased business decisions.  
  *Example:* Disclose a family relationship with a potential supplier and follow the required approval process.

> **Exam cue:** NDA restricts **disclosure of information**; a non-compete restricts **competitive activities**. Non-compete enforceability varies by jurisdiction; do not memorize a fixed duration.

### Employment lifecycle — onboarding, transfers and offboarding

**Sequence:** Onboarding → Transfer / role change → Termination / offboarding.

- Onboarding: screening, agreements, awareness and policy acknowledgement; then authorize necessary access.
- Transfer: revoke former-role access and grant only current-role permissions; prevent privilege accumulation.
- Voluntary termination: revoke access at effective departure time. Involuntary termination: coordinate with Human Resources (HR) and security; revoke access immediately at the approved termination point.

#### Offboarding checklist

- Revoke logical and physical access, including accounts, active sessions, tokens, keys and badges.
- Collect organizational property, such as laptops and mobile devices.
- Change shared passwords or other shared access credentials the departing employee knew, according to the required time in the termination policy.
- Remind the employee of continuing NDA and other applicable obligations; complete required exit documentation.
- Conduct the process with dignity, confidentiality and appropriate witnesses. Dion recommends two or more people witnessing involuntary termination to reduce disputes and confrontation.

> **Exam cue:** Prioritize timely access revocation; do not wait for the employee to return equipment. Use least privilege and formal authorization throughout the lifecycle. Similar security and access requirements should be included in applicable vendor, consultant and contractor agreements (see [Supply Chain Risk Management](#111-supply-chain-risk-management-scrm)).

**Reference table:** [Personnel lifecycle — onboarding, transfer, termination](CISSP_Domain_1_Reference_Tables.md#personnel-lifecycle).

---

## 1.9 Risk management concepts

**Study flow:** Understand risk → assess and analyze → respond → select and assess controls → monitor → apply risk frameworks.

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

- [**Threat**](https://csrc.nist.gov/glossary/term/threat) — Potential cause of harm.  **Example:** Power outage.
- [**Vulnerability**](https://csrc.nist.gov/glossary/term/vulnerability) — Weakness that permits harm.  **Example:** No backup power.
- [**Risk**](https://csrc.nist.gov/glossary/term/risk) — Potential loss when a threat exploits a weakness.  **Example:** Delayed salary payments.

> **Exam cue:** A risk scenario requires a relevant threat and vulnerability. Assess the risk level using **likelihood and impact**. Unknown threats or weaknesses may still exist.

### Four risk management activities

[National Institute of Standards and Technology (NIST) Special Publication (SP) 800-39](https://csrc.nist.gov/pubs/sp/800/39/final) — **Frame → Assess → Respond → Monitor**. Framing guides the other activities throughout the cycle.

### Risk assessment

*Lecture 34 — Understanding Risk Assessments*

**Purpose:** Provide management with evidence for informed risk decisions. Risk assessment identifies, analyzes and evaluates risks; risk analysis estimates likelihood and impact. Dion notes that the terms are often used interchangeably on the exam.

[NIST SP 800-30, Revision 1](https://csrc.nist.gov/pubs/sp/800/30/r1/final) — four steps in order:

**Sequence:** Prepare → Conduct → Communicate and share results → Maintain.

**Conducting the assessment:** Threat source → threat event → vulnerabilities and predisposing conditions → likelihood → impact → risk.

For an adversarial threat source, consider capability, intent and targeting. A predisposing condition (e.g., a storm-prone location) increases susceptibility; it is distinct from a vulnerability (e.g., no backup power). The same threat may affect multiple assets; evaluate likelihood and impact in context.

Combine likelihood and impact; compare risks with business risk tolerance. The assessment informs a decision, but does not authorize the assessor to accept risk.

**Reference table:** [Risk management and risk assessment steps](CISSP_Domain_1_Reference_Tables.md#risk-management-and-assessment).

### Risk analysis methods

*Lecture 36 — Conducting Risk Assessments*

- **Qualitative:** descriptive risk ratings (low, moderate, high), particularly when monetary data is limited.
- **Quantitative:** estimates frequency and financial loss; supports cost–benefit analysis.
- **Hybrid:** combines qualitative rankings and quantitative estimates.

**Delphi technique** — experts submit anonymous, independent estimates in repeated rounds. A facilitator summarizes responses to help the group reach consensus without peer or authority bias.

#### Cost–benefit analysis (CBA)

**Example from Dion:** A web server is worth \$30,000; an incident causes 50% loss. A Web Application Firewall (WAF) costing \$30,000/year reduces expected incidents from 10 to 3 per year.

**Calculation sequence:**

1. Asset Value (AV) = \$30,000. Exposure Factor (EF) = 50%.
2. Single Loss Expectancy (SLE) = AV × EF = \$15,000 (before and after the control).
3. Annualized Rate of Occurrence (ARO) = expected incidents/year; before = 10, after = 3. (Once every four years = 0.25.)
4. Annualized Loss Expectancy (ALE) = SLE × ARO; before = \$150,000, after = \$45,000.

**Annual Cost of Safeguard (ACS)** = \$30,000/year.

- **Annual loss avoided** = ALE before − ALE after = \$105,000.
- **Net annual benefit** = (ALE before − ALE after) − ACS = **\$75,000**.
- **Total annual expected cost after treatment** = residual ALE + ACS = \$75,000.

> **Exam cues:** The WAF reduces **frequency (ARO)**, not loss per incident (SLE). The break-even safeguard cost is \$105,000/year. ALE estimates expected loss, not guaranteed loss.

For discretionary controls, weigh **cost** (proportionate to benefit), **benefit** (business problem solved) and **security** (risk reduction and compliance). Consider business impact, not just the asset purchase price; mandatory requirements still apply.

### Risk responses

*Lecture 24 — Risk Response and Monitoring*

- **Mitigate/reduce** — lower likelihood or impact.
- **Transfer/assign** — shift specified financial loss or contractual responsibility (insurance).
- **Deter** — discourage harmful activity; a mitigation technique.
- **Avoid** — discontinue the risky activity.
- **Accept** — authorized decision to retain the risk within tolerance.

- **Mitigation vs. avoidance:** Reduce risk vs. remove the activity creating the specific risk.
- **Transfer** does not transfer ultimate organizational accountability.
- **[Residual risk](https://csrc.nist.gov/glossary/term/residual_risk)** — risk remaining after treatment. Management accepts it explicitly or chooses further treatment; ignoring risk is not sound acceptance.

**Reference table:** [Risk analysis, calculations and responses](CISSP_Domain_1_Reference_Tables.md#risk-analysis-and-responses).

### Risk monitoring and continuous improvement

Monitor control effectiveness and compliance; reassess likelihood, impact and cost–benefit periodically and after changes; improve controls and retest. For example, review the WAF's effectiveness when a new application is deployed.

#### Risk maturity and heat maps

A [Risk Maturity Model (RMM)](https://www.rims.org/resources-and-tools/tools/risk-maturity-model) assesses how well an organization manages risk. Dion's maturity heat map shows **proactivity × effectiveness**, with color indicating average coverage. A typical risk heat map instead shows **likelihood × impact**.

#### Likelihood and impact matrix

Ratings from 1 to 5 give an illustrative **semi-quantitative** score (not a monetary loss estimate).

**Score = likelihood (1–5) × impact (1–5).** Scores range from 1 to 25. Use organizational tolerance to assign risk ratings/colors. For illustration: 2 × 2 = 4; 3 × 4 = 12; 5 × 5 = 25.

> **Exam cue:** Likelihood 5 × impact 3 = 15; reversing them gives the same score but more severe consequences. Re-score risks when conditions change; prioritize risks outside tolerance. Color thresholds depend on organizational criteria.

### Defense in depth and security controls

*Lecture 25 — Controls and Countermeasures*

[**Defense in depth**](https://csrc.nist.gov/glossary/term/defense_in_depth) — use multiple layers of protection so that failure of one does not expose the asset. Controls must reduce risk, support the business and comply with governance.

#### Three control categories — how they work

**Administrative** (policy/process); **Technical/logical** (system enforcement); **Physical** (locks, alarms, guards).

#### Seven control functions — what they do

- **Deterrent** — discourage (warning banner).
- **Preventive** — stop (access control).
- **Detective** — discover (alarm, log review).
- **Corrective** — fix a detected problem.
- **[Compensating](https://csrc.nist.gov/glossary/term/compensating_security_control)** — comparable alternative when required control cannot be implemented (MFA gateway for a legacy application).
- **Directive** — instruct (mandatory incident reporting).
- **Recovery** — restore (backup restoration).

**Exam distinctions:**

- Category is **how** a control works; function is **what** it achieves. The same control can have multiple functions.
- Visible guard = deterrent; door alarm = detective; responding guard = corrective.
- Policy instructs = directive; stated penalties discourage = deterrent.
- MFA is normally preventive; it is compensating when used as an alternative to a required control that cannot be implemented directly.
- Corrective fixes a problem; recovery restores operations.

**Reference table:** [Control categories and functions](CISSP_Domain_1_Reference_Tables.md#control-selection-and-assessment).

### Information Security Continuous Monitoring (ISCM)

*Lecture 26 — Continuous Monitoring*

Maintain ongoing awareness of security posture by assessing **all three control categories** against current threats and vulnerabilities. Security Information and Event Management (SIEM) and logs contribute evidence, but ISCM is not merely log monitoring. Continuous means frequent enough to respond to risk, not necessarily real-time.

#### Monitoring strategy

**Scope** — what; **Method** — how; **Frequency** — how often; **Metric** — effectiveness measurement.

Document these elements and targets in the continuous monitoring plan. Consider production, recovery and third-party environments as applicable.

**Assessment evidence:** Preserve the control baseline, previous monitoring results and last review date. They support audits, security tests and risk assessments. Combine automated checks with manual inspection or interviews where necessary.

#### Six-step monitoring cycle (NIST SP 800-137)

[NIST SP 800-137](https://csrc.nist.gov/pubs/sp/800/137/final) — know the steps in order.

**Purpose and continuous flow:** NIST SP 800-137 ensures that security controls remain effective as threats, vulnerabilities and business requirements change. First, **define** a monitoring strategy based on risk tolerance, then **establish** what to monitor, how often and how to measure effectiveness. **Implement** monitoring to collect evidence, **analyze and report** findings to management, and **respond** by addressing identified risks. Finally, **review and update** the monitoring program and repeat the cycle.

> **Exam cue:** Continuous monitoring evaluates the effectiveness of all security controls — administrative, technical and physical — not just system logs.

**Sequence:** Define → Establish → Implement → Analyze and report → Respond → Review and update.

**Related standard:** [ISO/IEC 27004](https://www.iso.org/standard/64120.html) (International Organization for Standardization / International Electrotechnical Commission) — monitoring, measurement, analysis and evaluation of information security performance and Information Security Management System (ISMS) effectiveness.

**Purpose and continuous flow:** ISO/IEC 27004 helps determine whether information security controls, processes and the Information Security Management System (ISMS) are effective. **Monitor** how controls and processes operate, **measure** their performance using defined metrics, **analyze** the results to identify gaps and trends, and **evaluate** whether the results meet security objectives. Use the findings to improve the ISMS and repeat the cycle.

**Example:** Track the percentage of servers patched within the required timeframe, analyze missed deadlines, compare performance with the target, and improve the patching process if the target is not met.

**Remember:** Monitor → Measure → Analyze → Evaluate (conceptual flow, not a mandatory numbered process).

> **Exam focus (Dion):** Know the purpose and six steps of ISCM. The three tiers (organization → mission/business processes → information systems) explain the flow of strategy and monitoring feedback; detailed tier responsibilities need not be memorized.

**Reference table:** [Continuous monitoring process and strategy](CISSP_Domain_1_Reference_Tables.md#continuous-monitoring).

### Control assessments

*Lectures 37–38 — Control Assessments and Privacy Control Assessments*

A control assessment verifies whether a control is correctly implemented, effective and meets requirements. Assess before production and throughout the system life cycle.

**Privacy focus:** [Personally Identifiable Information (PII)](https://csrc.nist.gov/glossary/term/personally_identifiable_information) identifies a person alone or in combination with other data. Dion emphasizes the General Data Protection Regulation (GDPR) and Health Insurance Portability and Accountability Act (HIPAA).

- **[Security Control Assessment (SCA)](https://csrc.nist.gov/glossary/term/security_control_assessment)** — verify security controls.
- **[Privacy Threshold Analysis (PTA)](https://www.aphis.usda.gov/privacy/pta-pia-sorn)** — screen for PII and determine need for PIA.
- **[Privacy Impact Assessment (PIA)](https://csrc.nist.gov/glossary/term/privacy_impact_assessment)** — assess potential harm to individuals.
- **[Privacy Control Assessment (PCA)](https://csrc.nist.gov/glossary/term/privacy_control_assessment)** — verify privacy controls and compliance.

**Privacy flow:** Suspect PII → PTA → PIA (if required) → select and implement controls → PCA → remediate, retest and monitor.

#### Privacy impact assessment checklist

[NIST SP 800-122](https://csrc.nist.gov/pubs/sp/800/122/final) — throughout the System Development Life Cycle (SDLC), ask: What personal data is collected, why and how is it used? Who receives it, where is it stored and how is it protected? Could less data be collected or shared? Document risks, alternatives and decisions.

#### Security and privacy control assessment process

[NIST SP 800-53A, Revision 5](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final) uses the same four activities for security and privacy assessments; the first two are pre-assessment activities.

**Memory aid (Dion):** Privacy Drives Continuous Assessment (PDCA) — **Prepare → Develop the assessment plan → Conduct → Analyze results**. Different from the Plan–Do–Check–Act cycle.

> **Exam cue:** Obtain approval before testing; follow the approved scope and protect sensitive evidence. Assessors recommend remediation; management makes risk decisions.

Agree on objective pass/fail criteria and repeatable procedures before the assessment. A scanner alone cannot prove privacy compliance. For inherited cloud controls, verify the provider’s responsibility and assurance evidence instead of unnecessarily duplicating its tests.

#### Conducting the assessment

**Examine** (inspect evidence); **Interview** (ask personnel); **Test** (exercise controls against expected results).

> **Exam trap:** NIST uses examine, interview and **test**; Payment Card Industry Data Security Standard (PCI DSS) uses examine, interview and **observe**. A scan alone does not establish compliance.

#### Privacy remediation and monitoring

- **Assessment report** — scope, approach, evidence, actual vs. expected results, findings, risks and business impact.
- **[Plan of Action and Milestones (POA&M)](https://pages.nist.gov/OSCAL/learn/concepts/layer/assessment/poam/)** — tracks corrective actions prioritized by severity, owners, deadlines and resources (including applicable regulatory deadlines).
- **Retest and monitor** — verify fixes using repeatable tests and Key Performance Indicators (KPIs). Example: after removing account numbers from a manager's payroll export, measure the percentage of exports exposing prohibited fields (target 0%).

The assessor reports findings and recommends action; management makes risk decisions. Detailed assessment role assignments, collaboration tools and report templates are not memorization priorities.

**Reference table:** [Security and privacy control assessment](CISSP_Domain_1_Reference_Tables.md#control-selection-and-assessment).

### Risk management frameworks

*Lectures 29–33 — Risk and security frameworks*

**Reference tables:** [Risk management frameworks](CISSP_Domain_1_Reference_Tables.md#risk-management-frameworks) · [Control standards](CISSP_Domain_1_Reference_Tables.md#control-standards) · [SABSA architecture](CISSP_Domain_1_Reference_Tables.md#sabsa-architecture).

*Lectures 32 and 39:* [PCI DSS requirements and assessments](#payment-card-industry-data-security-standard-pci-dss) are consolidated in Section 1.4.

#### National Institute of Standards and Technology (NIST) Risk Management Framework (RMF)

*Lecture 29*

[NIST SP 800-37, Revision 2](https://csrc.nist.gov/pubs/sp/800/37/r2/final) integrates security and privacy throughout the system life cycle. Revision 2 added **Prepare** to the earlier six steps.

**Sequence:** Prepare → Categorize → Select → Implement → Assess → Authorize → Monitor.

**Purpose and continuous flow:** NIST SP 800-37 Rev. 2 is the Risk Management Framework (RMF) for managing security and privacy risks throughout a system's life cycle. First, **prepare** by defining the risk context, roles and responsibilities, then **categorize** the system according to the potential impact of losing confidentiality, integrity or availability. **Select** and tailor appropriate controls, **implement** and document them, and **assess** whether they work as intended. The Authorizing Official (AO) then **authorizes** operation if the residual risk is acceptable; otherwise, further action is required. Continuously **monitor** changes, risks and control effectiveness, revisiting earlier steps when necessary.

- **Inherited (common) controls:** A hosted server may inherit access controls and fire suppression from the data center. Identify the provider, verify coverage and address gaps.
- **Authorization to Operate (ATO):** The AO, not the assessor, authorizes operation. No universal authorization duration. The [authorization package](https://csrc.nist.gov/pubs/sp/800/37/r2/final) includes security/privacy plans, assessment reports, POA&M and an executive summary.
- **Exam trap:** SP 800-39 **Assess** estimates risk; RMF **Assess** evaluates controls. Know all seven RMF steps in order.

#### NIST Cybersecurity Framework (CSF)

*Lecture 30*

The CSF helps organizations manage and communicate cybersecurity risk and outcomes. It is generally voluntary unless required. CSF defines outcomes; RMF defines a risk management and authorization process. They can be used together.

**Three components**

**Core** — outcomes (functions, categories, subcategories); **Tiers** — rigor; **Organizational Profiles** — current versus target outcomes.

**Profile example:** Current — only administrators use MFA. Target — all payroll users use MFA. The gap guides improvement priorities. Informative references map outcomes to supporting standards and controls.

Prioritize profile gaps using business objectives, threats, stakeholder expectations, applicable obligations, resources and risk tolerance. The CSF describes outcomes rather than prescribing one set of controls.

**[Four tiers](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.1302.pdf)**

**Partial → Risk Informed → Repeatable → Adaptive** (increasing rigor; not required progression).

Tiers describe rigor; they are not maturity ratings, assurance levels or percentages of implementation. Tier 4 is not mandatory.

**Core functions:** [CSF 1.1](https://nvlpubs.nist.gov/nistpubs/cswp/nist.cswp.04162018.pdf), used by Dion, has five functions; [CSF 2.0](https://doi.org/10.6028/NIST.CSWP.29) adds **Govern**, previously part of Identify. Functions work together continuously, not as a fixed sequence.

**Govern, Identify, Protect, Detect, Respond, Recover** (six concurrent functions, not workflow steps).

**Purpose and conceptual flow:** NIST Cybersecurity Framework (CSF) 2.0 helps organizations manage and reduce cybersecurity risk. **Govern** by setting cybersecurity strategy, policies, responsibilities and risk priorities; **Identify** the assets, suppliers and risks that need attention; **Protect** them through appropriate safeguards; **Detect** suspicious activity and security incidents; **Respond** by containing and managing incidents and communicating with stakeholders; and **Recover** by restoring affected systems and services and communicating recovery progress. The six functions work together continuously, not as fixed sequential steps; Govern guides the other five.

> **Exam cues:** Creating backups = Protect; restoring from backup = Recover. In CSF 2.0, improvement from exercises is **Identify → Improvement**; putting response/recovery plans into action is Respond/Recover. Know components, tiers and functions, not detailed category or control mappings.

#### ISO/IEC 27001:2022 and ISO/IEC 27002:2022

*Lecture 31*

- **[ISO/IEC 27001](https://www.iso.org/standard/27001)** — certifiable Information Security Management System (ISMS) requirements.
- **[ISO/IEC 27002](https://www.iso.org/standard/75652.html)** — guidance on information security controls, not standalone certification.

**Remember:** 27001 defines ISMS requirements; 27002 provides control guidance. Clauses 4–10 contain mandatory management-system requirements (0–3 are introductory).

**Clauses 4–10:** Context → Leadership → Planning → Support → Operation → Performance evaluation → Improvement. Clause structure, not a prescribed workflow.

**Annex A and the [Statement of Applicability (SoA)](https://committee.iso.org/files/live/sites/jtc1sc27/files/resources/ISO-IECJTC1-SC27-WG1_N3298_Auditing%20Practices%20Note%20-%20SoA.pdf).** Annex A has 93 reference controls across four themes: organizational, people, physical and technological. Select necessary controls based on risk and obligations, compare with Annex A (Clause 6.1.3) to avoid omissions, and document necessary controls, inclusion/exclusion justification and implementation status in the SoA. Not every Annex A control is mandatory.

> **Exam focus:** Understand the scope → leadership → plan → support → operate → evaluate → improve flow and unique purpose of each clause; detailed numbering, subclauses and controls are low priority. Performance evaluation finds a gap; improvement addresses its cause and verifies the correction.

#### International Organization for Standardization (ISO) 31000:2018

[ISO 31000](https://www.iso.org/standard/31000) provides guidance for managing any type of risk. Goal: **create and protect value**.

**Eight principles (Clause 4)**

**Integrated; Structured and comprehensive; Customized; Inclusive; Dynamic; Best available information; Human and cultural factors; Continual improvement.**

**Best available information** — Use evidence while recognizing uncertainty.

**Framework (Clause 5):** Leadership and commitment drive integration, design, implementation, evaluation and improvement.

**Process (Clause 6):** Scope, context and criteria → risk assessment (identify → analyze → evaluate) → treatment. Communication, monitoring, review, recording and reporting occur throughout.

> **Exam focus (Dion):** Know the principles and the overall purpose; no need to memorize detailed framework or process steps.

#### Committee of Sponsoring Organizations of the Treadway Commission (COSO)

[COSO Enterprise Risk Management (ERM)](https://www.coso.org/enterprise-risk-management) integrates risk with strategy and business performance.

**Five components:** Governance and culture; strategy and objective-setting; performance; review and revision; information, communication and reporting.

> **Exam trap:** COSO ERM manages enterprise risk; COSO's separate [Internal Control—Integrated Framework](https://www.coso.org/internal-control) supports internal control over financial reporting under Sarbanes-Oxley Act (SOX) Section 404. See Section 1.3.

#### Sherwood Applied Business Security Architecture (SABSA)

*Lecture 33*

[SABSA](https://sabsa.org/sabsa-executive-summary/) is a business-driven, risk-focused enterprise security architecture methodology. **Traceability** connects every security requirement and design decision to a business objective. It integrates existing standards rather than replacing them.

**Life cycle:** Strategy & Planning → Design → Implement → Manage & Measure (feedback to planning).

**Six layers and viewpoints:** Contextual (Business); Conceptual (Architect); Logical (Designer); Physical (Builder); Component (Tradesman); Service Management (Manager). Architecture perspectives, not lifecycle steps.

**SABSA matrix:** Six layers × six questions — **What** (assets), **Why** (motivation), **How** (processes), **Who** (people), **Where** (location), **When** (time). Understand how requirements trace from business needs to implementation.

> **Exam focus (Dion):** Know the six layers, their viewpoints and unique purposes, life cycle and matrix concept; not every matrix cell.

**Reference table:** [SABSA lifecycle and layers](CISSP_Domain_1_Reference_Tables.md#sabsa-architecture).

---

## 1.10 Threat modeling

**Study flow:** Threat intelligence → when and where to model → choose a methodology → prioritize weaknesses and risks.

### Threat intelligence

[Threat intelligence](https://csrc.nist.gov/pubs/sp/800/150/final) combines external reports with internal evidence to improve **situational awareness** and guide defenses.

- An **Indicator of Compromise (IoC)** is a clue to investigate, such as a domain linked to fraudulent payroll emails.
- **Tactics, Techniques and Procedures (TTPs)** describe an attacker’s goal, method and specific actions. If fraudsters impersonate employees to redirect pay, verify account changes through a trusted channel.

### When to model threats

[Threat modeling](https://devguide.owasp.org/en/04-design/01-threat-modeling/) identifies what could go wrong and prioritizes safeguards. The **attack surface** includes all the ways someone could access or influence a system.

- **Proactive** — Anticipate threats during design and reduce the attack surface **before deployment**. Limit who can request bank changes and require a second approver.
- **Reactive** — Update the model **after deployment** in response to new evidence. An incident may reveal that help desk requests also need a second approver.

### Three ways to identify threats

**Attacker-focused** — who and why; **Asset-focused** — what is valuable; **System-focused** — where the process or system could fail.

**Reference table:** [Threat identification approaches](CISSP_Domain_1_Reference_Tables.md#threat-modeling-methods).

### Reduction analysis (system decomposition)

**Reduction analysis** breaks a complex system into its core components to identify potential threats and trust boundaries. A **Data Flow Diagram (DFD)** represents external entities (rectangles), processes (circles), data stores (parallel lines), data flows (arrows) and trust boundaries (dashed lines).

> **Exam cue:** Threat modeling + system decomposition + data flows and trust boundaries → reduction analysis. Data modeling focuses on data structures and relationships, not threat identification through system decomposition.

### Threat modeling methodologies

#### NIST data-centric system threat modeling

The [National Institute of Standards and Technology (NIST) draft Special Publication 800-154](https://csrc.nist.gov/pubs/sp/800/154/ipd) follows **specific data** through a system.

**Sequence:** Identify and characterize the system and data → Select attack vectors → Characterize security controls → Analyze the model.

**Purpose and flow:** NIST draft SP 800-154 helps identify threats to specific data within a system and evaluate whether its safeguards are adequate. First, **identify and characterize** the data to protect, the systems handling it and how it flows. Then **select attack vectors** — plausible ways the data could be compromised — and **characterize security controls** that protect against those threats. Finally, **analyze the model** to identify gaps, evaluate remaining risk and prioritize improvements.

**Example:** Trace employee bank details through the payroll system, identify the risk of unauthorized changes, review identity verification and independent approval controls, and determine whether additional safeguards are needed.

#### Process for Attack Simulation and Threat Analysis (PASTA)

[PASTA](https://versprite.com/resources/blog/what-is-pasta-threat-modeling/) links **business objectives** to technical threats and business consequences in **seven stages**.

**Sequence:** Define objectives → Define technical scope → Application decomposition → Threat analysis → Vulnerability and weakness analysis → Attack modeling and simulation → Risk analysis and management.

#### OCTAVE Allegro

[Operationally Critical Threat, Asset, and Vulnerability Evaluation (OCTAVE) Allegro](https://www.sei.cmu.edu/library/introducing-octave-allegro-improving-the-information-security-risk-assessment-process/) assesses risk to **information assets** in **four phases and eight steps**.

**Four phases:** Establish drivers → Profile assets → Identify threats → Identify and mitigate risks.

**Eight steps:** Set risk measurement criteria → Profile information assets → Identify asset containers → Identify areas of concern → Develop threat scenarios → Identify risks → Analyze risks → Select mitigation approach.

#### Other methods

- [**Trike**](https://trike.sourceforge.net/home.shtml) — Open-source, risk-based method. Map **who may do what to each asset**.
- [**Visual, Agile, and Simple Threat (VAST) modeling**](https://sei.cmu.edu/blog/threat-modeling-12-available-methods/) — Supports **Agile development** at scale with separate application and operational threat models.

**Reference table:** [NIST SP 800-154, PASTA, OCTAVE and other threat modeling methods](CISSP_Domain_1_Reference_Tables.md#threat-modeling-methods).

---

## 1.11 Supply Chain Risk Management (SCRM)

**Study flow:** Identify supplier risks → set acquisition and contract requirements → assess and monitor suppliers → recognize relevant frameworks.

*Jason Dion · Section 4 · Lecture 27*

Assess each supplier, vendor and service provider for security risks and potential disruptions. Prioritize those with sensitive data access or whose failure could interrupt critical operations.

### Supply chain risks

- **Unintentional failure** — Inadequate personnel screening, weak security practices or unreliable deliveries.  **Safeguard:** Check screening procedures and qualify a backup supplier.
- **Product tampering or counterfeiting** — A supplier delivers an altered or counterfeit component.  **Safeguard:** Buy from approved sources and verify authenticity before use.
- **Service provider exposure** — A provider exposes sensitive data or intellectual property, or an outage disrupts operations.  **Safeguard:** Limit access and test recovery arrangements.

### Security requirements and acquisition

1. **Before purchase**, define minimum security requirements for goods and services. Include applicable legal and regulatory obligations in the acquisition policy.
2. **In the contract**, specify supplier duties. Use a **Service Level Agreement (SLA)** for measurable targets, such as notifying the customer within four hours of confirming an incident.
3. **During service**, [verify compliance](https://csrc.nist.gov/pubs/sp/800/161/r1/upd1/final) and reassess suppliers when their access, services or risk changes.

### Supplier assessments

**On-site assessment** — observe actual practices; **Documentation review** — examine records and policies; **Third-party audit** — independent assessment (verify services and dates covered).

> **Exam cue:** “On-site” tells you **where** the assessment happens. “Third-party” tells you **who** performs it. An independent auditor can do both an on-site visit and a documentation review.

**Reference table:** [Supply chain acquisition, supplier assessment and standards](CISSP_Domain_1_Reference_Tables.md#supply-chain-management).

### Supply chain frameworks

- [National Institute of Standards and Technology Interagency Report (NIST IR) 7622](https://csrc.nist.gov/pubs/ir/7622/final) — *Notional Supply Chain Risk Management Practices for Federal Information Systems*.
- [Committee on National Security Systems Directive (CNSSD) 505](https://archive.dni.gov/files/NCSC/documents/supplychain/CNSSD_505_Final2-891B85C3-.pdf) — Supply chain risk management requirements for **United States national security systems**.
- [International Organization for Standardization (ISO) 28000:2022](https://www.iso.org/standard/79612.html) — **Security management system** requirements, including supply chain security, across industries.

---

## 1.12 Security awareness

**Study flow:** Build a security-aware culture → train personnel → recognize and report social engineering.

*Jason Dion · Section 2*

- **Main goal** — Build safer habits. Senior management leads the change.
- **Responsibilities** — Teach staff their security duties.
- **Compliance** — Meet [Governance, Risk and Compliance (GRC)](https://www.isc2.org/landing/governance-risk-compliance) requirements.
- **Examples** — Posters, banners and flyers in busy areas, weekly newsletters, blog updates, videos, seminars and webinars.
- **Security champion** — Promotes the program within the team on management’s behalf.
- **Gamification** — Uses points, badges or challenges to encourage participation.

**Lecture 5 focus.** Security awareness helps staff recognize social engineering, including phishing and impersonation.

**Payroll example.** An email claims to be from an employee asking to redirect their salary. Staff should verify the request through a trusted channel and report suspected phishing.

**Reference table:** [Security awareness program lifecycle](CISSP_Domain_1_Reference_Tables.md#security-awareness-program).

### Social engineering methods

- **Pretexting** — A **made-up story** to gain trust or create guilt.
- **Quid pro quo** — An **exchange**. Someone offers help or a reward in return for sensitive information or access.
- **Spam over Internet Telephony (SPIT)** — Unsolicited **internet calls**, often prerecorded.
- **Spam over Instant Messaging (SPIM)** — Unsolicited **chat messages**, often with a link.

> **Exam cue:** A fake bank alert sent to thousands of chat users combines **pretexting** (the story) and **SPIM** (the channel).
