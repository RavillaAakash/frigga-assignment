# CodeZero AI IDE (`frigga.code0`) — QA Assessment

Manual software testing and quality assurance assessment for the **CodeZero AI IDE** VS Code extension (`frigga.code0`, version `2.3.5`, build `53`) by Frigga Labs.

> **Current Status:** Phases 1–4 are complete (**setup, product understanding, test plan, and 33 manual test cases**). **Phase 5 (manual test execution) is currently pending: `0 / 33` executed (`33 NOT EXECUTED`).** No test results, bugs, or screenshots have been fabricated.

## Project Objective

Evaluate the installation, activation, UI, commands, settings validation, error handling, usability, compatibility, and documentation alignment of the actual `frigga.code0` VS Code extension on Windows 11, using transparent, reproducible manual QA practices.

- **Official Marketplace Listing:** https://marketplace.visualstudio.com/items?itemName=frigga.code0
- **Product Source Reference:** https://github.com/frigga-cloud/code-zero.git

## Files in This Repository

All assessment files are stored directly in this single main folder for easy browsing (no empty subfolders):

| File | Purpose | Current Status |
| :--- | :--- | :--- |
| [`environment-report.md`](./environment-report.md) | Verified Windows 11, VS Code, Git, and `frigga.code0@2.3.5` baseline | Complete (CPU/RAM pending tester note) |
| [`test-plan.md`](./test-plan.md) | Scope, objectives, methodology, risks, and exit criteria | Complete |
| [`test-cases.xlsx`](./test-cases.xlsx) | 33 manual test cases with dropdowns, filters, and live Summary formulas | Complete (`33 NOT EXECUTED`) |
| [`bug-report-template.md`](./bug-report-template.md) | Standard bug report format (bugs separated from observations) | Ready for Phase 6 |
| [`execution-report.md`](./execution-report.md) | Live execution tracker and observation log | In Progress (`0 / 33` executed) |
| [`usage-reflection.md`](./usage-reflection.md) | Honest disclosure of actual AI tools used during the assessment | Complete (updated as work continues) |
| [`final-report.md`](./final-report.md) | Summary report (interim snapshot until execution finishes) | Interim Draft |
| [`.gitignore`](./.gitignore) | Prevents committing secrets, temp Office lock files, and OS junk | Complete |

## Test Suite Breakdown (`test-cases.xlsx`)

- **Total Test Cases:** `33`
- **By Type:** `Positive` (`20`), `Negative` (`8`), `Boundary` (`2`), `Usability` (`1`), `Compatibility` (`1`), `Performance` (`1`)
- **By Priority:** `High` (`14`), `Medium` (`16`), `Low` (`3`)
- **Execution Status:** `NOT EXECUTED` (`33`), `PASS` (`0`), `FAIL` (`0`), `BLOCKED` (`0`)

## Setup Instructions (To Reproduce)

1. Use **Windows 11** with **VS Code `1.90.0` or newer** (tested setup: VS Code `1.149.1`, `x64`).
2. Install the official extension from VS Code Extensions (`Ctrl + Shift + X`) by searching **`frigga.code0`**, or run:
   ```powershell
   code --install-extension frigga.code0
   ```
3. Verify the installed version (`code --list-extensions --show-versions` → `frigga.code0@2.3.5`).
4. Open [`test-cases.xlsx`](./test-cases.xlsx) to execute tests step by step and record real outcomes (`PASS`, `FAIL`, or `BLOCKED`).
5. Use a **disposable dummy Git repository** for local Git tests (`TC-023`–`TC-025`, `TC-027`). Do not run tests against production repositories, and never commit passwords, tokens, or API keys.

## Known Limitations

- Testing is planned on a single **Windows 11** machine (not yet tested on macOS or Linux).
- Some test cases depend on external accounts or local CLIs (Frigga account, free OpenRouter account, or coding-agent CLIs) and will be marked **`BLOCKED`** honestly if those prerequisites are not connected during execution.
- Paid OpenRouter models and self-hosted backend URL overrides are out of scope.
