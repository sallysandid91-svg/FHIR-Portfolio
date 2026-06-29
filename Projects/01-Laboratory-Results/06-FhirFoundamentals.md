# FHIR Fundamentals

## Objective

This document introduces the fundamental concepts of HL7 FHIR that are required to understand and implement FHIR-based healthcare interoperability solutions.

Rather than learning each FHIR resource independently, this document explains the core building blocks shared across all FHIR resources.

---

# 1. Resources

A resource is the fundamental building block of FHIR.

Each resource represents a real-world healthcare concept such as a patient, a practitioner, an observation, or a laboratory report.

Examples:

* Patient
* Practitioner
* Organization
* Encounter
* ServiceRequest
* Specimen
* Observation
* DiagnosticReport

---

# 2. Primitive Data Types

FHIR defines primitive data types such as:

* string
* boolean
* integer
* decimal
* date
* dateTime
* uri
* code

These types store simple values.

---

# 3. Complex Data Types

FHIR also defines reusable complex data types.

Unlike primitive types, they contain multiple attributes.

Common examples include:

* Identifier
* HumanName
* Address
* Reference
* CodeableConcept
* Coding
* Quantity
* ContactPoint
* Period

These data types are reused by many different resources.

---

# 4. Resource Identifier (id)

Every FHIR resource has an **id**.

The id is a technical identifier generated and managed by the FHIR server.

Example:

Patient/12345

The id uniquely identifies the resource within a specific FHIR server.

---

# 5. Business Identifier (identifier)

Business identifiers identify real-world entities.

Examples include:

* French INS
* Hospital Medical Record Number (MRN)
* Laboratory specimen barcode
* RPPS identifier for healthcare professionals

Unlike the technical id, a resource may contain multiple business identifiers.

Each identifier is composed of:

* system
* value

The combination of **system + value** uniquely identifies a business identifier.

---

# 6. References

FHIR resources are connected using references.

Instead of duplicating data, one resource references another resource.

Example:

An Observation references the Patient using the subject element.

This design avoids data duplication and maintains consistency.

---

# 7. Cardinality

Cardinality defines how many times an element may appear.

Examples:

* 0..1 → optional, maximum one value
* 1..1 → mandatory
* 0..* → optional list
* 1..* → one or more values

---

# 8. Profiles

FHIR is an international standard.

Each country or organization can define implementation guides called Profiles.

Profiles specify how FHIR resources should be used in a particular context.

Example:

France uses national FHIR profiles requiring the INS for patient identification.

---

# Summary

FHIR is based on a small set of reusable concepts:

* Resources
* Primitive Data Types
* Complex Data Types
* id
* identifier
* Reference
* Cardinality
* Profiles

Understanding these concepts makes learning FHIR resources much easier.