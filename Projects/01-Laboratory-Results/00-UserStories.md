# User Stories

## Objective

The objective of this project is to model the exchange of laboratory test results using HL7 FHIR resources.

---

## User Stories

### US-01 – Prescribe a laboratory test

**As a** physician
**I want to** prescribe a laboratory examination
**So that** the laboratory can receive the request and perform the analysis.

---

### US-02 – Register the patient

**As a** laboratory technician
**I want to** identify the patient before collecting the specimen
**So that** the laboratory result is associated with the correct patient.

---

### US-03 – Collect the specimen

**As a** laboratory technician
**I want to** collect a blood specimen
**So that** the requested laboratory tests can be performed.

---

### US-04 – Record laboratory results

**As a** laboratory technician
**I want to** record the laboratory observations
**So that** the results are available for validation.

---

### US-05 – Validate the laboratory report

**As a** laboratory biologist
**I want to** validate the laboratory results
**So that** an official laboratory report can be issued.

---

### US-06 – Review laboratory results

**As a** physician
**I want to** review the validated laboratory report
**So that** I can make an appropriate clinical decision.

---

## Expected Outcome

The project demonstrates how a laboratory workflow can be represented using HL7 FHIR resources, from the medical prescription to the final laboratory report.
