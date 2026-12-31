# BlueBite — QA Testing Portfolio

Manual QA and technical documentation for a Flutter-based food ordering application.

**Tester:** Mickael Ravelino  
**Role:** Individual QA tester and technical documentation author  
**Testing period:** 30–31 December 2026  
**Application:** BlueBite, an existing university group project

[Application source repository](https://github.com/KHAHEL/UAS_MobPorg_Kelompok4)

## Project overview

BlueBite supports customer registration, menu browsing, cart management, simulated payments, pickup scheduling, order history, and administrative menu/stock/order management. It is built with Flutter and Dart and uses Hive for local storage. Route estimates rely on external location and routing services. Payments are simulated; no real payment processing was tested.

This repository documents my individual QA work on an existing group-developed application. It does not claim sole authorship of BlueBite.

## Test execution results

| Metric | Result |
|---|---:|
| Planned test cases | 50 |
| Passed | 48 |
| Failed | 1 |
| Blocked | 1 |
| Not run | 0 |
| Attempted | 50 (100%) |
| Pass rate (Pass / (Pass + Fail)) | 97.96% |
| Open functional defects | 1 |
| Resolved environment issues | 5 |

Results are taken from the completed manual test workbook. The blocked test is excluded from the pass-rate denominator, but included in the attempted count. The results do not establish production readiness.

### Key findings

- **BUG-001 / TC-049 — Account inaccessible after restart (High):** Previously working login credentials were rejected after relaunch, preventing access to saved order history. The root cause is unconfirmed; the issue remains open.
- **TC-025 — Stale-price validation (Blocked):** Switching accounts cleared the cart before checkout could be attempted using the old price.
- The remaining 48 scenarios are recorded as Pass, including payment simulation, pickup limits, stock handling, and checkout when route estimation fails.

## Test approach and scope

- Functional manual testing: positive, negative, and boundary cases.
- End-to-end customer ordering and admin order-management flows.
- Validation of shared stock across spice variants, stock restoration after cancellation, basic UI readability, and resilience to route-estimation errors.
- Evidence-based defect reporting with expected/actual results and reproduction steps.

Real payments, cross-device synchronization, production security, and load testing are outside the scope. Current rerun results for the full `flutter analyze` and `flutter test` are not documented.

## Test environment

The workbook records Samsung Galaxy A54 / Android 16, Flutter 3.47.0 / Dart 3.13.0, and reference commit `b3e8248`. The environment setup was documented for a Debug build using JDK 21, Gradle 8.14.4, AGP 8.11.1, Kotlin 2.2.21, and NDK 28.2.13676358. Actual runtime on individual test cases should be confirmed if the execution environment changed.

## Repository contents

| Document | Purpose |
|---|---|
| [Test Plan](BlueBite_Test_Plan.md) | Scope, approach, environment, criteria, and execution follow-up |
| [QA Workbook](BlueBite_QA_Test_Workbook.xlsx) | 50 test cases, actual results, execution summary, and defect log |
| [Test Summary](BlueBite_Test_Summary.md) | Final manual results, limitations, and recommendations |
| [Environment Issues](BlueBite_Environment_Issues.md) | Five resolved setup/build issues and verification |
| [User Manual](User_Manual.md) | Customer and administrator workflows in Indonesian |
| [Test Evidence](Test_Evidence/) | Screenshots referenced in the workbook |

Evidence files are named with their associated test IDs (for example, `TC-042_01.png`). Some screenshots support more than one test case; the workbook contains the references. Before publishing, remove or redact any real credentials, customer data, bank details, or QR payment codes in screenshots.

## Next steps

Investigate and retest BUG-001 on a confirmed device/build, establish a reproducible stale-price test setup for TC-025, and record current automated-test results if the scope is extended.
