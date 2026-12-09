# Heartland Integrated Health System (HIHS)

## Legacy Infusion Pump Modernization — Discovery and Change Management Portfolio

This repository documents a fictional healthcare technology discovery and current-state assessment developed as a professional portfolio project in healthcare interoperability and technical project management.

Heartland Integrated Health System (HIHS) and the project scenario are fictional. The methodologies, project artifacts, healthcare technology concepts, and technical approaches presented throughout this repository are based on real-world healthcare technology and project management practices.

---

## Project Focus

HIHS has identified a population of legacy infusion pumps that may present operational, cybersecurity, lifecycle, workflow, and interoperability considerations.

The project uses a structured discovery and current-state assessment process to understand:

- The device population
- Clinical workflows
- Information and communication flows
- Connectivity and integration dependencies
- Cybersecurity considerations
- Lifecycle and vendor-support conditions
- Stakeholder roles and dependencies
- Current-state risks and gaps
- Evidence and validation needs
- Decision-readiness considerations

Phase 1 does **not** select, design, procure, or implement a modernization solution. It establishes a documented current-state foundation to support responsible future planning and decision-making.

A separate Phase 2 portfolio simulation is now being developed to demonstrate implementation planning and healthcare IT change-management coordination. Phase 2 does not retroactively change Phase 1's scope or claim that a production implementation has occurred.

---

## Guiding Principle

**Discovery before solution.**

Successful healthcare technology projects require alignment among people, processes, clinical workflows, governance, cybersecurity, technology, and organizational decision-making.

This portfolio demonstrates how a Technical Project Manager can lead a focused healthcare technology discovery initiative by:

- Establishing the current state
- Organizing evidence and assessment activities
- Engaging stakeholders and subject matter experts
- Coordinating clinical and technical perspectives
- Identifying risks, gaps, and dependencies
- Maintaining evidence and validation boundaries
- Supporting decision-readiness
- Communicating findings for future planning

---

## Portfolio Focus

- Healthcare interoperability
- Technical project management
- Medical device modernization
- Clinical workflows
- Cybersecurity and risk
- Device connectivity and integration
- Current-state assessment
- Stakeholder management
- Lifecycle and vendor-support assessment
- Healthcare technology discovery
- QGIS and geographic visualization

---

## Project Approach

The assessment follows a structured engagement lifecycle:

**Phase 1: Project Charter → Discovery Planning → Current-State Assessment → Stakeholder Analysis → Risk & Gap Assessment → Decision Readiness → Assessment Closeout**

**Phase 2: Change Intake → Applicability Review → Impact Assessment → Change Request → Governance Review → Deployment Planning → Configuration Verification → Closure**

### Current-State Assessment Sequence

The detailed current-state assessment follows:

**Environment → Device Inventory → Interface Inventory → Architecture → Clinical Workflow → Cybersecurity → Current-State Findings → Assessment-Level Stakeholder Analysis → Risk & Gap Assessment**

The assessment then transitions to:

**Decision Readiness → Assessment Closeout**

This progression demonstrates how a healthcare technology project can move from project definition and discovery through evidence collection, current-state analysis, risk and gap identification, decision-readiness evaluation, and formal closeout.

---

## Phase 1 Discovery Boundary

Phase 1 was intentionally limited to the **current-state discovery and decision-readiness phase**.

The project does **not** include:

- Future-state solution design
- Production implementation
- Production deployment
- Device configuration
- Production interface development
- Procurement
- Vendor selection
- Modernization roadmap development
- Production risk acceptance
- Post-project operational support

Future modernization planning may be considered in a subsequent phase using validated findings and evidence produced through discovery.

---

# Project Artifacts

## 01 — Project Charter

- [Project Charter](documents/01-Project-Charter/Project-Charter.md)

Defines the project purpose, objectives, scope, stakeholders, deliverables, governance, guiding principles, assumptions, and constraints.

---

## 02 — Current-State Assessment

- [Current-State Assessment](documents/02-Current-State-Assessment/README.md)
- [Heartland Environment](documents/02-Current-State-Assessment/01-Heartland-Environment.md)
- [Device Inventory](documents/02-Current-State-Assessment/02-Device-Inventory.md)
- [Interface Inventory](documents/02-Current-State-Assessment/03-Interface-Inventory.md)
- [Current-State Architecture — Editable draw.io](documents/02-Current-State-Assessment/04-Current-State-Architecture.drawio)
- [Current-State Architecture — Description](documents/02-Current-State-Assessment/04-Current-State-Architecture.md)
- [Clinical Workflow Assessment](documents/02-Current-State-Assessment/05-Clinical-Workflow-Assessment.md)
- [Cybersecurity Assessment](documents/02-Current-State-Assessment/06-Cybersecurity-Assessment.md)
- [Current-State Findings](documents/02-Current-State-Assessment/07-Current-State-Findings.md)
- [Assessment Stakeholder Analysis](documents/02-Current-State-Assessment/08-Stakeholder-Analysis.md)
- [Risk and Gap Assessment](documents/02-Current-State-Assessment/09-Risk-and-Gap-Assessment.md)

