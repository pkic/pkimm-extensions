---
date: 2026-12-03T00:00:00Z
title: Definition
weight: 2
---

# (Q)TSP Profile Extension — definition

> This page is generated from the extension YAML. Do not edit by hand.

- **Extension id:** `etsi-tsp`
- **Version:** 0.1.0
- **Compatibility:** 2.0.0

## Relevance

Extension-specific maturity criteria attached to model categories.

### Cryptography (`cryptography`) — weight 37

| Level | Name | Description |
|---|---|---|
| 1 | Initial | - Cryptographic choices follow the catalogue named in the policy as checked at the last audit. - No inventory exists beyond the CP/CPS text. - Changes are made when an audit finding or a catalogue deadline forces them. |
| 2 | Foundational | - An inventory of algorithms, parameter sets and protocol versions exists for each trust service component, maintained by declaration. - Catalogue revisions and deprecation announcements are tracked by a named owner. - Artefacts already issued are listed by algorithm and remaining reliance period. |
| 3 | Advanced | - The inventory is checked against the deployed configuration between audits, and differences are recorded. - Retirement dates are planned ahead of catalogue deadlines and approved by management. - The continued verifiability of issued artefacts is part of lifecycle planning, with an owner and a plan per artefact class. |
| 4 | Managed | - An algorithm or key change has been rehearsed end to end, including verification by a representative set of relying parties. - The time from notice of a cryptographic change to decision, and from decision to deployment, is measured. - Differences between the inventory and the observed configuration are tracked to closure. |
| 5 | Optimized | - A cryptographic change is a routine, measured operation with known lead times. - Lessons from each change and rehearsal are fed back into policy, procedures and the inventory. - The provider shares its change evidence with its conformity assessment body beyond the minimum the audit requires. |

**Guidance** — A trust service provider audited against EN 319 401 and EN 319 411-1 / 411-2 already shows its conformity assessment body that cryptographic controls are defined and that the algorithms it uses conform, on the audit date, to the catalogue its policy names (in the EU, ETSI TS 119 312). That evidence is binary and point-in-time. It does not grade how completely the provider knows which cryptography actually runs in each service component, how far ahead of the catalogue it plans retirement, or whether it has shown that it can change an algorithm or key without rebuilding the service. These questions weigh more for a trust service provider than for most PKI operators, for two reasons: - The service produces long-lived artefacts - certificates still in validity, issued time-stamps, preserved signatures and evidence - whose verifiability outlives the algorithm that protects them. - A cryptographic change usually arrives as an external event (a catalogue revision, a deprecation decision, a published attack) with a deadline the provider does not set. Scope rule. This category assesses only what the audit regime does not evidence. It never re-assesses audited controls and never lowers their weight. Where an audit artefact can serve as evidence for a base requirement, that relationship belongs to the PKI MM mapping layer (pkic/community discussion 41), not to this extension.

**Assessment** — Key Probes: - For each trust service component (issuing and root CAs, revocation status services, time-stamping units, signing or sealing services), which algorithms, parameter sets and protocol versions are in use, and was that list produced by declaration or by observing the deployed configuration? - When did the provider last learn of a relevant cryptographic change, and how long did it take from notice to decision and from decision to deployment? - For artefacts already issued that remain relied upon, what happens when their algorithm is deprecated, and who owns that decision? - Has an algorithm or key change been rehearsed end to end, including verification by relying parties, outside the audit cycle? Warning Signs: - The conformity assessment report is offered as the only evidence of cryptographic maturity. - The cryptographic inventory is the CP/CPS text, with no comparison against what is deployed. - Deprecation planning starts only when a catalogue revision is published. - No one owns the continued verifiability of artefacts already issued.

### Automation (`automation`) — weight 7

| Level | Name | Description |
|---|---|---|
| 1 | Initial | - Automated steps run without defined expected outcomes. - Failures are noticed when a subscriber or relying party reports them. |
| 2 | Foundational | - Automated lifecycle steps and deliberately manual steps are listed with their owners. - Expected outcomes are defined for each automated step. |
| 3 | Advanced | - Automated outputs are checked against the approved profile before they take effect. - Deviations stop the job and are routed to an owner with a record. - Freshness of revocation status publication is monitored. |
| 4 | Managed | - Detection time for mis-issuance and for stale status information is measured. - A failed or incorrect automated case has been rehearsed, including containment and disclosure. |
| 5 | Optimized | - Profile and automation changes are tested against the checks before rollout. - Results from incidents and rehearsals change the checks and the automation boundary. |

