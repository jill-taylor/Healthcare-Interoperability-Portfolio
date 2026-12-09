# 1. Purpose

The purpose of this document is to establish a current-state baseline of the interfaces, information flows, and integration dependencies associated with the Heartland Integrated Health System (HIHS) infusion-pump environment.

The inventory identifies the systems, devices, applications, and infrastructure components involved in exchanging information or supporting connectivity within the modernization scope.

The interface inventory provides a foundation for understanding current-state information flows, system relationships, integration dependencies, and operational support requirements. It supports subsequent architecture, cybersecurity, clinical workflow, risk assessment, and current-state findings.

---

# 2. Interface Scope

The inventory focuses on interfaces, information flows, and integration dependencies that may affect the selected infusion-pump environment.

The assessment includes:

- Device-to-system connectivity
- Application-to-application interfaces
- Integration gateway dependencies
- Interface engine dependencies
- Network monitoring
- Asset and configuration data synchronization
- Vendor support dependencies
- Security and identity dependencies
- Interface monitoring and operational support
- Information-flow dependencies that may affect clinical or operational workflows

The inventory does not attempt to document every interface within HIHS. Interfaces and dependencies are included when they may affect device connectivity, information exchange, operational support, cybersecurity, workflow, or modernization decisions.

---

# 3. Interface Attributes

Each interface record in the accompanying CSV captures the following information:

| Attribute | Description |
|---|---|
| Interface ID | Unique identifier assigned to the interface |
| Source System | System or component originating the information |
| Target System | System or component receiving the information |
| Information Exchanged | General description of information exchanged |
| Interface Type | General integration or connectivity mechanism |
| Connectivity | Network or other connectivity dependency |
| Integration Status | Current integration condition |
| Primary Owner | Team responsible for the interface |
| Criticality | Preliminary operational importance |
| Failure Handling | Expected response when the interface is unavailable |
| Dependencies | Systems, infrastructure, vendors, or services required |
| Information Criticality | Preliminary importance of the information exchanged to clinical or operational activities |
| Workflow Dependency | Clinical or operational workflow affected by the interface |
| Notes | Relevant assumptions, unknowns, or validation requirements |

---

# 4. Interface Inventory

The detailed interface inventory is maintained in the accompanying
[`heartland_interface_inventory.csv`](../../data/heartland_interface_inventory.csv)
dataset.

The current-state baseline contains 12 representative interfaces and integration dependencies selected to illustrate the types of connections and dependencies requiring assessment. Counts below are reconciled directly to the CSV Integration Status field; the Manual category is reported separately. Clinical information criticality and workflow dependency are discussed in the related clinical workflow assessment rather than represented as separate columns in this CSV.

| Category | Count |
|---|---:|
| Active | 8 |
| Partial | 3 |
| Non-integrated | 1 |
| High Criticality | 7 |
| Moderate Criticality | 5 |

---

# 5. Key Integration Dependencies

The preliminary interface inventory identifies several dependencies that require additional discovery and validation because they may affect connectivity, information flow, clinical workflow, or operational support:

- Infusion integration gateway
- Enterprise interface engine
- EHR
- Network infrastructure
- Network monitoring
- Clinical Engineering and IT asset records
- Vendor support services
- Identity and access management
- Interface monitoring and alerting

These dependencies should be evaluated in relation to the devices, workflows, information flows, and operational processes identified elsewhere in the assessment.

---

# 6. Validation Requirements

The interface inventory is a working current-state baseline and requires validation with appropriate subject matter experts.

Validation should confirm:

- Actual source and target systems
- Information exchanged
- Interface protocols and message types
- Devices using each interface
- Interface ownership
- Failure and downtime procedures
- Monitoring coverage
- Security dependencies
- Vendor dependencies
- Facility-specific differences
- Workflow impact and affected users

Unknown or conflicting information should be documented rather than assumed.