The current-state assessment establishes the evidence base used to understand the environment, identify dependencies, document findings, and identify risks and gaps.

---

## 03 — Stakeholder Analysis

- [Project-Level Stakeholder Analysis](documents/03-Stakeholder-Analysis/Stakeholder-Analysis.md)

Documents stakeholder groups, roles, responsibilities, influence, information needs, communication needs, engagement considerations, decision roles, and stakeholder dependencies.

---

## 04 — Discovery Assessment

- [Discovery Plan](documents/04-Discovery-Assessment/01-Discovery-Plan.md)

Defines the discovery objectives, questions, stakeholders, activities, evidence sources, validation considerations, and expected discovery outputs.

---

## 05 — Decision Readiness

- [Decision-Readiness Findings](documents/05-Decision-Readiness/Decision-Readiness-Findings.md)

Evaluates whether the current-state assessment provides sufficient information to support responsible next-phase planning and identifies areas requiring additional validation before major modernization, procurement, architecture, or implementation decisions.

---

## 06 — Assessment Closeout

- [Assessment Closeout Summary](documents/06-Assessment-Closeout/Assessment-Closeout-Summary.md)

Summarizes the completed assessment, major findings, risks and gaps, decision-readiness determination, limitations, and transition considerations.

---

## 07 — Implementation Planning and Change Management

- [Phase 2 Overview](documents/07-Implementation-Planning/README.md)
- [Change Control Plan](documents/07-Implementation-Planning/01-Change-Control-Plan.md)
- [Change Impact Assessment — CHG-001](documents/07-Implementation-Planning/02-Change-Impact-Assessment-CHG-001.md)

Phase 2 is a fictional, incremental learning simulation. The initial scenario concerns a simulated HI-200 software-update notice. Applicability, technical and clinical impact, approvals, testing, deployment, and verification remain subject to appropriate review; no real manufacturer notice or production change is represented.

## Data

Supporting fictional assessment datasets include:

- [Infusion Pump Inventory](data/heartland_infusion_pump_inventory.csv)
- [Device Summary by Facility](data/heartland_device_facility_summary.csv)
- [Device Summary by Model](data/heartland_device_model_summary.csv)
- [Interface Inventory](data/heartland_interface_inventory.csv)
- [Change Register](data/heartland_change_register.csv)

These datasets support the device and interface assessment artifacts.

---

## QGIS and Geographic Visualization

Geographic visualization is used to support portfolio exploration of healthcare access, facility distribution, and regional context.

QGIS artifacts are maintained separately from the core assessment documentation where appropriate.

---

## Working with the Architecture Diagram

The editable draw.io source is stored at:

`documents/02-Current-State-Assessment/04-Current-State-Architecture.drawio`

Open it with [diagrams.net](https://app.diagrams.net/) using:

**File → Open From → Device**

After editing, save the `.drawio` file and commit the updated version to the same repository path.

The diagram is an editable source artifact. GitHub may not render the `.drawio` file directly as an image.

---

## Project Status

**Phase 1 — Current-State Discovery and Decision-Readiness Assessment: COMPLETE**

**Phase 2 — Implementation Planning and Change Management: IN PROGRESS (portfolio simulation)**

Phase 1 has been completed within its defined portfolio scope. Phase 2 is being developed incrementally; its current artifacts are planning and preliminary assessment records, not evidence of approval or deployment.

The project closes with a documented current-state baseline, assessment findings, stakeholder analysis, risks and gaps, decision-readiness determination, and closeout summary.

Unresolved evidence gaps and areas requiring further investigation remain explicitly documented rather than being converted into unsupported conclusions.

---

## Portfolio Disclaimer

This is a fictional portfolio case study.

No real patient information, production healthcare system information, confidential organizational information, or proprietary device information is represented.

The project demonstrates healthcare technology discovery, assessment, project management, interoperability, workflow analysis, cybersecurity considerations, and decision-readiness practices using a fictional environment.
