# OpenEMR Testing: Patient Management

Manual testing of the patient management module in [OpenEMR](https://www.open-emr.org/), an open-source electronic health records system used by clinics and hospitals.

The goal of this project is to show how I approach testing a healthcare product: from risk analysis and a test plan to test cases, execution and clear bug reports.

## What's inside

| Document | What it contains |
|---|---|
| [TEST_PLAN.md](TEST_PLAN.md) | Scope, environment, approach, healthcare risks and priorities, entry and exit criteria, severity levels |
| [TEST_CASES.md](TEST_CASES.md) | 23 test cases in 6 areas with a traceability table, plus an exploratory checklist |
| [TEST_RESULTS.md](TEST_RESULTS.md) | Results of the first test run |
| [BUG_REPORTS.md](BUG_REPORTS.md) | 4 bug reports with steps, expected and actual results, impact and screenshots |
| [screenshots/](screenshots) | Evidence for every bug |

## Key findings

| ID | Bug | Severity |
|---|---|---|
| BUG-01 | A patient can be created with a date of birth in the future (age shown as "-1 month") | Major |
| BUG-02 | An invalid date of birth is silently replaced: `2020-02-30` becomes `2020-03-01`, `abc` becomes today's date | Major |
| BUG-03 | An empty form shows only red borders, with no message about what to fill in | Minor |
| BUG-04 | The "Title" label is shown in the wrong column | Trivial |

The most important risk is date of birth validation. In a medical system a wrong DOB changes the patient's age, and age drives dosages, screenings and clinical reminders. Both Major bugs let a simple typo turn into a wrong date without any warning.

What works well: names with HTML or script code are saved and shown as plain text, and the system warns about possible duplicate patients even with a different letter case or extra spaces.

## Scope

In scope: creating a patient, field validation, duplicate detection, patient search, editing demographics, basic role access.

Out of scope: billing, e-prescribing, patient portal, API, performance and security penetration testing.

## Environment

- OpenEMR 8.6.0, public demo: https://demo.openemr.io/openemr
- Google Chrome (latest), Windows 11
- Only fictional test data was used

The demo is shared and reset regularly, so test patients from this run may no longer exist. Every bug report has full steps to reproduce.

## Approach

- Risk-based: the highest healthcare risks (duplicate records, wrong DOB, wrong patient found, privacy) are tested first
- Test design techniques: equivalence partitioning, boundary values, error guessing
- Exploratory testing alongside scripted test cases
- Browser DevTools to look at console messages behind the behaviour

I used AI (Claude) to help draft and structure the documents. All bugs were reproduced and checked by me in the browser.

## Author

Volodymyr Tereshchuk, Senior QA Engineer (healthcare, fintech, banking)
[LinkedIn](https://www.linkedin.com/in/volodymyr-tereshchuk-7aa971171/) · [GitHub](https://github.com/Zeus625)
