# Concept Mapping

## Objective

This document maps the business concepts identified during the analysis phase to the corresponding HL7 FHIR resources.

| Business Concept        | FHIR Resource    | Justification                                                                     |
| ----------------------- | ---------------- | --------------------------------------------------------------------------------- |
| Patient                 | Patient          | Represents the person receiving healthcare services.                              |
| Physician               | Practitioner     | Represents the healthcare professional involved in patient care.                  |
| Laboratory              | Organization     | Represents the laboratory performing the biological analysis.                     |
| Consultation            | Encounter        | Represents the patient consultation during which care is provided.                |
| Laboratory Test Request | ServiceRequest   | Represents the physician's request for a laboratory examination.                  |
| Blood Sample            | Specimen         | Represents the biological sample collected for laboratory testing.                |
| Laboratory Result       | Observation      | Represents a single laboratory test result.                                       |
| Laboratory Report       | DiagnosticReport | Represents the final laboratory report containing one or more laboratory results. |
