# 07 — Implementation Planning and Change Management

## Purpose

This phase extends the completed Heartland Integrated Health System (HIHS) current-state discovery and decision-readiness assessment into a separate, clearly bounded portfolio simulation focused on implementation planning and healthcare IT change management.

Phase 1 remains closed and unchanged in scope. Phase 2 uses the fictional Phase 1 baseline as its starting point and develops the coordination artifacts needed to assess, govern, plan, and verify a proposed change.

## Phase 2 Scope

The initial learning case is a simulated manufacturer software-update notice affecting the HI-200 infusion pump model. The scenario is designed to demonstrate change-control coordination, configuration awareness, impact assessment, stakeholder review, approval readiness, deployment planning, and verification.

Phase 2 artifacts will be developed incrementally as the related concepts are studied. Planned topics include:

1. Change-control governance and roles
2. Manufacturer notice intake and applicability assessment
3. Device and system impact analysis
4. Change request, review, and approval records
5. Test planning and clinical workflow coordination
6. Deployment scheduling, communications, and contingency planning
7. Configuration verification and change closure

## Baseline and Data Integrity

The existing device inventory is the source of truth for simulated device counts. For HI-200, the current dataset contains 150 devices: 102 network-connected, 48 network-capable but not connected, 36 marked Integrated, 63 marked Capable, not deployed, and 51 marked Connected, not integrated.

These are separate inventory attributes. They must not be treated as interchangeable. Device-level relationships and the precise overlap among connectivity and integration attributes must be checked in the source CSV before making device-specific claims.

The scenario does not assert that a real manufacturer issued a notice, that a real hospital received it, or that any update has been installed. The advisory and change record are fictional training materials.

## Boundaries

This is a portfolio simulation, not a production implementation. It does not authorize a medical device software update, determine clinical safety, establish regulatory compliance, accept cybersecurity risk, or replace manufacturer instructions and organizational policies.

Clinical Engineering, Nursing, IT, Integration, Cybersecurity, vendor representatives, and designated governance authorities retain their respective technical, clinical, security, and approval responsibilities. The coordinator organizes information, tracks actions and decisions, maintains records, and supports communication.

## Learning and Evidence Approach

Each artifact should distinguish:
- **Baseline data:** values drawn from the repository's fictional source datasets.
- **Scenario assumptions:** details introduced solely for the learning exercise.
- **Coordination actions:** work performed in the simulated project role.
- **Pending validation or approval:** items that cannot be treated as completed decisions.

No simulated stakeholder review, approval, testing, deployment, or outcome should be represented as having occurred unless the portfolio explicitly records it as a completed exercise with its fictional status clearly identified.
