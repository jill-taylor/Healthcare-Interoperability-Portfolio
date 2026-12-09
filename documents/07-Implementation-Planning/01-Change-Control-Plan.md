# Change Control Plan

## Heartland Integrated Health System (HIHS)
### Phase 2 — Implementation Planning and Change Management

**Artifact ID:** CMP-001  
**Status:** Portfolio planning artifact  
**Scenario:** Simulated HI-200 manufacturer software-update notice

## 1. Purpose

This plan describes a controlled process for receiving, assessing, reviewing, authorizing, coordinating, documenting, and closing changes that may affect medical devices, connected systems, clinical workflows, cybersecurity, or supporting documentation within the fictional HIHS environment.

The plan demonstrates the coordinator's role in organizing the change process. It does not replace HIHS policy, manufacturer instructions, clinical judgment, engineering review, cybersecurity assessment, or formal approval authority.

## 2. Change-Control Objectives

- Establish a traceable record for each proposed change.
- Identify affected assets, configurations, facilities, workflows, interfaces, and stakeholders.
- Assess technical, operational, clinical, cybersecurity, and documentation impacts.
- Assign review and approval responsibilities to appropriate authorities.
- Define required testing, communication, deployment, contingency, and verification activities before implementation.
- Record decisions, exceptions, evidence, and closure status.

## 3. Scope

The initial simulated change concerns a software update notice for the HI-200 infusion pump model. The repository's device inventory identifies 150 HI-200 devices. The inventory records 102 as network-connected, 48 as network-capable but not connected, 36 as Integrated, 63 as Capable, not deployed, and 51 as Connected, not integrated.

These attributes describe different dimensions of the device population. They must not be added together or assumed to represent mutually exclusive groups. Device-level analysis is required to establish overlaps and identify the exact affected assets.

The change process may consider related gateway, interface engine, EHR, network, monitoring, identity/access, maintenance, training, and controlled-document dependencies where supported by the manufacturer's notice and subject-matter-expert review.

## 4. Change Lifecycle

| Stage | Coordination activity | Expected record |
|---|---|---|
| 1. Intake | Log the notice or change request; record source, date received, model/software applicability, and requested response | Change register |
| 2. Applicability | Coordinate review of affected models, versions, serial/asset ranges, and exclusions against the asset baseline | Applicability assessment |
| 3. Impact analysis | Identify device, interface, workflow, cybersecurity, operational, training, and documentation impacts | Change impact assessment |
| 4. Planning | Gather review outcomes; define prerequisites, test evidence, schedule constraints, communications, and contingency needs | Change request and implementation plan |
| 5. Review and authorization | Route the complete package to designated technical, clinical, security, operational, and governance authorities | Approval record |
| 6. Preparation and testing | Coordinate approved test activities and readiness checks under authorized procedures | Test evidence and readiness checklist |
| 7. Deployment | Coordinate approved deployment windows, communications, progress, exceptions, and escalation | Deployment log |
| 8. Verification | Collect evidence that required devices and dependent systems are in the expected approved state | Configuration verification record |
| 9. Closure | Confirm required records, unresolved issues, approvals, and handoff are complete | Change closure record |

No stage is considered complete solely because a document has been drafted. Completion requires the appropriate evidence and authorized decision.

## 5. Roles and Responsibilities

| Role | Primary responsibility in the simulated process |
|---|---|
| Change coordinator | Maintains the change record, coordinates reviews, tracks actions, dependencies, decisions, communications, and evidence |
| Clinical Engineering / Biomedical Engineering | Evaluates device applicability, technical requirements, maintenance implications, and device verification |
| Nursing / clinical leadership | Evaluates clinical workflow, patient-care scheduling, user communication, and clinical validation needs |
| IT infrastructure / network | Evaluates network, endpoint, connectivity, and infrastructure dependencies |
| Integration team | Evaluates gateway, interface engine, EHR, message flow, monitoring, and integration test requirements |
| Cybersecurity | Reviews security advisories, update provenance, vulnerabilities, controls, and security-related conditions |
| Vendor / manufacturer | Provides authoritative applicability information, release documentation, instructions, known issues, and support |
| Change authority / CAB or designated governance body | Reviews the change package and makes the approval decision under organizational policy |

The coordinator does not make clinical, engineering, cybersecurity, or risk-acceptance decisions outside their delegated authority.

## 6. Required Change-Record Information

Each change record should capture:

- Unique change ID and title
- Requestor and source of change
- Date received and requested completion date, if applicable
- Manufacturer notice or supporting reference
- Affected product, model, software/firmware version, serial or asset range
- Affected asset count and locations, with source and validation status
- Related systems, interfaces, workflows, and documentation
- Impact assessment and identified risks
- Required reviews, owners, due dates, and outcomes
- Testing and acceptance evidence required
- Proposed deployment approach and scheduling constraints
- Contingency, rollback, or recovery considerations approved by responsible technical authorities
- Communications and training needs
- Approval decisions and conditions
- Deployment and verification evidence
- Exceptions, unresolved issues, closure decision, and records location

## 7. Review and Approval Principles

A proposed change must not proceed to deployment merely because the vendor has issued an update or because an impact assessment has been drafted. The organization must confirm applicability, evaluate risks and dependencies, define required testing and contingency arrangements, and obtain approvals from its designated authorities.

The change coordinator tracks whether required reviews have occurred and whether conditions are satisfied. The coordinator does not independently declare a device update clinically safe or technically approved.

## 8. Records and Configuration Traceability

The change register provides the cross-reference among the change ID, affected assets, review records, test evidence, deployment records, and closure documentation. Device-level configuration records should capture the approved before-and-after version information where applicable.

Controlled procedures, maintenance documentation, training materials, interface specifications, and diagrams should be reviewed for revision impact. Only authorized owners should approve and release controlled revisions.

## 9. Portfolio Limitations

This plan is a fictional training artifact. It does not describe an actual HIHS policy or real hospital governance structure. All roles, records, and decisions are illustrative. Actual organizations must follow their own policies, applicable requirements, manufacturer instructions, and clinical/technical authority structures.
