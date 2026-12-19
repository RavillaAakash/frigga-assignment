# Test Plan — CodeZero AI IDE (`frigga.code0`)

## 1. Document Info

| Field | Details |
| :--- | :--- |
| **Product Under Test** | CodeZero AI IDE (VS Code Extension) |
| **Extension ID / Version** | `frigga.code0` / `2.3.5` (build `53`) |
| **Publisher** | Frigga Labs (`frigga`) |
| **Reference** | https://marketplace.visualstudio.com/items?itemName=frigga.code0 and installed `README.md` / `package.json` |
| **Test Type** | Manual Functional, Negative, Boundary, Usability, Compatibility, and Basic Performance Testing |
| **Prepared By** | Junior QA Tester (mentored step by step) |
| **Date** | `2026-12-19` |
| **Status** | Approved — Ready for Test Execution (`0 / 33` executed) |

## 2. Objectives

1. Verify that `frigga.code0@2.3.5` installs, activates, and displays its expected views and commands cleanly in VS Code on Windows 11.
2. Check core user-facing workflows, settings validation, unauthenticated states, error handling, and diagnostic logging against the official documentation.
3. Evaluate basic usability (clarity of labels, naming consistency, empty states) and compatibility with existing installed extensions.
4. Clearly separate **verified results**, **blocked tests** (missing accounts, keys, or CLIs), **confirmed defects**, and **minor observations/suggestions**.

## 3. Scope

### In-Scope (Testable Without Paid Services)
- **Installation & Activation:** Marketplace identity, version check, `onStartupFinished` activation, and clean load without startup errors.
- **UI & Views:** Activity Bar icon, `Files`, `Settings`, and `Session Usage` sidebar views, editor title `Open Chat` icon.
- **Command Palette & Naming:** Visibility and titles of contributed commands (`code0.*` / `codezero.*`), context-sensitive visibility rules (`tracingDisabled` / `codegraphDisabled`).
- **Settings & Boundaries:** Default values, allowed enums, min/max boundaries, invalid input handling (`repoScanDepth`, `helperTokenBudget`, `autoUpdate`, `openrouter.showPaidModels`, `repoScanRoots`, `repoScanExclude`, `providerPaths`, `agents.diarySweep`).
- **Logging & Diagnostics:** `CodeZero` Output channel availability and useful error/status messages.
- **Unauthenticated State & Error Handling:** Behavior when clicking Sign In, Sign Out, Add Repository, OpenRouter Status, or Check for Updates without an active account/key.
- **Compatibility & Basic Responsiveness:** Co-existence with existing extensions (including `anthropic.claude-code@2.1.353`) and subjective startup/panel load time observations.

### Conditionally In-Scope (Executed Only if Prerequisites Are Available)
- **Local Git Features:** `Git Tree`, diffs, branches, stashes, and `Toggle Inline Blame` — **only on a dedicated disposable dummy Git repository**, never on real user projects.
- **Frigga Account Features:** Sign-In/Sign-Out, adding/removing/re-indexing a repository in the team graph, `Code Graph`, `Functions` trace, `Plans and Tasks`, and `Coffee` Mode prerequisites.
- **AI Chat & Providers:** Free-model OpenRouter connection/chat/disconnect, model picker behavior, and local coding-agent CLI detection (`claude`, `codex`, `copilot`, `cursor-agent`).

> Any conditional test case whose prerequisite account, key, or CLI is unavailable during execution will be marked **`BLOCKED`** with the specific reason — never skipped silently or fabricated.

### Out-of-Scope
- Paid OpenRouter model billing (`code0.openrouter.showPaidModels` remains `false`).
- Self-hosted deployment URL overrides (`code0.backendUrl`, `code0.identityUrl`, `code0.accountsUrl`) since no staging/self-hosted server is provided.
- Automated performance benchmarking, load/stress testing, or security penetration testing.
- Verifying server-side privacy/data-retention claims without direct network packet inspection.

## 4. Testing Approach

- **Manual Black-Box Testing:** Interact with CodeZero through VS Code's UI, Command Palette, and Settings just like a real user.
- **Test Design Techniques:**
  - *Positive scenarios* — verify expected behavior with valid inputs.
  - *Negative scenarios* — verify graceful handling when an account, key, repo, or valid input is missing.
  - *Boundary value analysis* — test edge values such as `repoScanDepth` (`0`, `1`, `8`, `9`) and `helperTokenBudget` (`99999`, `100000`).
  - *Usability checks* — inspect wording, spacing, empty states, and discoverability.
  - *Compatibility & responsiveness checks* — observe conflicts with other extensions and UI wait times.
- **Evidence-First Execution:** Every test case in [`test-cases.xlsx`](./test-cases.xlsx) starts as `NOT EXECUTED`. A status only changes to `PASS`, `FAIL`, or `BLOCKED` after the tester runs the steps and confirms the actual result.

## 5. Prerequisites

- Windows 11 PC with VS Code `>= 1.90.0` (tested on `1.149.1`).
- `frigga.code0@2.3.5` installed from the official Marketplace.
- Internet access for Marketplace/update checks and optional authentication.
- A small **disposable dummy Git repository** (e.g., created with `git init` and 1–2 harmless text files) for safe local Git / repository testing.
- Optional: a Frigga account in an organization, a free OpenRouter account/key, or a signed-in local agent CLI.

## 6. Test Environment

Full details are maintained in [`environment-report.md`](./environment-report.md):
- **OS:** Windows 11 (`26H2`, build `26300.10248`)
- **VS Code:** `1.149.1` (`x64`)
- **Git:** `2.56.1.windows.2`
- **Extension:** `frigga.code0@2.3.5` (build `53`)

## 7. Assumptions & Constraints

- Testing is performed on a single Windows 11 machine; results should not be generalized to macOS or Linux without separate testing.
- All logins, API keys, and OAuth steps are performed **manually by the tester**. No credentials are stored in this repository.
- Destructive Git operations (rebase, hard reset, force push) will not be run against real repositories.
- Documentation references (`README.md` and `package.json`) describe intended behavior; mismatches found in the UI will be evaluated carefully before logging as bugs.

## 8. Risks & Mitigations

| Risk | Impact | Mitigation |
| :--- | :--- | :--- |
| No Frigga account, OpenRouter account, or CLI login available | Several core AI/team features cannot be executed | Keep those cases in the suite and mark them `BLOCKED` with the exact reason. |
| Background auto-update (`code0.autoUpdate` defaults to `on`) installs a newer version mid-testing | Results could mix two versions | Record version `2.3.5` in the Environment Report; note any update prompt or version change immediately. |
| Free OpenRouter daily rate limits | AI chat tests may fail after repeated tool calls | Use short test prompts and record rate-limit errors accurately rather than misreporting them as crashes. |
| Accidental changes to real code during Git/agent tests | Data loss or unwanted commits | Use a dedicated dummy Git repo with sample files. |
| Accidentally exposing secrets in screenshots or logs | Security/privacy leak | Blur or crop personal emails, tokens, and keys before saving screenshots. |

## 9. Exit Criteria

Testing is complete when:
1. All **33** manual test cases in [`test-cases.xlsx`](./test-cases.xlsx) have been either executed (`PASS`/`FAIL`) or explicitly marked `BLOCKED` with a clear reason.
2. Every genuine, reproducible defect has a completed bug report using [`bug-report-template.md`](./bug-report-template.md) with reproduction steps and evidence.
3. Minor UI/copy suggestions are separated clearly from confirmed defects.
4. `execution-report.md`, `final-report.md`, `usage-reflection.md`, and `README.md` match the actual test counts and contain zero fabricated results or exposed secrets.
