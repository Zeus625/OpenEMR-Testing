# Test Plan: OpenEMR Patient Management

| | |
|---|---|
| Product | OpenEMR (open-source electronic health records system) |
| Version | 8.6.0, public demo |
| Module | Patient management: registration, search, demographics |
| Author | Volodymyr Tereshchuk |
| Status | Draft v1.0 |

## 1. Goal

Check that front-desk and clinical staff can register a new patient, find them and keep their demographic data correct. In a healthcare system this is the starting point for everything else: appointments, encounters, prescriptions and billing all depend on the right patient record.

## 2. Scope

In scope:
- Creating a new patient (required fields, data formats, saving)
- Field validation: names, date of birth, sex, phone, email, address
- Duplicate patient detection
- Patient search by name, date of birth and patient ID
- Viewing and editing demographics
- Basic role access: what the receptionist role can and cannot do compared to admin

Out of scope:
- Billing, insurance claims, e-prescribing
- Patient portal
- API (FHIR/REST)
- Performance, load and security penetration testing
- Mobile layouts

## 3. Test environment

- URL: https://demo.openemr.io/openemr (public demo, shared with other users)
- Users: admin and receptionist demo accounts
- Browsers: Google Chrome (latest), Mozilla Firefox (latest)
- OS: Windows 11

Limitations: the demo is reset regularly and shared by everyone, so test data can disappear or be changed by others. Every bug report includes full steps to reproduce. Only fictional data is used, never real personal data.

## 4. Approach

- Functional testing of the main flows: create, search, view, edit
- Negative and boundary testing of input fields (empty, too long, wrong format, special characters, dates in the future or far in the past)
- Exploratory sessions of 30 to 45 minutes, focused on one area each
- Basic role-based access checks
- UI and usability checks: error messages are clear, required fields are marked, data is shown correctly after saving

Test design techniques: equivalence partitioning, boundary value analysis, error guessing.

## 5. Risks and priorities

| Risk | Why it matters | Priority |
|---|---|---|
| Duplicate patient records | Medical history splits between two records, a doctor may miss allergies or past treatment | High |
| Wrong date of birth or age | Wrong dosages, wrong screenings, patient mix-ups | High |
| Patient not found by search | Staff create a duplicate or treat the wrong patient | High |
| Data lost or changed on edit | Incorrect records, legal and safety issues | High |
| A role sees or changes data it shouldn't | Privacy breach (patient data is protected by law) | High |
| Unclear validation messages | Staff make input mistakes and lose time | Medium |

High priority areas are tested first and in more depth.

## 6. Entry and exit criteria

Entry: the demo is available, test users can log in, test cases are reviewed.

Exit:
- All high priority test cases executed
- No open Critical or Major defects without a documented reason
- Test summary written with results and open risks

## 7. Defect severity

| Severity | Meaning | Example |
|---|---|---|
| Critical | Patient safety or data loss, no workaround | Edits to one patient are saved to another patient |
| Major | Main flow broken or wrong data saved | Patient with valid data cannot be saved |
| Minor | Feature works, but with a problem that has a workaround | Search ignores the middle name |
| Trivial | Cosmetic issue | Typo in a field label |

## 8. Deliverables

- This test plan
- Test cases and checklist, each linked to an area from section 2 (traceability)
- Bug reports with steps, expected and actual results, screenshots
- Short test summary report
