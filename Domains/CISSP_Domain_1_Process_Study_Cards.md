# CISSP Domain 1 — Process & Framework Study Cards

Companion to the Domain 1 Security and Risk Management notes. Use for repeated recall: cover the last column and recall the sequence or components from the purpose.

**Source / framework** identifies the publisher, standard, or methodology — not necessarily a legal regulator. **Ordered** means learn the flow; **recognize** means understand each item's unique purpose, without treating it as a sequence.

## 1. Ordered processes — high-priority recall

### Risk management and assessment (1.9)

| Description | Source / framework | Purpose | Steps in order — unique purpose |
|---|---|---|---|
| **Risk management** | National Institute of Standards and Technology (NIST) [SP 800-39](https://csrc.nist.gov/pubs/sp/800/39/final) | Manage organizational risk within tolerance. | **1. Frame** — strategy, context and tolerance.<br>**2. Assess** — identify risks; estimate likelihood and impact.<br>**3. Respond** — choose treatment.<br>**4. Monitor** — check effectiveness and changes.<br>**FARM**; Frame guides the whole cycle. |
| **Risk assessment** | NIST [SP 800-30 Rev. 1](https://csrc.nist.gov/pubs/sp/800/30/r1/final) | Give management evidence to make risk decisions. | **1. Prepare** — purpose, scope, approach.<br>**2. Conduct** — identify and evaluate risks.<br>**3. Communicate and share results** — report to decision-makers.<br>**4. Maintain** — update the assessment as risk changes. |
| **Conduct a risk assessment** (step 2 above) | NIST SP 800-30 | Determine the level of each risk. | Threat source → threat event → vulnerabilities and predisposing conditions → likelihood → impact → risk. |
| **Information Security Continuous Monitoring (ISCM)** | NIST [SP 800-137](https://csrc.nist.gov/pubs/sp/800/137/final) | Maintain awareness of risk and effectiveness of all controls, not just system logs. | **1. Define** — strategy based on tolerance.<br>**2. Establish** — scope, method, frequency, metric.<br>**3. Implement** — collect evidence.<br>**4. Analyze and report** — evaluate and communicate.<br>**5. Respond** — act on authorized decisions.<br>**6. Review and update** — improve the program. |
| **Security and privacy control assessment** | NIST [SP 800-53A Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final) | Verify controls are correctly implemented, effective and meet requirements. | **1. Prepare** — objectives and scope.<br>**2. Develop assessment plan** — approved plan and test criteria.<br>**3. Conduct** — assess controls and record findings.<br>**4. Analyze results** — evaluate findings and recommend remediation.<br>**PDCA** (Dion: Privacy Drives Continuous Assessment), not Plan–Do–Check–Act. |
| **Risk Management Framework (RMF)** | NIST [SP 800-37 Rev. 2](https://csrc.nist.gov/pubs/sp/800/37/r2/final) | Integrate security and privacy throughout the system life cycle; authorize operation based on risk. | **1. Prepare** — strategy, responsibilities and common controls.<br>**2. Categorize** — CIA impact level.<br>**3. Select** — choose and tailor controls.<br>**4. Implement** — deploy and document.<br>**5. Assess** — verify implementation and effectiveness.<br>**6. Authorize** — Authorizing Official (AO) decides on residual risk and operation.<br>**7. Monitor** — track changes and control effectiveness. |

**Exam distinction:** 800-39 assesses **risk**; 800-30 tells you how to assess risk; 800-53A assesses **controls**; 800-37 manages the entire system authorization life cycle; 800-137 continuously monitors control effectiveness.

### Business continuity (1.7)

| Description | Source / framework | Purpose | Steps in order — unique purpose |
|---|---|---|---|
| **Information system contingency planning** | NIST [SP 800-34 Rev. 1](https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final) | Prepare to restore information systems after disruption. | **1. Develop policy statement** — management support, scope and authority.<br>**2. Conduct BIA** — determine recovery priorities and targets.<br>**3. Identify preventive controls** — reduce outage likelihood or impact.<br>**4. Create contingency strategies** — choose recovery methods.<br>**5. Develop contingency plan** — who acts, when and how.<br>**6. Test, train and exercise (TT&E)** — validate and rehearse.<br>**7. Maintain plan** — update when conditions change. |
| **System-level Business Impact Analysis (BIA)** | NIST SP 800-34 (step 2 above) | Identify critical system dependencies and recovery priorities. | **1. Determine business processes and recovery criticality.**<br>**2. Identify resources and dependencies.**<br>**3. Prioritize system recovery.** |

**Exam distinction:** BIA determines **what and how quickly** to recover; contingency strategy selects the recovery **method**; the plan specifies **who, when and how**. ISO 22301 defines Business Continuity Management System (BCMS) requirements; ISO/TS 22317 provides BIA guidance.

### Threat modeling (1.10)

| Description | Source / framework | Purpose | Steps in order — unique purpose |
|---|---|---|---|
| **Data-centric threat modeling** | NIST draft [SP 800-154](https://csrc.nist.gov/pubs/sp/800/154/ipd) | Follow sensitive data through a system; identify plausible attacks and protection gaps. | **1. Identify and characterize system and data** — scope and data flows.<br>**2. Select attack vectors** — plausible ways data could be compromised.<br>**3. Characterize security controls** — map safeguards to vectors.<br>**4. Analyze the model** — identify gaps and remaining risk. |
| **Process for Attack Simulation and Threat Analysis (PASTA)** | [PASTA methodology](https://versprite.com/resources/blog/what-is-pasta-threat-modeling/) | Connect business objectives to technical threats and business impact. | **1. Define objectives** — business goals.<br>**2. Define technical scope** — systems and boundaries.<br>**3. Application decomposition** — data flows and trust boundaries.<br>**4. Threat analysis** — identify threats.<br>**5. Vulnerability and weakness analysis** — identify weaknesses.<br>**6. Attack modeling and simulation** — validate plausible scenarios.<br>**7. Risk analysis and management** — prioritize treatment by business impact. |
| **Operationally Critical Threat, Asset, and Vulnerability Evaluation (OCTAVE) Allegro** | [Carnegie Mellon Software Engineering Institute (SEI)](https://www.sei.cmu.edu/library/introducing-octave-allegro-improving-the-information-security-risk-assessment-process/) | Assess risk to information assets and their containers. | **Phase 1 — Establish drivers:** 1. Set risk measurement criteria.<br>**Phase 2 — Profile assets:** 2. Profile information assets; 3. Identify asset containers.<br>**Phase 3 — Identify threats:** 4. Identify areas of concern; 5. Develop threat scenarios.<br>**Phase 4 — Identify and mitigate risks:** 6. Identify risks; 7. Analyze risks; 8. Select mitigation approach. |
| **Security architecture life cycle** (1.9) | [Sherwood Applied Business Security Architecture (SABSA)](https://sabsa.org/sabsa-executive-summary/) | Trace security requirements and technology choices back to business objectives. | **1. Strategy & Planning** — business requirements.<br>**2. Design** — security architecture.<br>**3. Implement** — build and deploy.<br>**4. Manage & Measure** — operate, evaluate and feed back into planning. |

**Exam distinction:** NIST 800-154 = **data-centric** (draft); PASTA = **business-driven attack simulation**; OCTAVE Allegro = **information assets and containers**; SABSA = **business-driven security architecture**, not an attack-simulation method.

## 2. Conceptual flows — understand, not rote memorization

These are short study summaries or recurring activities, not all formally numbered steps in a standard.

| Description | Source / framework | Purpose | Logical flow |
|---|---|---|---|
| **Top-down security governance** (1.3) | Organizational governance; senior management | Align security with organizational goals. | Senior management directs and approves policy → middle management translates it into standards and procedures → personnel implement. |
| **Security planning** (1.3) | Organizational governance | Break long-term strategy into achievable work. | **Strategic** (3–5 years) → **Tactical** (~1 year) → **Operational** (1–3 months). Timeframes are Dion's examples. |
| **Due care and due diligence** (1.3) | Governance and professional responsibility | Act responsibly and keep safeguards effective. | Identify obligations → research and assess (due diligence) → implement reasonable safeguards (due care) → review and improve (due diligence). |
| **Compliance management** (1.4) | Applicable laws, regulations, contracts and standards | Meet and demonstrate applicable requirements. | Identify obligations → apply safeguards → gather evidence and demonstrate compliance → monitor. |
| **Payment Card Industry Data Security Standard (PCI DSS) compliance** (1.4) | PCI Security Standards Council (PCI SSC) | Protect payment account data and maintain compliance. | Assess → remediate → report → monitor and maintain. |
| **Security documentation life cycle** (1.6) | Organizational policy and governance | Keep documents useful, applicable and enforced. | Develop → implement → verify → review and maintain. |
| **Waivers and exceptions** (1.6) | Organizational governance and authorized risk owner | Approve and track permitted deviations. | Document requirement, rationale, risk and compensating safeguards → authorized approval → record scope, expiry and review. Cannot override legal obligations. |
| **Organization-wide BIA** (1.7) | [ISO/TS 22317](https://www.iso.org/standard/79000.html) — International Organization for Standardization (ISO) | Determine critical activities, dependencies and acceptable disruption. | Scope and assess → prioritize and map dependencies → set recovery objectives → obtain executive approval. Concise course flow, not official numbered steps. |
| **Personnel security life cycle** (1.8) | Organizational personnel security policy | Manage access and obligations throughout employment. | Screen and hire → onboard → change access on transfer → offboard and revoke access. |
| **Privacy assessment** (1.9) | Organizational privacy requirements; NIST [SP 800-122](https://csrc.nist.gov/pubs/sp/800/122/final) (PII guidance), SP 800-53A (control assessment) | Identify privacy risks and verify safeguards. | **Privacy Threshold Analysis (PTA)** — is a PIA needed? → **Privacy Impact Assessment (PIA)** — assess harm if required → implement controls → **Privacy Control Assessment (PCA)** — verify effectiveness → remediate, retest, monitor. |
| **Enterprise risk management process** (1.9) | [ISO 31000:2018](https://www.iso.org/standard/31000) | Manage any type of risk to create and protect value. | Scope, context and criteria → identify → analyze → evaluate → treat. Communication, monitoring, review and reporting throughout. |
| **Supplier risk management** (1.11) | NIST [SP 800-161 Rev. 1](https://csrc.nist.gov/pubs/sp/800/161/r1/upd1/final) — supply chain risk management guidance | Reduce exposure to third parties across the acquisition life cycle. | Define minimum security requirements before purchase → specify contract and measurable service requirements → verify supplier compliance and reassess during service. |

## 3. Framework components, principles and layers — recognize, not workflow

### Governance and internal control (1.3–1.4)

| Description | Source / framework | Purpose | Components to recognize |
|---|---|---|---|
| **Four ethical canons** (1.1) | ISC2 Code of Ethics | Guide professional conduct; recall the canons in order. | **PAPA:** 1. Protect society and public trust; 2. Act honorably and legally; 3. Provide diligent, competent service to principals; 4. Advance and protect the profession. |
| **IT governance** | ISACA — [COBIT](https://www.isaca.org/resources/cobit) (Control Objectives for Information and Related Technology) | Align enterprise information and technology with stakeholder needs. | Governance: **Evaluate, Direct, Monitor (EDM)**.<br>Management: plan, build, run and monitor. Governance directs; management executes. |
| **Internal control** | [COSO Internal Control—Integrated Framework](https://www.coso.org/internal-control), Committee of Sponsoring Organizations of the Treadway Commission | Effective internal controls; supports financial reporting under Sarbanes–Oxley Act (SOX) Section 404. | **Control environment** — tone and responsibility;<br>**Risk assessment** — identify what could go wrong;<br>**Control activities** — safeguards;<br>**Information and communication** — share necessary information;<br>**Monitoring activities** — verify controls stay effective. |
| **Banking risk and capital** | Basel II — Basel Committee on Banking Supervision (BCBS) | Require banks to hold capital against credit, market and operational risk. | **1. Minimum capital** — maintain capital;<br>**2. Supervisory review** — regulators verify risk and capital;<br>**3. Market discipline** — disclose to promote transparency.<br>Memory aid: Maintain → Verify → Disclose (pillars, not steps). |

### Risk and security frameworks (1.9)

| Description | Source / framework | Purpose | Components to recognize |
|---|---|---|---|
| **Cybersecurity Framework (CSF) 2.0** | NIST [CSF 2.0](https://doi.org/10.6028/NIST.CSWP.29) | Define and communicate desired cybersecurity outcomes. | **Govern** — strategy and oversight;<br>**Identify** — assets and risks;<br>**Protect** — safeguards;<br>**Detect** — discover events;<br>**Respond** — manage incidents;<br>**Recover** — restore services.<br>CSF 1.1 (Dion) has five functions, without separate Govern. The functions operate together. |
| **CSF structure and tiers** | NIST CSF 2.0 | Describe outcomes, rigor and current-to-target gaps. | **Core** — outcomes; **Tiers** — rigor; **Profiles** — current and target outcomes.<br>Four tiers (in ascending order): **Partial → Risk Informed → Repeatable → Adaptive**. Not mandatory maturity stages. |
| **Information Security Management System (ISMS)** | [ISO/IEC 27001:2022](https://www.iso.org/standard/27001) (ISO / International Electrotechnical Commission) | Certifiable management-system requirements. | Clauses **4 Context** — scope; **5 Leadership** — management commitment; **6 Planning** — risk assessment/treatment; **7 Support** — resources; **8 Operation** — operate controls; **9 Performance evaluation** — measure and audit; **10 Improvement** — correct and improve.<br>Know the flow and purpose, not detailed clause numbers. |
| **Information security controls** | [ISO/IEC 27002:2022](https://www.iso.org/standard/75652.html) | Guidance to select and implement information security controls. | Four themes: **Organizational, People, Physical, Technological**. Not a certifiable ISMS or process sequence. |
| **Risk management principles** | ISO 31000:2018 | Create and protect value by managing risk. | **Integrated** — embed in business;<br>**Structured and comprehensive** — systematic;<br>**Customized** — fit organization;<br>**Inclusive** — involve stakeholders;<br>**Dynamic** — adapt;<br>**Best available information** — use evidence;<br>**Human and cultural factors** — account for behavior;<br>**Continual improvement** — learn and improve. |
| **Enterprise Risk Management (ERM)** | [COSO ERM](https://www.coso.org/enterprise-risk-management) | Integrate risk with business strategy and performance. | **Governance and culture** — oversight and conduct;<br>**Strategy and objective-setting** — align goals and appetite;<br>**Performance** — assess, prioritize and respond to risks;<br>**Review and revision** — evaluate and adjust;<br>**Information, communication and reporting** — share risk information. |
| **Security architecture layers** | SABSA | Trace business needs into implementation and operation. | **Contextual** — Business: business needs and risks.<br>**Conceptual** — Architect: security objectives and principles.<br>**Logical** — Designer: technology-independent design.<br>**Physical** — Builder: architecture and technology.<br>**Component** — Tradesman: products and configuration.<br>**Service Management** — Manager: operate and improve.<br>Matrix questions: What, Why, How, Who, Where, When. Learn layers and viewpoints; they are not the four life-cycle steps. |

### Control selection, assessment and responses (1.9)

| Description | Source / framework | Purpose | Key categories (not steps) |
|---|---|---|---|
| **Risk responses** | NIST SP 800-39; course terminology | Decide how to handle risk. | **Mitigate** — reduce risk through controls; **Transfer/share** — shift/share consequences (e.g., insurance); **Avoid** — eliminate risky activity; **Accept** — knowingly retain risk; **Deter** — discourage undesirable actions (a mitigation technique). Authorized management accepts residual risk. |
| **Control categories** | CISSP control concepts | Classify controls by how they work. | **Administrative** — policy/process; **Technical/logical** — system enforcement; **Physical** — protect physical access/assets. |
| **Control functions** | CISSP control concepts | Classify controls by what they achieve. | **Directive** — guide behavior; **Deterrent** — discourage; **Preventive** — stop; **Detective** — discover; **Corrective** — fix; **Recovery** — restore; **Compensating** — alternative protection when a primary control is unavailable or insufficient. One control can serve multiple functions. |
| **Control assessment methods** | NIST SP 800-53A; PCI DSS | Obtain evidence that safeguards work. | **Examine** — inspect evidence; **Interview** — ask personnel; **Test (NIST)** — exercise controls; **Observe (PCI DSS)** — watch activities or conditions. |
| **Monitoring strategy** | NIST SP 800-137 | Define measurable and risk-based monitoring. | **Scope** — what; **Method** — how; **Frequency** — how often; **Metric** — how success is measured. |

## 4. Quick source matching — avoid mixing up the standards

| Source | Recall |
|---|---|
| NIST SP 800-39 | Overall risk management — FARM. |
| NIST SP 800-30 | Risk assessment — prepare, conduct, communicate, maintain. |
| NIST SP 800-37 | RMF — seven steps through authorization and monitoring. |
| NIST SP 800-53 | Security and privacy controls catalog. |
| NIST SP 800-53A | Security and privacy control assessment — PDCA. |
| NIST SP 800-53B | Control baselines. |
| NIST SP 800-137 | Information security continuous monitoring — six steps. |
| NIST SP 800-34 | Information system contingency planning — seven steps; BIA within it. |
| NIST SP 800-154 (draft) | Data-centric threat modeling — four steps. |
| NIST SP 800-161 | Cybersecurity supply chain risk management. |
| ISO/IEC 27001 / 27002 | ISMS requirements / control guidance. |
| ISO/IEC 27004 | Information security monitoring, measurement, analysis and evaluation. |
| ISO 31000 | Risk management guidance across the enterprise. |
| ISO 22301 / ISO/TS 22317 | BCMS requirements / BIA guidance. |
| COBIT / COSO | Enterprise IT governance / internal control and enterprise risk management. |
| PASTA / OCTAVE Allegro / SABSA | Threat simulation / information asset risk assessment / business-driven security architecture. |

**Study priority:** Recall the exact sequences in Section 1, especially the NIST risk/assessment/monitoring processes. Understand the logical flows and unique purposes in Sections 2–3. These priorities reflect our course notes and are not a guarantee of specific CISSP exam questions.

