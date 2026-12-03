---
date: "2026-12-03T00:00:00Z"
title: (Q)TSP Profile Extension
weight: 2
---

# (Q)TSP Profile Extension

Qualified trust service providers in the EU are audited at least every 24 months under eIDAS, by conformity assessment bodies working to ETSI EN 319 403-1, against EN 319 401 and, for certificate issuance, EN 319 411-1 and 411-2; many non-qualified providers follow the same regime. Much of what a PKI Maturity Model assessment asks for, the provider's conformity assessment body has already examined. This extension does not repeat that work. It adds criteria and weights only where a passed audit says nothing about maturity: whether the provider knows which cryptography actually runs and can change it, whether its automated lifecycle steps produce checked results, and whether the participants who depend on it hear about changes in time.

The extension implements part (b) of [pkic/pkimm#48](https://github.com/pkic/pkimm/issues/48). Part (a), the clause-level mapping from model requirements to audit evidence, is not an extension concern; it is being designed as a separate, non-scoring mapping layer in [pkic/community discussion 41](https://github.com/orgs/pkic/discussions/41).

## Status

This extension is **under development**. Version `0.1.0` is a first draft for working group review. Weights and multipliers are provisional.

### Design rules

- **Raise, never lower.** Overlays only raise the weight of requirements the audit regime does not evidence. No audited requirement is down-weighted: a multiplier below 1 would tell a provider that an audited area matters less to its maturity, which is not the intent.
- **No re-assessment.** The relevance criteria cover only what conformity assessment does not grade. They do not restate audit requirements.
- **Identifiers only.** The extension cites standards by number and clause family and does not reproduce their text.
- **Weight-sum rule.** Each relevance weight equals the category's requirement weight sum after overlays, as proposed for the PQC Readiness Extension, so the provider-specific criteria carry about half of the extension category level in each category.

### Open review items

- **Choice of areas.** The draft covers Cryptography, Automation and Awareness, the areas named in the issue. Monitoring and auditing, and Resilience, are candidates for a later version if the working group sees a gap the audit regime leaves there.
- **Multipliers.** The draft uses 1.5 and 2.0 on six requirements. The values follow the scale of the PQC Readiness Extension and are open to review.
- **Relationship to the PQC Readiness Extension.** Both extensions raise `crypto-visibility` and `crypto-agility`. Extensions are evaluated independently, so the two do not compound, but an assessor running both should read the two results side by side.

## Scope

- **Trust service providers audited under the ETSI EN 319 400 series**, qualified or not: certificate issuers, time-stamping and signing services. Primary audience.
- **Conformity assessment bodies and consultants** who want to show a provider what maturity adds to a passed audit.
- **Other audited PKI operators** (for example under WebTrust or a national scheme) may find the criteria useful, but the guidance is written for the ETSI regime.

## What the extension covers

### Governance — Cryptography (G.cryptography)

Whether the documented cryptography is the cryptography running in each service component; retirement planning ahead of the external catalogue; continued verifiability of artefacts already issued; a rehearsed algorithm or key change. Overlays: `crypto-visibility` 2.0, `crypto-lifecycle` 1.5, `crypto-agility` 2.0.

### Operations — Automation (O.automation)

Checked outcomes for automated lifecycle steps, stopping and routing of deviations, freshness of revocation status publication. Deliberate manual operation of high-assurance steps is not a deficiency. Overlays: `automation-monitoring` 2.0, `exception-handling` 2.0.

### Resources — Awareness (R.awareness)

Reaching the participants who depend on the service, including relying parties without a contract and vendors that ship trust anchors, in time for planned changes. Overlay: `timely-communication` 2.0.

## YAML definition

The machine-readable definition is in [`etsi-tsp-extension.yaml`](./etsi-tsp-extension.yaml). See also the generated [machine-readable definition](./definition/) page.

## References

- **ETSI EN 319 401** — General Policy Requirements for Trust Service Providers
- **ETSI EN 319 411-1 / 411-2** — Policy and security requirements for Trust Service Providers issuing certificates
- **ETSI EN 319 403-1** — Requirements for conformity assessment bodies assessing Trust Service Providers
- **ETSI TS 119 312** — Cryptographic Suites
- **Regulation (EU) No 910/2014 (eIDAS)**, as amended by Regulation (EU) 2024/1183

## Attribution

Drafted by Anton Sokolov, Tyche Institute, in response to the working group's invitation in pkic/pkimm#48.
