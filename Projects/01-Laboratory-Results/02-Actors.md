# Actors

## Business Actors

| Actor | Role |
|--------|------|
| Patient | Receives healthcare services and laboratory examinations. |
| Physician | Prescribes laboratory tests and reviews the results. |
| Laboratory Technician | Performs the biological analyses. |
| Biologist | Validates the laboratory results. |
| Hospital | Receives and stores laboratory reports. |

---

## Information Systems

| System | Purpose |
|---------|---------|
| Electronic Medical Record (EMR) | Used by the physician to manage patient information and create prescriptions. |
| Laboratory Information System (LIS) | Manages laboratory requests and produces laboratory results. |
| FHIR Server | Exchanges standardized healthcare information. |
| Hospital Information System (HIS) | Stores clinical information and laboratory reports. |

---

## Data Producers

- EMR → ServiceRequest
- LIS → Observation
- LIS → DiagnosticReport
- Hospital → Encounter
- Identity Management System → Patient

---

## Data Consumers

- Physician
- Hospital Information System
- Patient Portal
- Clinical Decision Support
- AI Assistant (LLM)