# Information Model

## Business Concepts

| Concept | Description |
|----------|-------------|
| Patient | Person receiving healthcare services. |
| Encounter | A consultation or hospital stay during which care is provided. |
| Practitioner | Healthcare professional involved in patient care. |
| Organization | Healthcare organization such as a hospital, clinic or laboratory. |
| ServiceRequest | Request for a laboratory examination. |
| Specimen | Biological sample collected for analysis. |
| Observation | Laboratory result produced from the analysis. |
| DiagnosticReport | Final report containing one or more laboratory observations. |

---

## Relationships

Patient ---- participates in ----> Encounter

Practitioner ---- performs ----> Encounter

Practitioner ---- requests ----> ServiceRequest

Organization ---- employs ----> Practitioner

ServiceRequest ---- requests ----> Specimen

Specimen ---- produces ----> Observation

DiagnosticReport ---- contains ----> Observation

Observation ---- belongs to ----> Patient# Information Model