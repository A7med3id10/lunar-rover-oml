# Khonsu Methodology

## Overview
The Khonsu Methodology is an OML-based systems engineering framework designed for the autonomous lunar rover project. It defines how we capture, validate, and trace engineering knowledge. 

## Core Patterns
The methodology implements four reusable description patterns.

### 1. Stakeholder Pattern
*   **Focal Type:** `vocab:Stakeholder`
*   **Purpose:** To formally define who has an interest in the system, their team size, and their specific responsibilities.
*   **Rules enforced:** 
    *   Every stakeholder must have exactly one description.
    *   Every stakeholder must have at least one interest (Mission).
    *   Team size must be an integer greater than 0.
*   **Derived Properties:** Responsibilities are inferred automatically from the `IsAssignedTo` relation in the `Responsibility` instances.

### 2. Concern Pattern
*   **Focal Type:** `vocab:Concern`
*   **Purpose:** To capture issues, operational needs, or stakeholder-relevant problems as testable concern statements.
*   **Authoring fields:** Description, expression, and priority.
*   **Rules enforced:** Exactly one description and statement are required, and priority must be Low, Medium, or High.
*   **Rationale:** Concerns make stakeholder intent explicit before it is decomposed into requirements.

### 3. Component Pattern
*   **Focal Type:** `vocab:Component`
*   **Purpose:** To represent the rover's subsystem and component hierarchy.
*   **Authoring fields:** Parent component, description, maturity level, and priority.
*   **Rules enforced:** Every component must have a description and containment must not be self-referential or cyclic.
*   **Rationale:** A hierarchical representation makes ownership, decomposition, and contained-component analysis reviewable.

### 4. Requirements Pattern
*   **Focal Types:** `vocab:Requirement` and `vocab:VerificationActivity`
*   **Purpose:** To capture mission needs, allocations, statuses, and verification traceability.
*   **Authoring fields:** Requirement ID, description, status, mission pursuit, allocated element, verification activity, verification method, and verification criteria.
*   **Rules enforced:** A requirement must have exactly one description and may have only one ID, status, verification method, or verification criterion.
*   **Rationale:** The pattern connects stakeholder and concern intent to allocated system elements and planned or executed verification.

## Repository and Ontology Layout

* `src/method/` contains the rover vocabularies and reusable authoring or view templates.
* `src/model/oml/` contains project descriptions and instance data.
* `src/model/md/` contains model authoring pages and analysis views.
* Vocabularies use `https://www.modelware.io/khonsu/` IRIs.
* Project descriptions use `https://khonsu.rover.github.io/` IRIs.

The authoring pages use these descriptions:

* Stakeholders page: `https://khonsu.rover.github.io/Stakeholders`
* Concerns page: `https://khonsu.rover.github.io/concerns`
* Components page: `https://khonsu.rover.github.io/components`
* Requirements page: `https://khonsu.rover.github.io/Requirements`
* Base rover, mission, hazard, and state instances: `https://khonsu.rover.github.io/instances`

## Usage
Navigate to the corresponding page in `src/model/md/`. Each page invokes a compose template from `src/method/md/`, and the template supplies a table or tree editor backed by SHACL shapes.