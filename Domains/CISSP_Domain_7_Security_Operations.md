# CISSP Domain 7 — Security Operations

## 7.1 Understand and comply with investigations

### Security investigations

*Jason Dion · Section 30 · Lecture 224*

An **investigation** collects and analyzes facts about an event to establish what happened and reach a conclusion supported by evidence.

The security professional usually **supports the investigation** rather than leading it, unless specifically assigned as an investigator. Collect relevant evidence (computer records, interviews, etc.), protect it from alteration and maintain an accurate **chain of custody** — a documented record of what was collected, how it was protected and who handled it throughout its lifecycle. This helps establish the reliability of evidence if testimony or legal proceedings follow.

#### Types of investigations

- **Administrative** — Investigates violations of internal organizational policies (e.g., unauthorized use of company resources). The organization determines the applicable procedures and evidentiary standard; there is no universal burden of proof for an internal administrative investigation.
- **Regulatory (compliance)** — Investigates possible violations of laws or regulations enforced by regulatory authorities. Determine why the organization failed to comply and how to correct the violation.
- **Criminal** — Investigates suspected violations of criminal law; normally involves law enforcement and may result in prosecution.
- **Civil** — Investigates private or noncriminal disputes, such as breach of a contract, service level agreement (SLA), mutual assistance agreement or user agreement.

#### Burden of proof

The **burden of proof** is the obligation to substantiate a claim or charge with sufficient evidence. The party making the allegation generally bears this burden; the accused does not have to prove innocence in a criminal trial.

- **Criminal:** Beyond a reasonable doubt — the prosecution must establish the defendant's guilt to this higher standard.
- **Civil:** Preponderance of the evidence — the plaintiff must generally show that the claim is more likely true than not (greater than 50% likelihood).
- **Administrative and regulatory:** The applicable organizational policy, law or proceeding determines the standard.

**Terminology:** A plaintiff (or claimant) brings a civil claim against a defendant (or respondent, depending on the proceeding). In a criminal case, the prosecution brings charges against the defendant.

**Exam focus:** Criminal = beyond reasonable doubt; civil = preponderance of evidence. Do not assume that an administrative investigation must meet either courtroom standard.

Reference: [U.S. Courts — Types of Juries](https://www.uscourts.gov/court-programs/jury-service/types-juries).

#### Investigative techniques

- **Interviewing** — Conversing with witnesses, employees, administrators or other relevant personnel to gather facts.
- **Interrogation** — Targeted questioning of a person suspected of committing a violation or crime. Commonly associated with law enforcement; use only within authorized procedures.
- **Surveillance** — Authorized observation or monitoring to obtain additional evidence, such as reviewing activity through Security Information and Event Management (SIEM) logs or closed-circuit television (CCTV), when appropriate.
- **Digital forensics** — Identifying, collecting, preserving and analyzing electronic data from systems such as servers, workstations and endpoints to support an investigation.

The choice of investigative technique depends on the event, available evidence, authorization and investigation objectives. Establish facts rather than assuming guilt.

#### Motive, opportunity and means

Investigators use these three factors to assess whether a suspect or explanation is plausible and to guide further investigation:

- **Motive** — Why would the person commit the offense? Investigate the possible identity and reason.
- **Opportunity** — Did the person have access or circumstances that made the offense possible? Consider when and where.
- **Means** — Did the person have the ability, knowledge, tools or techniques needed to commit the offense? Consider what was used and how.

**Modus operandi (MO)** means the method or pattern used to commit an offense (the *how*). Dion discusses motive, opportunity and means alongside MO to develop an investigative mindset and identify the underlying cause.

**Example:** An employee may have access to a system (opportunity) but lack the capability to perform a suspected unauthorized change (means). Investigate other explanations rather than treating access alone as proof of guilt.

**Remember:** Motive = why; opportunity = when/where or access; means = what/how. These factors help narrow the investigation but do not establish guilt by themselves.

## 7.15 Personnel safety and security

*Jason Dion · Section 2 · Lecture 13*

- **Duress** — Someone uses force or threats to make an employee act, such as opening a restricted door.
- **Duress codeword** — A prearranged word or phrase that signals danger without alerting the attacker.
