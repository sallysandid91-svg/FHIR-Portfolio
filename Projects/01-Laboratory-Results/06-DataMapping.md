# Data Mapping

## Objective

This document maps the business data collected during the business analysis to the corresponding HL7 FHIR elements.

| Business Data                | FHIR Resource    | FHIR Element                 |
| ---------------------------- | ---------------- | ---------------------------- |
| Patient Identifier (INS)     | Patient          | identifier                   |
| Patient Last Name            | Patient          | name.family                  |
| Patient First Name           | Patient          | name.given                   |
| Date of Birth                | Patient          | birthDate                    |
| Gender                       | Patient          | gender                       |
| Laboratory Test              | ServiceRequest   | code                         |
| Request Priority             | ServiceRequest   | priority                     |
| Ordering Physician           | ServiceRequest   | requester                    |
| Blood Sample Collection Date | Specimen         | collection.collectedDateTime |
| Blood Glucose LOINC Code     | Observation      | code                         |
| Blood Glucose Value          | Observation      | valueQuantity.value          |
| Unit (g/L, mmol/L...)        | Observation      | valueQuantity.unit           |
| Result Validation Date       | DiagnosticReport | issued                       |
| Laboratory Name              | Organization     | name                         |
| Physician Name               | Practitioner     | name                         |
