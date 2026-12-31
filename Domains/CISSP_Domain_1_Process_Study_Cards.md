# CISSP Domain 1 — Process & Framework Study Cards

Use with the [Domain 1 notes](CISSP_Domain_1_Security_and_Risk_Management.md). Recall each source, purpose and sequence. Based on Dion's exam cues and the [ISC2 exam outline](https://www.isc2.org/certifications/cissp/cissp-certification-exam-outline).

**Source / framework** = issuer, standard or methodology, not necessarily a regulator. **Ordered** = recall sequence; **recognize** = understand each item's unique purpose. The official outline specifies topics, not a guaranteed memorization list. Only sequences, framework comparisons and high-yield recall lists.

## 1. Ordered processes — high-priority recall

### Risk management and assessment (1.9)

| Description | Source / framework | Purpose | Steps in order — unique purpose |
|---|---|---|---|
| **Risk management** | National Institute of Standards and Technology (NIST) [SP 800-39](https://csrc.nist.gov/pubs/sp/800/39/final) | Manage risk within tolerance. | **1. Frame** — strategy, context and tolerance.<br>**2. Assess** — identify risks; estimate likelihood and impact.<br>**3. Respond** — choose treatment.<br>**4. Monitor** — check effectiveness and changes.<br>**FARM**; Frame guides the whole cycle. |
| **Risk assessment** | NIST [SP 800-30 Rev. 1](https://csrc.nist.gov/pubs/sp/800/30/r1/final) | Support informed management decisions. | **1. Prepare** — purpose, scope, approach.<br>**2. Conduct** — identify and evaluate risks.<br>**3. Communicate and share results** — report to decision-makers.<br>**4. Maintain** — update the assessment as risk changes. |
| **Conduct a risk assessment** (step 2 above) | NIST SP 800-30 | Determine the level of each risk. | Threat source → threat event → vulnerabilities and predisposing conditions → likelihood → impact → risk. |
| **Information Security Continuous Monitoring (ISCM)** | NIST [SP 800-137](https://csrc.nist.gov/pubs/sp/800/137/final) | Monitor risk and all controls, not just logs. | **1. Define** — strategy based on tolerance.<br>**2. Establish** — scope, method, frequency, metric.<br>**3. Implement** — collect evidence.<br>**4. Analyze and report** — evaluate and communicate.<br>**5. Respond** — act on authorized decisions.<br>**6. Review and update** — improve the program. |
| **Security and privacy control assessment** | NIST [SP 800-53A Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final) | Verify control implementation, effectiveness and compliance. | **1. Prepare** — objectives and scope.<br>**2. Develop assessment plan** — approved plan and test criteria.<br>**3. Conduct** — assess controls and record findings.<br>**4. Analyze results** — evaluate findings and recommend remediation.<br>**PDCA** (Dion: Privacy Drives Continuous Assessment), not Plan–Do–Check–Act. |
| **Risk Management Framework (RMF)** | NIST [SP 800-37 Rev. 2](https://csrc.nist.gov/pubs/sp/800/37/r2/final) | Manage security/privacy risk across the system life cycle. | **1. Prepare** — strategy, responsibilities and common controls.<br>**2. Categorize** — Confidentiality, Integrity and Availability (CIA) impact.<br>**3. Select** — choose and tailor controls.<br>**4. Implement** — deploy and document.<br>**5. Assess** — verify implementation and effectiveness.<br>**6. Authorize** — Authorizing Official (AO) decides on residual risk and operation.<br>**7. Monitor** — track changes and control effectiveness. |

**Exam distinction:** 800-30 assesses **risk**; 800-53A assesses **controls**. RMF authorization is a management decision, not an assessor's decision.

### Business continuity (1.7)

| Description | Source / framework | Purpose | Steps in order — unique purpose |
|---|---|---|---|
| **Information system contingency planning** | NIST [SP 800-34 Rev. 1](https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final) | Restore systems after disruption. | **1. Develop policy statement** — management support, scope and authority.<br>**2. Conduct BIA** — determine recovery priorities and targets.<br>**3. Identify preventive controls** — reduce outage likelihood or impact.<br>**4. Create contingency strategies** — choose recovery methods.<br>**5. Develop contingency plan** — who acts, when and how.<br>**6. Test, train and exercise (TT&E)** — validate and rehearse.<br>**7. Maintain plan** — update when conditions change. |
| **System-level Business Impact Analysis (BIA)** | NIST SP 800-34 (step 2 above) | Determine recovery dependencies and priorities. | **1. Determine business processes and recovery criticality.**<br>**2. Identify resources and dependencies.**<br>**3. Prioritize system recovery.** |

**Exam distinction:** BIA determines **what and how quickly** to recover; contingency strategy selects the recovery **method**; the plan specifies **who, when and how**. ISO 22301 = Business Continuity Management System (BCMS) requirements; ISO/TS 22317 = BIA guidance.

### Threat modeling (1.10) and security architecture (1.9)

| Description | Source / framework | Purpose | Steps in order — unique purpose |
|---|---|---|---|
| **Data-centric threat modeling** | NIST draft [SP 800-154](https://csrc.nist.gov/pubs/sp/800/154/ipd) | Model threats to specific data and control gaps. | **1. Identify and characterize system and data** — scope and data flows.<br>**2. Select attack vectors** — plausible ways data could be compromised.<br>**3. Characterize security controls** — map safeguards to vectors.<br>**4. Analyze the model** — identify gaps and remaining risk. |
| **Process for Attack Simulation and Threat Analysis (PASTA)** | [PASTA methodology](https://versprite.com/resources/blog/what-is-pasta-threat-modeling/) | Link business objectives, threats and impact. | **1. Define objectives** — business goals.<br>**2. Define technical scope** — systems and boundaries.<br>**3. Application decomposition** — data flows and trust boundaries.<br>**4. Threat analysis** — identify threats.<br>**5. Vulnerability and weakness analysis** — identify weaknesses.<br>**6. Attack modeling and simulation** — validate plausible scenarios.<br>**7. Risk analysis and management** — prioritize treatment by business impact. |
| **Operationally Critical Threat, Asset, and Vulnerability Evaluation (OCTAVE) Allegro** | [Carnegie Mellon Software Engineering Institute (SEI)](https://www.sei.cmu.edu/library/introducing-octave-allegro-improving-the-information-security-risk-assessment-process/) | Assess risk to information assets and their containers. | **Phase 1 — Establish drivers:** 1. Set risk measurement criteria.<br>**Phase 2 — Profile assets:** 2. Profile information assets; 3. Identify asset containers.<br>**Phase 3 — Identify threats:** 4. Identify areas of concern; 5. Develop threat scenarios.<br>**Phase 4 — Identify and mitigate risks:** 6. Identify risks; 7. Analyze risks; 8. Select mitigation approach. |
| **Security architecture life cycle** (1.9) | [Sherwood Applied Business Security Architecture (SABSA)](https://sabsa.org/sabsa-executive-summary/) | Trace security design to business needs. | **1. Strategy & Planning** — business requirements.<br>**2. Design** — security architecture.<br>**3. Implement** — build and deploy.<br>**4. Manage & Measure** — operate, evaluate and feed back into planning. |

**Exam distinction:** Data-centric (NIST) vs business-driven attack simulation (PASTA) vs asset risk (OCTAVE). SABSA traces architecture back to business objectives; it is not an attack-simulation method.

## 2. Conceptual flows — understand, not rote memorization

These are short study summaries or recurring activities, not all formally numbered steps in a standard.

| Description | Source / framework | Purpose | Logical flow |
|---|---|---|---|
| **Top-down security governance** (1.3) | Organizational governance; senior management | Align security with organizational goals. | Senior management directs and approves policy → middle management translates it into standards and procedures → personnel implement. |
| **Security planning** (1.3) | Organizational governance | Break long-term strategy into achievable work. | **Strategic** (3–5 years) → **Tactical** (~1 year) → **Operational** (1–3 months). Timeframes are Dion's examples. |
| **Due care and due diligence** (1.3) | Governance and professional responsibility | Act responsibly and keep safeguards effective. | Identify obligations → research and assess (due diligence) → implement reasonable safeguards (due care) → review and improve (due diligence). |
| **Compliance management** (1.4) | Applicable laws, regulations, contracts and standards | Meet and demonstrate applicable requirements. | Identify obligations → apply safeguards → demonstrate compliance → monitor. |
| **Export/import controls** (1.4) | Applicable national authorities; [Wassenaar Arrangement](https://www.wassenaar.org/control-lists/) informs national dual-use export controls | Prevent unauthorized controlled transfers. | Identify item, end user, destination and use → obtain approvals/licenses if necessary → apply administrative, technical and physical safeguards. |
| **PCI DSS ongoing compliance — ARRM** (1.4) | [Payment Card Industry Data Security Standard (PCI DSS)](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council (PCI SSC) | Maintain payment security. | **Assess** — confirm scope and gaps → **Remediate** — fix and retest → **Report** — document compliance honestly → **Monitor and maintain** — keep controls effective. |
| **PCI DSS assessment workflow** (1.4) | PCI SSC; applicable payment brand/acquirer | Validate and report compliance. | Confirm scope → assess requirements → complete Report on Compliance (ROC) or Self-Assessment Questionnaire (SAQ) → submit documentation → address remaining findings. |
| **Investigation evidence handling** (1.5) | NIST [SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final); applicable legal procedures | Preserve reliable evidence. | Preserve and collect → verify copies → explain findings. Document chain of custody throughout (conceptual flow). |
| **Security documentation life cycle** (1.6) | Organizational policy and governance | Keep requirements effective. | Develop → implement → verify → review and maintain. |
| **Waivers and exceptions** (1.6) | Organizational governance and authorized risk owner | Control approved exceptions. | Document requirement, rationale, risk and compensating safeguards → authorized approval → record scope, expiry and review. Cannot override legal obligations. |
| **Organization-wide BIA** (1.7) | [ISO/TS 22317](https://www.iso.org/standard/79000.html) — International Organization for Standardization (ISO) | Set business recovery priorities. | Scope and assess → prioritize and map dependencies → set recovery objectives → obtain executive approval. Concise course flow, not official numbered steps. |
| **Candidate screening and hiring** (1.8) | Organizational personnel policy; applicable employment/privacy law | Verify candidate suitability. | Define job criteria → screen and interview → perform lawful, role-appropriate background checks. |
| **Personnel security life cycle** (1.8) | Organizational personnel security policy | Manage access throughout employment. | Onboard (approve access) → transfer (adjust access) → terminate (revoke promptly, retrieve assets, rotate shared credentials, remind of obligations). |
| **Privacy assessment** (1.9) | Organizational privacy requirements; NIST [SP 800-122](https://csrc.nist.gov/pubs/sp/800/122/final) (PII guidance), SP 800-53A (control assessment) | Identify privacy risks and verify safeguards. | **Privacy Threshold Analysis (PTA)** — screen for Personally Identifiable Information (PII) and decide if a PIA is needed → **Privacy Impact Assessment (PIA)** — assess harm if required → implement controls → **Privacy Control Assessment (PCA)** — verify effectiveness → remediate, retest, monitor. |
| **Enterprise risk management process** (1.9) | [ISO 31000:2018](https://www.iso.org/standard/31000) | Manage any type of risk to create and protect value. | Scope, context and criteria → identify → analyze → evaluate → treat. Communication, monitoring, review and reporting throughout. |
| **Supplier risk management** (1.11) | NIST [SP 800-161 Rev. 1](https://csrc.nist.gov/pubs/sp/800/161/r1/upd1/final) — Supply Chain Risk Management (SCRM) guidance | Manage third-party risk. | Set minimum requirements → contract/service levels → verify and reassess suppliers. |
| **Security awareness program** (1.12) | Organizational policy; ISC2 objective 1.12 | Build secure behavior. | Set objectives → train → measure effectiveness → review/update content (conceptual loop). |

## 3. Framework components, principles and layers — recognize, not workflow

### Ethics, governance and security documentation (1.1, 1.3–1.6)

| Description | Source / framework | Purpose | Components to recognize |
|---|---|---|---|
| **Four ethical canons** (1.1) | ISC2 Code of Ethics | Guide professional conduct (recall order). | **PAPA:** 1. Protect society and public trust; 2. Act honorably and legally; 3. Provide diligent, competent service to principals; 4. Advance and protect the profession. |
| **IT governance** | ISACA (formerly Information Systems Audit and Control Association) — [COBIT](https://www.isaca.org/resources/cobit) (Control Objectives for Information and Related Technology) | Align IT with business needs. | Governance: **Evaluate, Direct, Monitor (EDM)**.<br>Management: plan, build, run and monitor. Governance directs; management executes. |
| **COBIT 5 principles** | ISACA — COBIT 5 (Dion's edition) | Recognize enterprise IT governance principles. | **1. Meet stakeholder needs** — deliver value;<br>**2. Cover enterprise end to end** — organization-wide scope;<br>**3. Apply a single integrated framework** — align standards;<br>**4. Enable a holistic approach** — combine people, process and technology;<br>**5. Separate governance from management** — direction vs execution.<br>COBIT 2019 has different principle sets; not process steps. |
| **Internal control** | [COSO Internal Control—Integrated Framework](https://www.coso.org/internal-control), Committee of Sponsoring Organizations of the Treadway Commission | Effective internal control, including Sarbanes–Oxley Act (SOX) Section 404 financial reporting. | **Control environment** — tone and responsibility;<br>**Risk assessment** — identify what could go wrong;<br>**Control activities** — safeguards;<br>**Information and communication** — share necessary information;<br>**Monitoring activities** — verify controls stay effective. |
| **Banking risk and capital** | Basel II — Basel Committee on Banking Supervision (BCBS) | Link bank capital to credit, market and operational risk. | **1. Minimum capital** — Maintain; **2. Supervisory review** — Verify; **3. Market discipline** — Disclose (pillars, not steps). |
| **Security documentation hierarchy** (1.6) | Senior management and organizational governance | Translate business needs into requirements. | **Policy** — mandatory direction/why; **Standard** — mandatory what; **Baseline** — minimum approved configuration; **Procedure** — how; **Guideline** — recommended rather than mandatory. |
| **Security policy types** (1.6) | Organizational governance | Match policy scope to the issue. | **Organizational** — enterprise-wide; **Issue-specific** — a particular topic or function; **System-specific** — system requirements and rules. |
| **Wassenaar — Category 5** (1.4) | Participating governments; national export controls | Recognize technology export categories emphasized by Dion. | **Part 1** — telecommunications; **Part 2** — information security, including controlled cryptography. No need to recall other categories. |
| **Federal Risk and Authorization Management Program (FedRAMP)** (1.3) | [U.S. Federal Government](https://www.fedramp.gov/2026/agencies/use/) — additional official-outline framework | Reusable security assessment and monitoring for federal cloud services. | Cloud service certification supplies evidence; agencies authorize their systems. Recognize purpose only. |

### Payment Card Industry Data Security Standard (PCI DSS) (1.4)

**Source:** PCI Security Standards Council (PCI SSC). **Purpose:** Protect payment account data. Recognize the six goals and 12 high-level requirements; do not memorize sub-requirements.

| Goal | Requirement / unique purpose |
|---|---|
| **Secure networks and systems** | **1** — network security controls; **2** — secure configurations. |
| **Protect account data** | **3** — stored account data; **4** — strong cryptography for cardholder data on open/public networks. |
| **Manage vulnerabilities** | **5** — malware protection; **6** — secure systems and software. |
| **Control access** | **7** — need-to-know access; **8** — identification and authentication; **9** — physical access restriction. |
| **Monitor and test** | **10** — logs and monitoring; **11** — regularly test security. |
| **Maintain security policy** | **12** — organization-wide information security policy and programs. |

| Description | Source / framework | Purpose | Key distinctions |
|---|---|---|---|
| **Account data** | PCI DSS | Identify scope and prevent prohibited storage. | **Cardholder Data (CHD)** — includes Primary Account Number (PAN); protect stored data. **Sensitive Authentication Data (SAD)** — security code, full track data, Personal Identification Number (PIN)/PIN block; generally no storage after authorization, even encrypted. |
| **Compliance reporting** | PCI DSS and payment brands | Use the required validation method. | **ROC** — detailed Report on Compliance; **SAQ** — Self-Assessment Questionnaire where eligible. **Qualified Security Assessor (QSA)** — qualified PCI assessor. |
| **Merchant levels** | Dion’s course / Mastercard example; brand-specific rules apply | Recognize which validation is normally required. | **1:** over 6 million transactions — ROC;<br>**2:** over 1 million through 6 million — generally SAQ;<br>**3:** over 20,000 through 1 million e-commerce transactions — generally SAQ;<br>**4:** remaining merchants — generally SAQ.<br>Apply brand/acquirer rules; validation obligations and assessor requirements vary. |

### Risk and security frameworks (1.9)

| Description | Source / framework | Purpose | Components to recognize |
|---|---|---|---|
| **Cybersecurity Framework (CSF) 2.0** | NIST [CSF 2.0](https://doi.org/10.6028/NIST.CSWP.29) | Define cybersecurity outcomes. | **Govern** — strategy and oversight;<br>**Identify** — assets and risks;<br>**Protect** — safeguards;<br>**Detect** — discover events;<br>**Respond** — manage incidents;<br>**Recover** — restore services.<br>CSF 1.1 (Dion) has five functions, without separate Govern. The functions operate together. |
| **CSF structure and tiers** | NIST CSF 2.0 | Describe outcomes, rigor and gaps. | **Core** — outcomes; **Tiers** — rigor; **Profiles** — current and target outcomes.<br>**1 Partial** — ad hoc; **2 Risk Informed** — approved but inconsistent; **3 Repeatable** — consistent organization-wide; **4 Adaptive** — improve from lessons and threats. Not mandatory maturity stages. |
| **Information Security Management System (ISMS)** | [ISO/IEC 27001:2022](https://www.iso.org/standard/27001) (ISO / International Electrotechnical Commission) | Certifiable ISMS requirements. | Clauses **4 Context** — scope; **5 Leadership** — management commitment; **6 Planning** — risk assessment/treatment; **7 Support** — resources; **8 Operation** — operate controls; **9 Performance evaluation** — measure and audit; **10 Improvement** — correct and improve.<br>Know the flow and purpose, not detailed clause numbers. |
| **Information security controls** | [ISO/IEC 27002:2022](https://www.iso.org/standard/75652.html) | Control selection and implementation guidance. | Four themes: **Organizational, People, Physical, Technological**. Guidance, not ISMS certification. |
| **Control catalog, baselines and assessment** | NIST SP 800-53 series | Distinguish selecting, tailoring and evaluating controls. | [**800-53**](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — catalog of controls; [**800-53B**](https://csrc.nist.gov/pubs/sp/800/53/b/final) — baselines; **800-53A** — assessment procedures. |
| **Information security performance measurement** | [ISO/IEC 27004](https://www.iso.org/standard/64120.html) | Evaluate ISMS performance. | Monitoring, measurement, analysis and evaluation; recognize purpose only. |
| **Risk management principles** | ISO 31000:2018 | Create and protect value. | **Integrated** — embed in business;<br>**Structured and comprehensive** — systematic;<br>**Customized** — fit organization;<br>**Inclusive** — involve stakeholders;<br>**Dynamic** — adapt;<br>**Best available information** — use evidence;<br>**Human and cultural factors** — account for behavior;<br>**Continual improvement** — learn and improve. |
| **Enterprise Risk Management (ERM)** | [COSO ERM](https://www.coso.org/enterprise-risk-management) | Integrate risk with strategy and performance. | **Governance and culture** — oversight and conduct;<br>**Strategy and objective-setting** — align goals and appetite;<br>**Performance** — assess, prioritize and respond to risks;<br>**Review and revision** — evaluate and adjust;<br>**Information, communication and reporting** — share risk information. |
| **Security architecture layers** | SABSA | Trace business needs into design. | **Contextual** — Business: business needs and risks.<br>**Conceptual** — Architect: security objectives and principles.<br>**Logical** — Designer: technology-independent design.<br>**Physical** — Builder: architecture and technology.<br>**Component** — Tradesman: products and configuration.<br>**Service Management** — Manager: operate and improve.<br>Matrix questions: What, Why, How, Who, Where, When. Learn layers and viewpoints; they are not the four life-cycle steps. |

### Risk decisions, control selection and assessment (1.9)

| Description | Source / framework | Purpose | Key categories (not steps) |
|---|---|---|---|
| **Risk responses** | NIST SP 800-39; course terminology | Decide how to handle risk. | **Mitigate** — reduce risk through controls; **Transfer/share** — shift/share consequences (e.g., insurance); **Avoid** — eliminate risky activity; **Accept** — knowingly retain risk; **Deter** — discourage undesirable actions (a mitigation technique). Authorized management accepts residual risk. |
| **Risk analysis methods** | CISSP risk management concepts | Choose an estimation method. | **Qualitative** — descriptive rankings; **Quantitative** — financial/frequency estimates; **Hybrid** — combine. **Delphi technique** — anonymous expert estimates in repeated rounds to reduce bias. |
| **Quantitative risk calculations** | CISSP risk management concepts | Compare expected loss and safeguard benefit. | **Asset Value (AV)** × **Exposure Factor (EF)** = **Single Loss Expectancy (SLE)**; SLE × **Annualized Rate of Occurrence (ARO)** = **Annualized Loss Expectancy (ALE)**. Net annual benefit = ALE before − ALE after − annual safeguard cost. Threat × vulnerability is conceptual; evaluate likelihood and impact. |
| **Control categories** | CISSP control concepts | How controls work. | **Administrative** — policy/process; **Technical/logical** — system enforcement; **Physical** — protect physical access/assets. |
| **Control functions** | CISSP control concepts | What controls achieve. | **Directive** — guide behavior; **Deterrent** — discourage; **Preventive** — stop; **Detective** — discover; **Corrective** — fix; **Recovery** — restore; **Compensating** — alternative protection when a primary control is unavailable or insufficient. One control can serve multiple functions. |
| **Control assessment methods** | NIST SP 800-53A; PCI DSS | Obtain evidence. | **Examine** — inspect evidence; **Interview** — ask personnel; **Test (NIST)** — exercise controls; **Observe (PCI DSS)** — watch activities or conditions. |
| **Security vs privacy assessment** | NIST SP 800-53A | Decide which safeguards to assess. | **Security Control Assessment (SCA)** — verify security controls; **Privacy Control Assessment (PCA)** — verify privacy controls. For PTA and PIA see the privacy flow above. |
| **Monitoring strategy** | NIST SP 800-137 | Plan monitoring. | **Scope** — what; **Method** — how; **Frequency** — how often; **Metric** — measurement. |

### Business continuity, threat modeling and supply chain — key distinctions

| Description | Source / framework | Purpose | Key distinctions (not steps) |
|---|---|---|---|
| **Recovery targets** (1.7) | NIST SP 800-34 / BIA | Limit downtime and data loss. | **Recovery Point Objective (RPO)** — acceptable data loss (look backward); **Recovery Time Objective (RTO)** — target system restoration time (look forward); **Maximum Tolerable Downtime (MTD)** — maximum interruption the business can tolerate. |
| **Threat identification approaches** (1.10) | Threat modeling methodologies | Choose a starting point. | **Attacker-focused** — who and motivation; **Asset-focused** — what needs protection; **System-focused** — where system weaknesses exist. |
| **Alternative threat modeling methods** (1.10) | [Trike](https://trike.sourceforge.net/home.shtml); [Visual, Agile, and Simple Threat (VAST) modeling](https://sei.cmu.edu/blog/threat-modeling-12-available-methods/) | Recognize alternative methods. | **Trike** — risk-based; map who can do what to assets. **VAST** — scalable Agile threat modeling; separates application and operational models. |
| **Supplier assessment methods** (1.11) | NIST SP 800-161 / SCRM | Verify supplier controls. | **On-site assessment** — observe actual activities; **Documentation review** — examine records/policies; **Third-party audit** — independent evaluation. On-site tells where; third-party tells who. |
| **Supply chain standards** (1.11) | NIST [Interagency Report (IR) 7622](https://csrc.nist.gov/pubs/ir/7622/final); [CNSSD 505](https://archive.dni.gov/files/NCSC/documents/supplychain/CNSSD_505_Final2-891B85C3-.pdf); [ISO 28000](https://www.iso.org/standard/79612.html) | Match the source to the environment. | **NIST IR 7622** — federal information systems; **Committee on National Security Systems Directive (CNSSD) 505** — U.S. national security systems; **ISO 28000** — security management systems, including supply chains, across industries. |

**Revision rule:** Learn Section 1 sequences and ARRM; understand Section 2 flows and Section 3 distinctions. Detailed sub-requirements, templates, examples and full concept comparisons stay in the main notes.
