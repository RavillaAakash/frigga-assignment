# Environment Report

This report records the exact software and extension setup used for the manual QA assessment of the **CodeZero AI IDE** (`frigga.code0`) VS Code extension. Recording the baseline environment helps developers reproduce any issue reported later.

## 1. System & Tools

| Component | Verified Details | Notes |
| :--- | :--- | :--- |
| **Operating System** | Windows 11 Home Single Language (26H2), Build `26300.10248` (`Microsoft Windows NT 10.0.26300.0`) | Legacy registry `ProductName` reports `Windows 10 Home Single Language`; build `22000+` identifies Windows 11. |
| **VS Code** | `1.149.1` (`x64`), commit `b26542a094470aaf60ce086474e7ff20588b3d0f` | Path: `%LOCALAPPDATA%\Programs\Microsoft VS Code\bin\code.cmd`. Meets CodeZero minimum (`^1.90.0`). |
| **Git** | `2.56.1.windows.2` | Available on `PATH`. |
| **CPU / RAM / Free Disk** | *[Pending — tester to confirm from Windows Settings -> System -> About]* | Not collected during initial environment check. |
| **Network Connection** | Active during Marketplace installation | Required for update checks, Frigga sign-in, and OpenRouter requests. |

## 2. Extension Under Test (Verified from Installed `package.json`)

| Field | Value |
| :--- | :--- |
| **Display Name** | CodeZero AI IDE |
| **Extension ID** | `frigga.code0` |
| **Publisher** | `frigga` (Frigga Labs / Frigga Cloud Labs) |
| **Marketplace URL** | https://marketplace.visualstudio.com/items?itemName=frigga.code0 |
| **Source Repository** | https://github.com/frigga-cloud/code-zero.git |
| **Installed Version** | `2.3.5` |
| **Build Number** | `53` |
| **Build Commit** | `944a9ce0d45ff3f6ec713f7a7446288a8a3c273f` |
| **Built At** | `2026-12-18T06:56:50.926Z` |
| **VS Code Engine Requirement** | `^1.90.0` |
| **Installed Size** | `20715288` bytes (~20.7 MB) |
| **Activation Event** | `onStartupFinished` |
| **Pricing** | Free (license in extension `LICENSE` file) |

## 3. External Accounts & Agent CLIs

Status at the start of Phase 5 (to be updated honestly during test execution):

| Dependency | Status | Notes |
| :--- | :--- | :--- |
| **Frigga Account & Organization** | Not yet confirmed by tester | Required for team graph, cross-repo context, Plans, and Tasks. |
| **OpenRouter Account / API Key** | Not yet confirmed by tester | Optional free path for AI Chat; key is never recorded in this repo. |
| **Claude Code VS Code Extension** | Installed: `anthropic.claude-code@2.1.353` | Updated from `2.1.340` when VS Code refreshed. CLI login status not checked. |
| **Codex / Copilot / Cursor CLIs** | Not checked | Optional agent providers supported by CodeZero. |

## 4. Other Notable Installed VS Code Extensions

Snapshot taken via `code --list-extensions --show-versions` after installing `frigga.code0@2.3.5`:

- `anthropic.claude-code@2.1.353`
- `ms-python.python@2026.14.0`, `ms-python.vscode-pylance@2026.4.1`, `ms-python.debugpy@2026.6.0`, `ms-python.vscode-python-envs@1.46.0`
- `ms-vscode.cpptools@1.35.6`, `ms-vscode.cpp-devtools@0.9.3`, `ms-vscode.cpptools-extension-pack@1.5.1`, `ms-vscode.cpptools-themes@2.0.0`
- `redhat.java@1.59.0`, `oracle.oracle-java@27.0.1`, `vscjava.vscode-java-pack@0.31.2026101207`, `vmware.vscode-spring-boot@2.5.0`
- `redhat.vscode-xml@0.31.0` (updated from `0.30.0` during VS Code refresh)
- Utilities: `gruntfuggly.todo-tree@0.0.226`, `mechatroner.rainbow-csv@3.24.1`, `oderwat.indent-rainbow@8.4.0`, `ritwickdey.liveserver@5.7.10`, `shardulm94.trailing-spaces@0.4.4`, `streetsidesoftware.code-spell-checker@4.10.0`
- *(Plus related Java/Spring/C++ pack sub-extensions installed alongside the packs above.)*

> **Security Note:** Never store passwords, API keys, OAuth tokens, one-time codes, personal usernames, or email addresses in this report.

## 5. Date Recorded

- **Initial setup verified:** `2026-12-19`
- **Last updated:** `2026-12-19`
