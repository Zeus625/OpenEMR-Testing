# Test Run Results: OpenEMR Patient Management

Run date: 18 Dec 2026
Environment: OpenEMR 8.6.0 public demo, Chrome (latest), Windows 11, user admin
Scope of this run: high-signal test cases from [TEST_CASES.md](TEST_CASES.md)

| ID | Title | Result | Notes |
|---|---|---|---|
| TC-04 | Submit an empty form | Passed with issue | Patient not created, required fields get a red border, but no text message. See BUG-03. |
| TC-06 | DOB in the future | Failed | Patient created with DOB tomorrow, age shown as "-1 month". See BUG-01. |
| TC-08 | DOB in a wrong format | Failed | `2020-02-30` silently becomes `2020-03-01`, `abc` silently becomes today's date. See BUG-02. |
| TC-11 | Script and HTML in a text field | Passed | `<script>alert(1)</script>` and `<b>Test</b>` are saved and shown as plain text, nothing is executed or rendered. |
| TC-13 | Same name and DOB as an existing patient | Passed | A "matching patients" pop-up shows the existing patient before creating. Note: this is a warning only, the user can still create the duplicate. |
| TC-14 | Duplicate with different case and extra spaces | Passed | `script` / `  xsstestvt ` still matches the existing patient. |

Summary: 6 test cases executed, 3 passed, 1 passed with a minor issue, 2 failed. 4 bugs logged: 2 Major (both about date of birth), 1 Minor, 1 Trivial (BUG-04 found during exploratory checks).

Main risk: date of birth validation. A typo in DOB can silently create a wrong age, which affects age-based clinical logic.
