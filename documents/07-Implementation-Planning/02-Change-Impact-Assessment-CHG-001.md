# Change Impact Assessment — CHG-001

## Simulated HI-200 Software Update

**Change ID:** CHG-001  
**Related plan:** [Change Control Plan](01-Change-Control-Plan.md)  
**Assessment status:** Preliminary — subject-matter-expert review and applicability validation pending  
**Portfolio status:** Fictional learning scenario

## 1. Scenario Description

For this exercise, assume Heartland receives a fictional manufacturer notice describing a software update for the HI-200 infusion pump model. The training scenario states that the update may affect network communication during or after the update.

This notice is invented for learning purposes. It is not a real manufacturer advisory, safety notice, vulnerability disclosure, or instruction to update equipment. No specific technical installation steps or clinical conclusions are implied.

## 2. Baseline Population

The repository's source file, `data/heartland_infusion_pump_inventory.csv`, contains 150 HI-200 device records.

| Inventory attribute | HI-200 count |
|---|---:|
| Total devices | 150 |
| Network-connected | 102 |
| Network-capable, not connected | 48 |
| Integration status: Integrated | 36 |
| Integration status: Capable, not deployed | 63 |
| Integration status: Connected, not integrated | 51 |

**Important interpretation:** Network status and integration status are separate inventory fields. The counts above are distributions by attribute, not additive device populations. They must not be combined to infer overlap. The individual device records must be cross-tabulated to identify which connected devices are integrated, capable but not deployed, or connected but not integrated.

## 3. Preliminary Impact Domains

| Domain | Preliminary question | Required reviewer |
|---|---|---|
| Device applicability | Which HI-200 software versions, serial ranges, and individual assets are covered by the notice? | Clinical Engineering and vendor |
| Device configuration | What is the approved current configuration and how will the post-change state be recorded? | Clinical Engineering |
| Network | Could the update affect connectivity, addressing, authentication, or monitoring? | IT infrastructure / network |
| Integration | Could device-to-gateway or downstream interface behavior change? Which test paths apply? | Integration team |
| EHR / clinical workflow | Could information availability, workflow timing, or downtime procedures be affected? | Clinical Informatics and Nursing |
| Cybersecurity | What is the update source, integrity evidence, security rationale, known issue list, and required security review? | Cybersecurity |
| Operations | What staffing, maintenance windows, spare-device, and escalation arrangements are needed? | Clinical Engineering and operations |
| Documentation and training | Which procedures, support instructions, controlled documents, or staff communications may require revision? | Document owners and clinical education |
| Vendor support | What prerequisites, limitations, known issues, and support arrangements apply? | Vendor and Clinical Engineering |

## 4. Preliminary Risk and Dependency Log

| ID | Potential concern | Initial coordination response | Status |
|---|---|---|---|
| R-001 | Update applicability may depend on installed software or serial range | Obtain authoritative applicability criteria and reconcile against device-level records | Open |
| R-002 | Network communication may be interrupted or behave differently | Obtain technical details and coordinate network and device impact review | Open |
| R-003 | Integration behavior may change for devices using the gateway | Identify applicable end-to-end test paths with the integration team | Open |
| R-004 | Clinical workflow may be affected during maintenance or communication interruption | Obtain nursing/clinical workflow review and approved downtime considerations | Open |
| R-005 | Security implications and update provenance may be unclear | Route vendor documentation to Cybersecurity for review | Open |
| R-006 | Device-level configuration records may be incomplete or inconsistent | Reconcile asset identity, current version, location, and ownership before planning | Open |

These are potential concerns raised by the scenario, not confirmed defects or assessed clinical risks.

## 5. Required Evidence Before Approval

The change package should not be presented as approval-ready until the appropriate reviewers have evaluated, as applicable:

- Original manufacturer notice and authoritative update documentation
- Model, software-version, and serial-number applicability criteria
- Device-level affected asset list and reconciled current configuration
- Known issues, prerequisites, dependencies, and vendor support guidance
- Technical assessment of network and integration impact
- Clinical workflow review and required clinical validation approach
- Cybersecurity review and update provenance/integrity considerations
- Test scope, acceptance criteria, and responsible test owners
- Deployment scheduling constraints and resource requirements
- Contingency and recovery approach reviewed by responsible technical authorities
- Required communications, training, and controlled-document revisions

## 6. Preliminary Coordination Conclusion

The HI-200 population is a candidate population for further applicability review because the fictional notice names the model. The inventory alone does not establish that every HI-200 device requires the update. Exact applicability must be confirmed against authoritative manufacturer criteria and device-level configuration data.

No deployment recommendation or authorization is made in this assessment. CHG-001 remains in preliminary impact assessment pending evidence and review.

## 7. Portfolio Evidence Boundary

This artifact demonstrates how a coordinator structures impact questions, identifies reviewers, tracks evidence needs, and avoids unsupported conclusions. It does not represent a real manufacturer notice, completed stakeholder consultation, formal clinical or cybersecurity assessment, approval, testing, or deployment.
