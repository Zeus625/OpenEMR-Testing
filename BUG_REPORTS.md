# Bug Reports: OpenEMR Patient Management

Environment for all bugs: OpenEMR 8.6.0 public demo (https://demo.openemr.io/openemr), user admin, Google Chrome (latest), Windows 11.
Date found: 18 Dec 2026.
Related: [TEST_PLAN.md](TEST_PLAN.md), [TEST_CASES.md](TEST_CASES.md)

---

## BUG-01: Patient can be created with a date of birth in the future

| | |
|---|---|
| Severity | Major |
| Priority | High |
| Test case | TC-06 |
| Area | Patient registration, DOB validation |

Steps to reproduce:
1. Open Patient → New/Search.
2. Enter First Name `Future`, Last Name `Testvt1218a`, Birth Sex `Female`.
3. In DOB enter tomorrow's date (`2026-12-19`).
4. Click "Create New Patient", then "Confirm Create New Patient" in the matching patients pop-up.

Expected result: the patient is not created. A clear message says the date of birth cannot be in the future.

Actual result: the patient is created without any warning. The header shows `DOB 2026-12-19 • -1 month`. The system also shows clinical reminders (tobacco assessment) for this patient who is not born yet.

Reproduced a second time with another patient (`Test JJKMK`, Male, DOB `2026-12-25`): same result, age shown as `-1 month`.

Impact: a wrong DOB breaks age-based logic in a medical system: dosages, screenings and reminders. Staff can create such a record by a simple typo in the year.

Attachments:

![Patient created with a future DOB, age shown as -1 month](screenshots/bug01-future-dob.png)

---

## BUG-02: Invalid date of birth is silently replaced with a different date

| | |
|---|---|
| Severity | Major |
| Priority | High |
| Test case | TC-08 |
| Area | Patient registration, DOB validation |

Steps to reproduce:
1. Open Patient → New/Search.
2. Click the DOB field, close the date picker with Esc.
3. Type `2020-02-30` (30 February does not exist) and press Tab.
4. Clear the field, type `abc` and press Tab.

Expected result: the field shows a validation error and keeps the wrong value so the user can fix it. Nothing is changed automatically.

Actual result:
- `2020-02-30` is silently changed to `2020-03-01`.
- `abc` is silently changed to today's date (`2026-12-18`).
No error or warning is shown. The patient can be saved with these dates.

Additional info: the browser console shows the message `HTML5 validation disabled for form` (new.php) when the form loads, so the browser's own date checks are not used either.

Impact: a typo turns into a real but wrong date of birth. In the second case an adult patient can be saved as a newborn without the user noticing.

Attachments:

`2020-02-30` was typed, the field now shows `2020-03-01`:

![Invalid date 2020-02-30 changed to 2020-03-01](screenshots/bug02-dob-feb30.png)

`abc` was typed, the field now shows today's date `2026-12-18`:

![Text abc changed to today's date](screenshots/bug02-dob-abc.png)

---

## BUG-03: Empty form shows no message about which fields are required

| | |
|---|---|
| Severity | Minor |
| Priority | Medium |
| Test case | TC-04 |
| Area | Patient registration, usability |

Steps to reproduce:
1. Open Patient → New/Search.
2. Click "Create New Patient" without filling any field.

Expected result: the patient is not created, the missing fields are highlighted and a short text message explains what must be filled in.

Actual result: the patient is not created and four fields get a red border (First Name, Last Name, DOB, Birth Sex), but there is no text message. Users with color vision deficiency may not notice the red border at all.

Attachments:

![Empty form after clicking Create New Patient: only red borders, no message](screenshots/bug03-empty-form.png)

---

## BUG-04: "Title" label is shown in the wrong column

| | |
|---|---|
| Severity | Trivial |
| Priority | Low |
| Area | Patient registration, UI |

Steps to reproduce:
1. Open Patient → New/Search.
2. Look at the "Who" section near the top.

Expected result: the "Title:" label is in the left column, and the Title dropdown is next to it on the same row, like all other fields.

Actual result: the "Title:" label is in the right (input) column under the Active checkbox, and the Title dropdown is in the left (label) column on the next row.

Attachments:

![Title label in the wrong column, under the Active checkbox](screenshots/bug04-title-label.png)
