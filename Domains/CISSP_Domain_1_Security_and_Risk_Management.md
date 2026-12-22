# CISSP Domain 1 — Security and Risk Management

## 1.1 Professional ethics

### ISC2 Code of Ethics

*Jason Dion · Section 2 · Lecture 6*

**PAPA** helps recall the four mandatory canons in order — **P**rotect → **A**ct → **P**rovide → **A**dvance.

| Canon | ISC2 wording | Dion’s memory aid |
|---|---|---|
| I | **Protect** society, the common good, necessary public trust and confidence, and the infrastructure. | Protect everything you are responsible for. |
| II | **Act** honorably, honestly, justly, responsibly, and legally. | Act with good intentions. |
| III | **Provide** diligent and competent service to principals. | Provide your best efforts. |
| IV | **Advance** and protect the profession. | Advance your knowledge and skills. |

**Principals** are the employers or clients you serve. **Principles** are the rules or values that guide your conduct.

**Section 2 quiz.** A virus on an internal server could spread and disrupt services others rely on. Preventing wider harm to people and infrastructure points to **Canon I**.

### Applying the canons to a software release

- **I — Public safety.** Escalate a defect that could put patients at risk, even if the release is delayed.
- **II — Honest conduct.** Refuse to report a failed safety test as a pass.
- **III — Competent service.** Bring in a qualified specialist if you lack the expertise to validate the fix.
- **IV — The profession.** Teach peers what the team learned while protecting confidential information.

**Exam cue.** If two canons seem relevant, identify the exact duty the question asks about. The danger to patients points to **I**. Falsifying the test report points to **II**.

