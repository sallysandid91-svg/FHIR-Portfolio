# FHIR Fundamentals

## Purpose

This document summarizes the fundamental concepts required to understand HL7 FHIR before studying individual resources.

The objective is not to learn every FHIR resource, but to understand how FHIR represents healthcare information and how resources are connected.

---

# 1. What is FHIR?

FHIR (Fast Healthcare Interoperability Resources) is a healthcare interoperability standard developed by HL7.

It enables healthcare information systems to exchange clinical data using modern web technologies such as REST APIs, JSON and XML.

FHIR organizes healthcare information into reusable resources.

Examples of resources:

- Patient
- Practitioner
- Organization
- Encounter
- ServiceRequest
- Specimen
- Observation
- DiagnosticReport

Each resource represents a business concept.

---

# 2. FHIR Resource Structure

Every FHIR resource follows the same general structure.

Example:

```json
{
  "resourceType": "Patient",
  "id": "12345"
}
```

A resource generally contains:

- resourceType
- id
- attributes
- references to other resources

FHIR resources are connected together using references.

---

# 3. Primitive Data Types

Primitive types contain a single value.

Common primitive types used in this project:

| Type | Description | Example |
|------|-------------|----------|
| id | Logical identifier | patient-001 |
| string | Text | John |
| boolean | True / False | true |
| integer | Integer value | 10 |
| decimal | Decimal value | 7.5 |
| date | Date only | 2025-07-15 |
| dateTime | Date and time | 2025-07-15T10:30:00Z |
| uri | URI | http://hospital.org |

---

## id

### Purpose

Logical identifier assigned by the FHIR server.

### Example

```json
"id": "patient-001"
```

### Characteristics

- Unique inside one FHIR server
- Automatically generated or assigned by the server
- Used in REST URLs

Example:

```
GET /Patient/patient-001
```

### id vs Identifier

id identifies the resource.

Identifier identifies the real-world entity.

---

# 4. Complex Data Types

Complex types are reusable structures composed of multiple fields.

The most important complex types for this project are:

- Identifier
- Reference
- HumanName
- Address
- ContactPoint
- Coding
- CodeableConcept
- Quantity
- Period
- Attachment

These data types are reused by many FHIR resources.

---

## Identifier

### Purpose

Represents a real-world identifier.

Examples:

- National Identifier
- Medical Record Number
- Passport Number
- Insurance Number

Example:

```json
{
  "identifier": [
    {
      "system": "http://hospital.org/mrn",
      "value": "MRN123456"
    }
  ]
}
```

### Main fields

- system
- value
- use
- type

### Summary

Identifier identifies a real-world object, not the FHIR resource.

---

## Reference

### Purpose

Creates relationships between FHIR resources.

Example:

```json
{
  "subject": {
    "reference": "Patient/patient-001"
  }
}
```

Reference means:

"This resource points to another resource."

### Common reference fields

- subject
- performer
- encounter
- specimen
- basedOn

### Why Reference?

Instead of duplicating patient information inside every resource, FHIR links resources together.

Example:

```
Observation

↓

Patient
```

---

## HumanName

### Purpose

Represents a person's name.

FHIR does not store names as a simple string because a person may have:

- multiple first names
- multiple family names
- prefixes
- suffixes
- official names
- maiden names

Example:

```json
{
  "name": [
    {
      "use": "official",
      "family": "Dupont",
      "given": [
        "Marie",
        "Claire"
      ]
    }
  ]
}
```

Main fields:

- use
- family
- given
- prefix
- suffix
- period

Used by:

- Patient
- Practitioner
- RelatedPerson

---

## Address

Stores structured addresses.

Example:

```json
{
  "address": [
    {
      "line": ["15 Main Street"],
      "city": "Paris",
      "postalCode": "75001",
      "country": "France"
    }
  ]
}
```

---

## ContactPoint

Represents communication details.

Example:

```json
{
  "telecom": [
    {
      "system": "phone",
      "value": "+33123456789"
    }
  ]
}
```

Possible systems:

- phone
- email
- fax
- pager
- url

---

## Coding

Represents one code from one terminology.

Example:

```json
{
  "system": "http://loinc.org",
  "code": "718-7",
  "display": "Hemoglobin"
}
```

---

## CodeableConcept

Represents a clinical concept.

A CodeableConcept contains one or more Coding elements.

Example:

```json
{
  "code": {
    "coding": [
      {
        "system": "http://loinc.org",
        "code": "718-7",
        "display": "Hemoglobin"
      }
    ]
  }
}
```

---

## Quantity

Represents a measured value.

Example:

```json
{
  "value": 13.2,
  "unit": "g/dL"
}
```

---

## Period

Represents a time interval.

Example:

```json
{
  "start": "2025-01-01",
  "end": "2025-12-31"
}
```

---

## Attachment

Represents binary content.

Examples:

- PDF report
- Medical image
- Photo

Example:

```json
{
  "contentType": "application/pdf",
  "url": "https://hospital.org/report.pdf"
}
```

---

# 5. References Between Resources

FHIR resources are connected through Reference.

Laboratory workflow example:

```
Patient
      │
      ▼
Encounter
      │
      ▼
ServiceRequest
      │
      ▼
Specimen
      │
      ▼
Observation
      │
      ▼
DiagnosticReport
```

Each resource references another resource instead of duplicating data.

---

# 6. Why Generic Names?

FHIR uses generic names to maximize resource reuse.

Examples:

Instead of:

```
patient
```

FHIR uses:

```
subject
```

because the subject may be:

- Patient
- Practitioner
- Group
- Device
- Location

Instead of:

```
doctor
```

FHIR uses:

```
performer
```

because the performer may be:

- Practitioner
- Organization
- Care Team
- Device

Using generic names makes FHIR reusable across many healthcare scenarios.

---

# 7. Summary

FHIR is based on four fundamental ideas:

1. Resources represent business concepts.
2. Primitive types store simple values.
3. Complex types store reusable structures.
4. References connect resources together.

Understanding these concepts makes it much easier to study individual FHIR resources.