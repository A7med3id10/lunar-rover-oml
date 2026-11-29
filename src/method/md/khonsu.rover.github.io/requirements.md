---
template:
  id: https://khonsu.rover.github.io/requirements
  name: "Requirement Editor"
  expose:
    - kind: compose
  params:
    - id: ontology
      type: iri
      defaultValue: ${context.ontology}
      required: true
---

# Khonsu Requirements

This page defines the Requirements for the Khonsu lunar rover. It establishes the structure and validation rules for capturing system requirements, their allocation to rover elements, and their verification.

The Requirements model ensures that each requirement is uniquely identified, clearly described, classified, and traceable to the relevant system element. It also establishes the information needed to verify whether a requirement has been satisfied.

```table-editor
@prefix sh: <http://www.w3.org/ns/shacl#> .
@prefix vocab: <https://www.modelware.io/khonsu/vocabulary#> .
@prefix base: <https://www.modelware.io/khonsu/base#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix dash: <http://datashapes.org/dash#> .

vocab:RequirementShape
  a sh:NodeShape ;
  sh:targetClass vocab:Requirement ;

  sh:property [
    sh:path vocab:requirementId ;
    sh:name "Requirement ID" ;
    sh:datatype xsd:string ;
    sh:maxCount 1 ;
    sh:message "A requirement may have at most one unique identifier."
  ] ;

  sh:property [
    sh:path base:description ;
    sh:name "Description" ;
    sh:datatype xsd:string ;
    sh:minCount 1 ;
    sh:maxCount 1 ;
    sh:message "Every requirement must have exactly one description."
  ] ;

  sh:property [
    sh:path vocab:requirementStatus ;
    sh:name "Requirement Status" ;
    sh:datatype xsd:string ;
    sh:maxCount 1 ;
    sh:message "A requirement may have at most one status."
  ] ;

  sh:property [
    sh:path vocab:requirementType ;
    sh:name "Requirement Type" ;
    sh:maxCount 1 ;
    sh:message "A requirement may have at most one type."
  ] ;

  sh:property [
    sh:path vocab:allocatedTo ;
    sh:name "Allocated To" ;
    sh:class base:Element ;
    sh:message "A requirement should be allocated to a modeled system element."
  ] ;

  sh:property [
    sh:path vocab:isPursuedBy ;
    sh:name "Pursued By" ;
    sh:class vocab:Mission ;
  ] ;

  sh:property [
    sh:path vocab:isVerifiedBy ;
    sh:name "Verified By" ;
    sh:class vocab:VerificationActivity ;
  ] ;

  sh:property [
    sh:path vocab:verificationMethod ;
    sh:name "Verification Method" ;
    sh:datatype xsd:string ;
    sh:maxCount 1 ;
    sh:message "A requirement may have at most one verification method."
  ] ;

  sh:property [
    sh:path vocab:verificationCriteria ;
    sh:name "Verification Criteria" ;
    sh:datatype xsd:string ;
    sh:maxCount 1 ;
    sh:message "A requirement may have at most one verification acceptance criterion."
  ] .
```