[ISC2 Code of Ethics](https://www.isc2.org/ethics) · [CISSP exam outline](https://www.isc2.org/certifications/cissp/cissp-certification-exam-outline)

## 1.3 Security governance

### Organizational roles and responsibilities

*Jason Dion · Section 2 · Lecture 9 and quiz*

| Role | Main responsibility | Example in a payroll system |
|---|---|---|
| **Security Manager** | Develops and manages the security program and leads the people involved. | Assigns staff and resources to protect payroll. |
| **Security Officer** | Puts the approved security strategy into practice and maintains the program. | Sets up quarterly access reviews and follows up on missed reviews. |
| **Security Analyst** | Detects, investigates and responds to threats and attacks. | Investigates an alert about an unusual export of salary records. |
| **Security Engineer** | Designs, tests and deploys technical security solutions. | Builds and tests the alert for unusual salary exports. |
| **Information System Owner** | Oversees **one system’s lifecycle** from procurement and development through integration, operation and maintenance. | Ensures the payroll system still meets security requirements after an upgrade. |
| **Data Owner** | Classifies the data and is accountable for deciding how it must be protected. | Classifies salaries as confidential and decides who may export them. |
| **Data Custodian** | Implements and maintains the safeguards the data owner requires. | Applies approved export permissions and encrypts payroll backups. |
| **Data Steward** | Provides expertise on what the data means, its quality and how to use it correctly. | Defines gross and net pay and flags records that mix them up. |
| **Administrator** | Uses privileged access to set up and maintain the information system. | Installs the payroll application and patches its servers. |
| **Auditor** | Independently checks evidence of compliance with security policy. | Compares dated approvals with policy deadlines to verify that each quarterly review took place on time. |
| **User** | Accesses the system to perform authorized tasks. | A payroll clerk processes salaries using approved access. |

**Exam cue.** When several roles “implement” something, look at **what** they implement. The **officer** puts the program into practice, the **engineer** builds the technical solution, the **custodian** applies safeguards to the data, and the **administrator** maintains the system.

**Quick recall.** Who may export salary data? The **data owner** decides. What does each field mean? The **steward** explains. Who enforces the decision? The **custodian** applies the permissions.

[National Institute of Standards and Technology (NIST) Special Publication 800-18, Revision 1, §1.7.2](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-18r1.pdf#page=12)

### Due care and due diligence

*Jason Dion · Section 3*

| Concept | What to remember | Payroll example |
|---|---|---|
| **Due care** | **Do protect.** Put reasonable safeguards in place. | Restrict salary exports to authorized staff. |
| **Due diligence** | **Do maintain.** Assess risks, research safeguards and verify they keep working. | Check who needs access, then test regularly that others are blocked. |

## 1.4 Laws, regulations and industry standards

*Jason Dion · Section 3*

| United States law | What to remember |
|---|---|
| [Federal Trade Commission Act (FTC Act)](https://www.ftc.gov/legal-library/browse/statutes/federal-trade-commission-act) | **Unfair or deceptive practices**, including false privacy promises. |
| [Gramm-Leach-Bliley Act of 1999 (GLBA)](https://www.ftc.gov/business-guidance/resources/how-comply-privacy-consumer-financial-information-rule-gramm-leach-bliley-act) | Financial institutions protect **customer financial data** and offer an **opt-out** for certain third-party sharing. |
| [Privacy Act of 1974](https://www.justice.gov/opcl/privacy-act-1974) | Limits how **federal agencies** disclose personal records. Individuals can request access and corrections. |
| [Electronic Communications Privacy Act (ECPA)](https://bja.ojp.gov/program/it/privacy-civil-liberties/authorities/statutes/1285) | Limits **interception** and access to **stored communications**. |
| [Health Insurance Portability and Accountability Act (HIPAA)](https://www.hhs.gov/hipaa/for-professionals/security/laws-regulations/index.html) | The Privacy Rule covers **Protected Health Information (PHI)** in any form. The Security Rule covers **electronic PHI**. |
| [Health Information Technology for Economic and Clinical Health Act (HITECH)](https://www.hhs.gov/hipaa/for-professionals/privacy/guidance/business-associates/factsheet/index.html) | Makes **business associates** directly liable for certain HIPAA duties, including breach notification. |
| [Genetic Information Nondiscrimination Act (GINA)](https://www.genome.gov/about-genomics/policy-issues/Genetic-Discrimination) | Prohibits genetic discrimination in **employment and health insurance**. |
| [Sarbanes-Oxley Act (SOX)](https://www.sec.gov/newsroom/press-releases/2003-66-sec-implements-internal-control-provisions-sarbanes-oxley-act-adopts-investment-company-rd-safe) | Protects investors through **internal controls over financial reporting** at public companies. |
| [Computer Fraud and Abuse Act of 1986 (CFAA)](https://www.justice.gov/jm/jm-9-48000-computer-fraud) | Covers obtaining information **without or beyond authorized access**, computer fraud and damage to protected computers. |
| [Economic Espionage Act of 1996 (EEA)](https://www.justice.gov/archives/jm/criminal-resource-manual-1122-introduction-economic-espionage-act) | Criminalizes **trade secret theft** for commercial gain or to benefit a foreign government. |
| [National Information Infrastructure Protection Act of 1996 (NIIPA)](https://www.govinfo.gov/content/pkg/PLAW-104publ294/pdf/PLAW-104publ294.pdf#page=5) | **Expanded the CFAA** to cover computers used in interstate or foreign commerce or communication. |
| [USA PATRIOT Act of 2001](https://www.govinfo.gov/content/pkg/PLAW-107publ56/pdf/PLAW-107publ56.pdf#page=2) — Uniting and Strengthening America by Providing Appropriate Tools Required to Intercept and Obstruct Terrorism | Expanded **surveillance and information sharing** for counterterrorism investigations. |
| [Computer Security Act of 1987 (CSA)](https://www.govinfo.gov/content/pkg/STATUTE-101/pdf/STATUTE-101-Pg1724.pdf) | Required **security plans** for federal systems handling sensitive information and **security training** for personnel. |
| [Federal Information Security **Management** Act of 2002 (FISMA)](https://csrc.nist.gov/topics/laws-and-regulations/laws/FISMA) | Required each federal agency to establish a **risk-based security program**, including systems operated on its behalf by contractors. |
| [Federal Information Security **Modernization** Act of 2014 (FISMA)](https://csrc.nist.gov/Projects/risk-management/fisma-background) | Updated the 2002 law to emphasize **continuous monitoring** and **incident reporting**. |

### Payment Card Industry Data Security Standard (PCI DSS)

**Industry standard** for protecting payment card data. Card brands and acquiring banks usually require compliance through contracts. A law can also require it, as [Nevada law §603A.215](https://www.leg.state.nv.us/Division/Legal/LawLibrary/NRs/NRS-603A.html#NRS603ASec215) does for covered card transactions.

| Goal | [12 requirements](https://www.pcisecuritystandards.org/wp-content/uploads/2022/09/1.3-PCI-DSS-v4.0-Highlights_APPROVED_5.26.pdf#page=6) |
|---|---|
| Secure networks and systems | **1**. Maintain network controls such as firewalls. **2**. Harden configurations and change default passwords. |
| Protect data | **3**. Safeguard stored account data. **4**. Encrypt cardholder data over public networks. |
| Manage vulnerabilities | **5**. Keep malware protection current. **6**. Develop and maintain secure software and systems. |
| Control access | **7**. Enforce need-to-know. **8**. Identify and authenticate users. **9**. Restrict physical access to cardholder data. |
| Monitor and test | **10**. Log and monitor access. **11**. Test systems and networks regularly. |
| Govern security | **12**. Maintain security policies and programs for all personnel. |

### Basel II banking framework

[Basel II](https://www.bis.org/committees/bcbs/history) linked bank capital to credit, market and **operational risk**. Its three pillars are **minimum capital requirements**, **supervisory review** and **market discipline** through disclosure.

**Exam cue.** A bank loses money when its payment system fails. That loss is **operational risk**. A question about protecting card data points to **PCI DSS**.

### Personal Information Protection and Electronic Documents Act (PIPEDA)

[Canada’s federal private-sector privacy law](https://www.priv.gc.ca/en/privacy-topics/privacy-laws-in-canada/the-personal-information-protection-and-electronic-documents-act-pipeda/pipeda_brief/) generally requires **meaningful consent** to collect, use or disclose personal information in commercial activities. For activities within one province, a **substantially similar** provincial law may apply instead.

### General Data Protection Regulation (GDPR)

Adopted in 2016 and applicable since **25 May 2018**.

- **[Scope](https://commission.europa.eu/law/law-topic/data-protection/data-protection-explained_en)** — Covers processing linked to a European Union (EU) establishment. It can also cover organizations abroad that offer goods or services to people in the EU or monitor their behavior there.
- **Data subject** — The individual the data describes.
- **Controller** — Decides **why and how** to process data, as an employer does for payroll.
- **Processor** — Acts **on the controller’s instructions**, as a payroll provider does for the employer.
- **[Individual rights](https://commission.europa.eu/law/law-topic/data-protection/information-individuals_en)** — Be informed, access data, correct errors (**rectification**), request **erasure** (right to be forgotten), restrict processing, move data (**portability**) and object to processing. Safeguards also apply to certain fully automated decisions.

**Exam cue.** A legal duty to retain payroll records can override a request to erase those records.

### Intellectual property (IP) and licensing

| Concept | What to remember | Example in a video app |
|---|---|---|
| [Patent](https://www.wipo.int/en/web/patents/faq_patents) | **Invention.** The owner discloses it and can exclude others from using it for a limited time. | A new video compression technique, if patentable. |
| [Trademark](https://www.uspto.gov/trademarks/basics/what-trademark) | **Brand.** Identifies the source of goods or services. | The app’s distinctive name, logo or slogan. |
| [Copyright](https://www.copyright.gov/register/tx-programs.html) | **Original expression.** Protects how an author expresses an idea. | Source code, tutorials and blog articles. |
| [Trade secret](https://www.wipo.int/en/web/trade-secrets/tradesecrets_faqs) | **Confidential know-how.** Secrecy gives it value. The owner takes reasonable steps to keep it secret. | A recommendation formula that only authorized staff can access. |
| [License](https://www.wipo.int/en/web/business/assignment-licensing) | **Permission.** The owner sets terms of use and retains ownership. | A customer may install the app on five devices. |

**Exam cue.** A competitor writes its own code for the same compression method. **Copyright** protects the original code. A valid **patent** on the method could still apply. [Patent eligibility](https://www.wipo.int/web-publications/wipo-guide-to-trade-secrets-and-innovation/en/part-vii-trade-secrets-and-digital-objects.html) depends on the invention and jurisdiction.

#### International roles

- **[World Intellectual Property Organization (WIPO)](https://www.wipo.int/en/web/respect-for-ip/member-states-assistance)** — Provides technical assistance and training on IP protection.
- **[World Trade Organization (WTO)](https://www.wto.org/english/tratop_e/TRIPs_e/intel2_e.htm)** — Its Agreement on Trade-Related Aspects of Intellectual Property Rights (TRIPS) sets minimum protection standards. The WTO handles disputes between member governments over those obligations.

### Export and import controls (EX/IM)

**Before a transfer**, classify the item, check the destination, end user and intended use, and obtain any licenses required by the exporting and importing countries. Restrict access to approved recipients.

**[Wassenaar Arrangement](https://www.wassenaar.org/about-us/)** — 42 countries coordinate export controls on conventional arms and **dual-use** goods and technologies (civilian and military uses). One goal is to prevent terrorists from acquiring them. Each country makes licensing decisions under its own laws.

| [Wassenaar category](https://www.wassenaar.org/control-lists/) | What to remember |
|---|---|
| **5, Part 1** | **Telecommunications** equipment and technology. |
| **5, Part 2** | **Information security**, including certain encryption products. |
| **4** | **Computers**, including certain systems designed to deliver intrusion software. |

### Transborder data flow

- **[Cross-border transfer](https://www.edpb.europa.eu/sme/be-compliant/international-data-transfers_en)** — Identify where data goes and who can access it. Check each relevant jurisdiction’s transfer rules.
- **[Data localization](https://www.oecd.org/en/publications/economic-implications-of-data-regulation_aa285504-en/full-report/component-5.html)** — A rule may require local storage, local processing or both.

**Exam cue.** A German employer stores payroll records in Germany. Giving a vendor in India remote access can still count as an **international transfer**, even without a download.

### Cybercrime and threat actors

- **Attacker** — Seeks unauthorized access, disruption or destruction. A **hacker** can also perform authorized security testing.
- **Script kiddie** — Relies on ready-made tools with little understanding of how they work.
- **State actor** — Acts on behalf of a government.
- **Hacktivist** — Uses hacking to promote a political, ideological or religious cause.

A **passive attack** gathers information without interfering, as in eavesdropping. An **active attack** tries to change data or disrupt operations.

| Attack | What happens | Security impact |
|---|---|---|
| [Distributed Denial of Service (DDoS)](https://www.cyber.gc.ca/en/guidance/security-considerations-edge-devices-itsm80101) | Many devices, often compromised **bots** or **zombies**, overwhelm a service. | **Availability** |
| [Domain Name System (DNS) cache poisoning](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-81r3.pdf#page=37) | A false record points a legitimate name to the wrong Internet Protocol (IP) address. | **Integrity** of the record. Access may also fail. |
| [Website defacement](https://attack.mitre.org/techniques/T1491/002/) | Someone changes a site without permission, often to display a protest message. | **Integrity** |
| [Doxxing](https://www.cisa.gov/sites/default/files/2024-06/personal-security-considerations-action-guide-critical-infrastructure-workers_06-07-2024_508.pdf#page=7) | Someone publicly exposes private information without consent. | **Confidentiality** |

**Intentional disruption** limits access to a service. **Intentional destruction** can be physical (terrorists destroy a data center) or digital (an insider wipes records without permission). Approved **[media sanitization](https://csrc.nist.gov/pubs/sp/800/88/r2/final)** protects confidentiality.

**Exam cue.** A group replaces a homepage with a political slogan. The motive is **hacktivism**, the method is **defacement** and the affected property is **integrity**.

## 1.8 Personnel security policies

*Jason Dion · Section 2 · Lecture 12*

- **Gift policy** — Limits what employees may give or accept as gifts to prevent conflicts of interest.

## 1.9 Risk management concepts

*Jason Dion · Section 4*

### Risk formula

Dion’s shorthand is **Risk = Threat × Vulnerability**. Use it to identify how harm could occur.

| Concept | What to ask | Payroll example |
|---|---|---|
| [Threat](https://csrc.nist.gov/glossary/term/threat) | What could harm people or assets? | A power outage. |
| [Vulnerability](https://csrc.nist.gov/glossary/term/vulnerability) | What weakness makes harm possible? | The payroll server has no backup power. |
| [Risk](https://csrc.nist.gov/glossary/term/risk) | What loss could result? | An outage could delay salary payments. |

**Exam cue.** To assess the risk level, consider **likelihood** (how likely a delay is) and **impact** (how much harm it would cause).

### Risk responses

- **Mitigation** — Reduce likelihood or impact to an acceptable level. Backup power reduces the chance of a payroll delay.
- **Transfer (Dion’s “risk assignment”)** — Insurance shifts covered financial losses to the insurer. The organization remains accountable for payroll.
- **Deterrence** — Reduce the likelihood of an attempt by discouraging it, for example with a warning sign.

### Risk monitoring and continuous improvement

- **Monitor** — Test controls and compare [residual risk](https://csrc.nist.gov/glossary/term/residual_risk) (what remains after controls) with the organization’s risk tolerance.
- **Improve** — Reassess after business or technology changes. If a control underperforms, compare its cost with the risk reduction, adjust the response and test again.

### Information Security Continuous Monitoring (ISCM)

Track assets, threats, vulnerabilities and control effectiveness to guide risk decisions. **Continuous** means checking often enough to act in time. Some controls need real-time alerts, while others allow scheduled checks.

#### Monitoring strategy

| Element | Question | Example for critical patches |
|---|---|---|
| **Scope** | What do we check? | All 50 internet-facing web servers. |
| **Method** | How do we check? | Compare installed patches with required patches and their deadlines. |
| **Frequency** | How often do we check? | Daily and after major changes. |
| **Metric** | What result do we track? | Percentage of servers with no overdue critical patches. |

#### Six-step monitoring cycle

1. **Define** a strategy based on risk tolerance, asset criticality and business impact.
2. **Establish** the scope, methods, frequencies, metrics and targets.
3. **Implement** the checks and collect evidence.
4. **Analyze and report** findings to senior management. If 47 of 50 servers meet the deadline, compliance is **94%** against an example target of **100%**.
5. **Respond** by installing the overdue patches on the three affected servers and verifying the fixes.
6. **Review and update** the strategy as risks and business needs change, then repeat the cycle.

#### Continuous monitoring references

- [National Institute of Standards and Technology (NIST) Special Publication (SP) 800-137](https://csrc.nist.gov/pubs/sp/800/137/final) explains how to build and run a **continuous monitoring program**.
- [ISO/IEC 27004](https://www.iso.org/standard/64120.html) from the International Organization for Standardization (ISO) and the International Electrotechnical Commission (IEC) covers **monitoring, measurement, analysis and evaluation** of security performance and the effectiveness of an Information Security Management System (ISMS).

### Risk maturity and heat maps

A [Risk Maturity Model (RMM)](https://www.rims.org/resources-and-tools/tools/risk-maturity-model) assesses how well an organization manages risk. A **heat map** uses color to display results.

| Chart | What to read |
|---|---|
| Dion’s maturity heat map | Horizontal axis = **proactivity**, vertical axis = **effectiveness**, color = **average coverage score**. |
| Typical risk heat map | **Likelihood** and **impact** determine the risk rating shown by color. |

### Defense in depth and security controls

[Defense in depth](https://csrc.nist.gov/glossary/term/defense_in_depth) layers physical, technical and administrative controls around an asset. If someone gets past the server room door, access controls still restrict what they can do on the server.

| Category (how it works) | Function (what it does) | Web server example |
|---|---|---|
| Physical | Deterrent | A restricted-area sign discourages entry. |
| Physical | Detective | A data center alarm signals unauthorized entry. |
| Physical | Corrective | A guard removes an intruder and secures the door. |
| Technical (logical) | Deterrent | A login banner warns against unauthorized use. |
| Technical (logical) | Preventive | Identity and Access Management (IAM) blocks unauthorized access. |
| Technical (logical) | [Compensating](https://csrc.nist.gov/glossary/term/compensating_security_control) | A gateway enforces Multi-Factor Authentication (MFA) on every login to a legacy application that lacks it. |
| Administrative | Detective | An auditor reviews access logs for violations. |
| Administrative | Preventive | A configuration standard requires teams to disable unused services. |
| Administrative | Corrective | A manager reprimands an employee after a policy violation. |

**Exam cue.** Classify the action in the question. A visible guard **deters**. A guard who spots an intruder **detects**. Multi-Factor Authentication (MFA) is usually **preventive**. It also **compensates** when it provides comparable protection in place of a required control that cannot be implemented.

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

### Social engineering methods

| Method | What to look for |
|---|---|
| **Pretexting** | A **made-up story** to gain trust or create guilt. |
| **Quid pro quo** | An **exchange**. Someone offers help or a reward in return for sensitive information or access. |
| **Spam over Internet Telephony (SPIT)** | Unsolicited **internet calls**, often prerecorded. |
| **Spam over Instant Messaging (SPIM)** | Unsolicited **chat messages**, often with a link. |

**Exam cue.** A fake bank alert sent to thousands of chat users combines **pretexting** (the story) and **SPIM** (the channel).
