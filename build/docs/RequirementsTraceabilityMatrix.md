# Requirements Traceability Matrix

> Generated from the model by the Khonsu Requirements Traceability generator. Do not edit by hand: change the model and regenerate.

## Summary

**Total requirements:** 8

| Allocated element | Requirements |
|---|---|
| Unallocated | 2 |
| NavigationSubsystem | 3 |
| MobilitySubsystem | 3 |

| Verification status | Requirements |
|---|---|
| Planned | 7 |
| Completed | 1 |

| Requirement type | Requirements |
|---|---|
| Performance | 3 |
| Functional | 5 |

## Traceability by allocated element

Allocation basis: **direct** = asserted with allocatedTo; **derived** = satisfying capability implemented by a subsystem; **none** = not traced.

### Unallocated

| ID | Requirement | Priority | Status | Type | Allocation basis | Missions | Satisfied by | Verification method | Verification activities | Evidence |
|---|---|---|---|---|---|---|---|---|---|---|
| REQ-PWR-001 | The rover shall manage its power consumption to support the planned mission activities. | TBD | Draft | Performance | none | SouthPoleTraverse | TBD | Analysis | VER-PWR-001 (Planned) |  |
| REQ-COM-001 | The rover shall exchange operational and telemetry data with the ground segment. | TBD | Draft | Functional | none | SouthPoleTraverse | TBD | Test | VER-COM-001 (Planned) |  |

### NavigationSubsystem

| ID | Requirement | Priority | Status | Type | Allocation basis | Missions | Satisfied by | Verification method | Verification activities | Evidence |
|---|---|---|---|---|---|---|---|---|---|---|
| REQ-NAV-002 | The rover shall provide terrain perception information to support autonomous navigation. | TBD | Draft | Functional | direct | SouthPoleTraverse | TBD | Test | VER-NAV-002 (Planned) |  |
| REQ-NAV-001 | The rover shall determine its position and orientation during surface operations. | TBD | Draft | Functional | direct | SouthPoleTraverse | TBD | Test | VER-NAV-001 (Planned) |  |
| REQ-NAV-000 | The rover shall localize and plan a safe route across the traverse without continuous ground intervention. | High | Proposed | Functional | direct | SouthPoleTraverse | AutonomousNavigation | Test | NavVerification (Planned) |  |

### MobilitySubsystem

| ID | Requirement | Priority | Status | Type | Allocation basis | Missions | Satisfied by | Verification method | Verification activities | Evidence |
|---|---|---|---|---|---|---|---|---|---|---|
| REQ-MOB-002 | The rover shall traverse lunar terrain within its specified slope and obstacle limitations. | TBD | Draft | Performance | direct | SouthPoleTraverse | TBD | Test | VER-MOB-002 (Planned) |  |
| REQ-MOB-001 | The rover shall provide mobility capability to traverse the lunar surface. | TBD | Draft | Functional | direct | SouthPoleTraverse | TBD | Test | VER-MOB-001 (Completed) | EV-MOB-001  |
| REQ-MOB-000 | The rover shall traverse the selected south-polar terrain within TBD slope and obstacle limits. | High | Proposed | Performance | direct | SouthPoleTraverse | RockerBogieLocomotion | Test | MobilityVerification (Planned) |  |


## Verification details

### REQ-PWR-001

- **Rationale:** TBD
- **Verification criteria:** TBD
- **VER-PWR-001** (Planned): Verify rover power consumption against the mission power budget through analysis and testing.

### REQ-COM-001

- **Rationale:** TBD
- **Verification criteria:** TBD
- **VER-COM-001** (Planned): Verify telemetry and operational data exchange through communication link testing.

### REQ-NAV-002

- **Rationale:** TBD
- **Verification criteria:** TBD
- **VER-NAV-002** (Planned): Verify terrain perception capability using representative lunar terrain scenarios.

### REQ-NAV-001

- **Rationale:** TBD
- **Verification criteria:** TBD
- **VER-NAV-001** (Planned): Verify position and orientation determination through navigation subsystem testing.

### REQ-MOB-002

- **Rationale:** TBD
- **Verification criteria:** TBD
- **VER-MOB-002** (Planned): Verify terrain slope and obstacle traversal performance through analysis and testing.

### REQ-MOB-001

- **Rationale:** TBD
- **Verification criteria:** TBD
- **VER-MOB-001** (Completed): Verify rover mobility capability through mobility subsystem testing.

### REQ-MOB-000

- **Rationale:** TBD
- **Verification criteria:** TBD
- **MobilityVerification** (Planned): Mobility test on representative slope and regolith simulant

### REQ-NAV-000

- **Rationale:** TBD
- **Verification criteria:** TBD
- **NavVerification** (Planned): Integrated navigation test and representative-terrain simulation