**Guidance** — The audit regime checks that certificate lifecycle operations follow the documented procedures. It does not grade whether automated steps produce a checked outcome, or how a wrong outcome is stopped and contained. For a trust service provider, a wrong automated outcome is a mis-issued certificate or a stale revocation status, with disclosure and revocation duties attached. Maturity here means bounded automation with checked results, not a high share of automated steps. Deliberate manual operation of key ceremonies and other high-assurance steps remains appropriate and is not scored as a deficiency.

**Assessment** — Key Probes: - Which lifecycle steps are automated (registration checks, issuance, profile checks, revocation, status publication), and which are kept manual on purpose? - How is each automated output checked against the approved certificate profile before it takes effect? - What stops an automated job when its output deviates, and how quickly is a mis-issuance detected? - How is the freshness of published revocation information monitored? Warning Signs: - A successful job status is treated as proof that the intended certificate or status was produced. - No profile check before issuance. - Exceptions are handled ad hoc, with no record or route to an owner. - Manual ceremonies are treated as immature only because they are manual.

### Awareness (`awareness`) — weight 9

| Level | Name | Description |
|---|---|---|
| 1 | Initial | - Communication consists of the published disclosure documents. |
| 2 | Foundational | - Participant groups, including relying parties and trust-anchor distributors, are listed. - Events that require communication are listed with owners. |
| 3 | Advanced | - Lead times are defined for each planned event and met. - Channels reach participants who have no contract with the provider. |
| 4 | Managed | - For each planned event, evidence exists that the affected participants were told in time and acted. - Gaps in reach are recorded and closed. |
| 5 | Optimized | - Communication outcomes from past events change lead times, channels and the participant list. |

**Guidance** — A trust service provider's disclosure documents (PKI disclosure statement, CP/CPS, terms and conditions) are audited, and the audit checks that required notifications are defined, for example for termination. The audit does not show whether participants who depend on the service learn of a planned change in time and act on it. For a trust service provider the costly events face outward: an algorithm or profile change, a root or intermediate rollover, a change in trusted-list status, termination. The participants affected include relying parties who never enrolled and software or platform vendors that ship trust anchors. Maturity here is evidence that these participants were reached in time and acted.

**Assessment** — Key Probes: - Which participant groups depend on the service, including relying parties and vendors who have no contract with the provider? - Which planned events require communication, with what lead time, and who owns each? - For the last such event, what evidence shows that the affected participants were told in time and acted? Warning Signs: - Publication of the disclosure documents is treated as communication. - Relying parties are reached only through subscribers. - No lead times are defined for planned changes.

## Overlays

Weight adjustments applied to model categories/requirements.

| Target | Type | Value | Rationale |
|---|---|---|---|
| requirement `crypto-visibility` (Visibility into cryptographic usage is established and maintained) | multiplier | ×2.0 | The audit establishes that cryptographic controls are defined and that algorithms conform to the named catalogue on the audit date; it does not establish that the documented cryptography is the cryptography running in each service component. For a trust service provider that gap is where a catalogue change or a deprecation first goes wrong. |
| requirement `crypto-lifecycle` (Cryptographic lifecycle and deprecation rules are defined) | multiplier | ×1.5 | A trust service provider's artefacts stay relied upon after the algorithm protecting them is deprecated. Lifecycle and deprecation rules that look past the audit date carry more weight than for a PKI whose artefacts are short-lived. |
| requirement `crypto-agility` (Cryptographic agility is defined and governed) | multiplier | ×2.0 | Conformity on the audit date says nothing about the capacity to change. For a provider whose algorithm catalogue is set externally, demonstrated agility is the property that decides whether a catalogue revision becomes a planned change or a service interruption. |
| requirement `automation-monitoring` (Monitoring and auditing of automated process) | multiplier | ×2.0 | For a trust service provider an unchecked automated outcome is a mis-issued certificate or a stale revocation status. The audit checks procedures, not whether automated outputs are verified before they take effect. |
| requirement `exception-handling` (Incidents and exceptions handling) | multiplier | ×2.0 | Containment of a wrong automated outcome decides the scale of a mis-issuance incident and its disclosure duties. The audit does not grade how quickly a deviation is stopped and routed. |
| requirement `timely-communication` (Timely communication of important information) | multiplier | ×2.0 | The audit checks that disclosure documents exist and that required notifications are defined. It does not show that planned changes reach relying parties and trust-anchor distributors in time, which is where a trust service provider's changes most often fail. |
