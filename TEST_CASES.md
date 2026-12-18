# Test Cases: OpenEMR Patient Management

Related document: [TEST_PLAN.md](TEST_PLAN.md)
Environment: OpenEMR 8.6.0 public demo, Chrome (latest), Windows 11
Form: Patient → New/Search → "Search or Add Patient"

Required fields on the form (marked red): First Name, Last Name, DOB, Birth Sex.

Test data: fictional only. Use a unique last name for every run, for example `Testpatient` + date and time (`Testpatient1218a`), because the demo is shared with other users.

## Traceability

| Area from the test plan | Test cases |
|---|---|
| Creating a new patient | TC-01 – TC-03 |
| Field validation | TC-04 – TC-12 |
| Duplicate patient detection | TC-13 – TC-14 |
| Patient search | TC-15 – TC-18 |
| Viewing and editing demographics | TC-19 – TC-21 |
| Role access | TC-22 – TC-23 |

## 1. Creating a new patient

| ID | Title | Priority | Steps | Expected result |
|---|---|---|---|---|
| TC-01 | Create a patient with required fields only | High | 1. Open Patient → New/Search. 2. Enter First Name, Last Name, DOB (valid past date), Birth Sex. 3. Click "Create New Patient". | Patient is created and the patient dashboard opens. Name, DOB, age and sex are shown correctly. The patient gets an ID. |
| TC-02 | Create a patient with all main fields filled | High | 1. Fill required fields. 2. Fill Middle Name, Suffix, Preferred Name, Marital Status. 3. Open "Contact" and fill address, city, state, postal code, home and cell phone, email. 4. Click "Create New Patient". | Patient is created. All entered values are saved and shown on the dashboard and in Demographics exactly as entered. |
| TC-03 | Age is calculated correctly from DOB | High | 1. Create a patient with DOB = today minus 30 years. 2. Create a patient with DOB = today minus 30 years plus 1 day. | First patient is shown as 30 years old, second as 29. |

## 2. Field validation

| ID | Title | Priority | Steps | Expected result |
|---|---|---|---|---|
| TC-04 | Submit an empty form | High | 1. Open the form. 2. Click "Create New Patient" without filling anything. | Patient is not created. Required fields are highlighted, a clear message says what is missing. |
| TC-05 | Each required field missing in turn | High | Fill all required fields except one (repeat for First Name, Last Name, DOB, Birth Sex). Click "Create New Patient". | Patient is not created. The missing field is highlighted. |
| TC-06 | DOB in the future | High | Fill required fields, DOB = tomorrow. Click "Create New Patient". | Patient is not created, or a clear warning is shown. A future date of birth must not be saved silently. |
| TC-07 | DOB boundaries | Medium | Create patients with DOB = today (newborn) and DOB = 120 years ago. | Both are accepted. Age is shown as 0 and 120. |
| TC-08 | DOB in a wrong format | Medium | Type DOB manually: `31/31/2020`, `abc`, `2020-02-30`. | Invalid dates are rejected with a clear message. No patient is saved with a wrong or empty DOB. |
| TC-09 | Very long name | Medium | Enter 64 characters in First Name (field limit is 63), 63 characters in Last Name. | First Name accepts no more than 63 characters. The 63-character Last Name is saved and displayed in full. |
| TC-10 | Special characters and non-Latin letters in names | Medium | Create patients with names `O'Brien`, `Anna-Maria`, `José`, `Олена`. | Names are saved and displayed exactly as entered. Search finds them. |
| TC-11 | Script and HTML in a text field | High | Enter `<script>alert(1)</script>` in Preferred Name and `<b>Test</b>` in Billing Note. Save and open the dashboard. | Text is saved and displayed as plain text. No pop-up appears, no HTML is rendered. |
| TC-12 | Email and phone format | Medium | In Contact enter email `test@` and `test.com`, phone `abc123`. Save. | Invalid email and phone are rejected or flagged. Valid values (`test.patient@example.com`, `+380501234567`) are accepted. |

## 3. Duplicate patient detection

| ID | Title | Priority | Steps | Expected result |
|---|---|---|---|---|
| TC-13 | Same name and DOB as an existing patient | High | 1. Create a patient. 2. Create another patient with the same First Name, Last Name, DOB and Birth Sex. | System warns about a possible duplicate and shows the matching patient before creating a new record. |
| TC-14 | Same patient with different letter case and spaces | Medium | Create a patient `John Testpatient`, then `john  testpatient ` (lower case, extra spaces) with the same DOB. | System still detects the possible duplicate. |

## 4. Patient search

| ID | Title | Priority | Steps | Expected result |
|---|---|---|---|---|
| TC-15 | Search by last name | High | Enter the last name in the form and click "Search". | The patient is found. Results show name, DOB and ID. |
| TC-16 | Search by partial name and different case | Medium | Search by the first 3 letters of the last name, in lower case. | The patient is found. |
| TC-17 | Search from the top bar | Medium | Type the last name in "Search by any demographics" in the top bar. | The patient is found and can be opened. |
| TC-18 | Search with no results | Low | Search for a name that does not exist. | A clear "no results" message. No error. |

## 5. Viewing and editing demographics

| ID | Title | Priority | Steps | Expected result |
|---|---|---|---|---|
| TC-19 | Edit demographics and save | High | Open a patient → Demographics → Edit. Change the phone and address. Save. | Changes are saved and shown on the dashboard. Other fields are not changed. |
| TC-20 | Cancel editing | Medium | Open Edit, change the last name, leave without saving. | The old last name stays. |
| TC-21 | Clear a required field when editing | High | Open Edit, clear DOB, save. | Change is not saved. The required field is highlighted. |

## 6. Role access

| ID | Title | Priority | Steps | Expected result |
|---|---|---|---|---|
| TC-22 | Receptionist can register and find patients | High | Log in as the receptionist demo user. Create and search a patient. | Receptionist can create, search and view demographics. |
| TC-23 | Receptionist cannot see clinical data | High | As receptionist, open a patient and try to open encounters, medical problems and prescriptions. | Access to clinical data is blocked or limited according to the role. |

## Checklist: quick exploratory checks

- [ ] Required fields are clearly marked before submitting
- [ ] Error messages are clear and tell the user how to fix the problem
- [ ] Tab order on the form goes field by field in a logical order
- [ ] Date picker for DOB opens and sets the date correctly
- [ ] Collapsed sections (Contact, Choices, Employer…) open and keep entered data
- [ ] Double click on "Create New Patient" does not create two patients
- [ ] Browser Back after creating a patient does not create a duplicate
- [ ] Leading and trailing spaces in names are trimmed
- [ ] The form works the same in Chrome and Firefox
- [ ] Page layout is not broken at 125% and 150% browser zoom
