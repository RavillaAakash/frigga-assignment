# Test Execution Report

> **Status:** Not yet started (`0 / 33` executed). This file tracks real outcomes only — no results have been fabricated.

## 1. Execution Summary

| Metric | Count |
| :--- | :--- |
| **Total Test Cases** | `33` |
| **Executed** | `0` |
| **PASS** | `0` |
| **FAIL** | `0` |
| **BLOCKED** | `0` |
| **NOT EXECUTED** | `33` |
| **Confirmed Defects Logged** | `0` |

## 2. Execution Log

Update each row in both this file and [`test-cases.xlsx`](./test-cases.xlsx) only **after** executing the test manually and observing the actual result.

| Test Case Range | Area | Status | Notes |
| :--- | :--- | :--- | :--- |
| `TC-001` – `TC-003` | Installation, Activation & Compatibility | `NOT EXECUTED` | Next up: `TC-001` metadata check in VS Code Extensions UI |
| `TC-004` – `TC-007` | UI & Sidebar Views | `NOT EXECUTED` | Activity Bar, `Files`, `Settings`, `Session Usage`, `Open Chat` |
| `TC-008` – `TC-010` | Command Palette & Usability | `NOT EXECUTED` | Includes `CodeZero:` vs `Code Zero:` check |
| `TC-011` – `TC-015` | Settings & Boundary Validation | `NOT EXECUTED` | Defaults, min/max boundaries, invalid enum, missing CLI path |
| `TC-016` – `TC-018` | Diagnostics, Updates & Performance | `NOT EXECUTED` | Output channel, Check for Updates, sidebar load observation |
| `TC-019` – `TC-022` | Unauthenticated State & Error Handling | `NOT EXECUTED` | Signed-out views, OpenRouter disconnected, Indexing Status |
| `TC-023` – `TC-025` | Local Git (`Git Tree` & Inline Blame) | `NOT EXECUTED` | Requires disposable dummy Git repo (never real projects) |
| `TC-026` – `TC-029` | Frigga Account Workflows | `NOT EXECUTED` | Requires Frigga account/org (mark `BLOCKED` if unavailable) |
| `TC-030` – `TC-033` | AI Chat, Providers & Modes | `NOT EXECUTED` | Requires OpenRouter/local CLI (and Frigga for `TC-033`) |

## 3. Preliminary Documentation Observations *(Not Confirmed Bugs)*

These items were noticed while inspecting `frigga.code0@2.3.5`'s `package.json` and `README.md` before manual UI execution. They are **observations**, not confirmed defects:

- **OBS-001 — Command prefix spacing inconsistency:** Most contributed commands in `package.json` use **`CodeZero:`** (one word), while 5 repository commands (`Add a Repository`, `Share This Window's Repositories`, `Remove a Repository`, `Re-index a Repository`, `Show Indexing Status`) use **`Code Zero:`** (two words). To be verified in the live Command Palette during `TC-009`.
- **OBS-002 — Product naming variations:** Across the Marketplace, `package.json`, and `README.md`, the extension is referenced as **`CodeZero AI IDE`**, **`CodeZero`**, **`Code0`**, and the lead agent as **`Code-Zero`**. Minor branding consistency note.

## 4. Confirmed Defects

*None logged yet. Test execution has not started.*
