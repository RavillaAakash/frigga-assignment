# AI Tool Usage Reflection

This document transparently records which AI tools were actually used while preparing this QA assessment.

## 1. Honest Tool Disclosure

- **CodeZero (`frigga.code0@2.3.5`):** Installed on VS Code for **testing as the product under test**. It was **not** used as an AI assistant to generate the test plan, test cases, or documentation in this repository.
- **Antigravity (AI Coding/QA Mentor Assistant — powered by Gemini):** Used interactively as a step-by-step mentor to:
  - Check local Windows 11, VS Code, Git, and installed extension versions.
  - Review `frigga.code0@2.3.5`'s actual shipped `package.json` and `README.md` so no features were invented.
  - Structure the Test Plan, Environment Report, Bug Report template, and Excel test suite (`test-cases.xlsx`).
  - Explain QA concepts (boundary values, defects vs. observations, testability analysis, `.gitignore`, GitHub publishing) in beginner-friendly language.
  - Assist with Git initialization and publishing after explicit user instruction.

## 2. Example Prompts Used

- Initial structured QA mentor prompt requesting a phased manual QA assessment of `frigga.code0`, starting with environment verification and forbidding fabricated test results, bugs, screenshots, or product features.
- Sharing the official CodeZero README content to align Phase 2 product understanding with the installed build.
- Asking how to locate the assessment folder, submit the assignment professionally by email, and organize all files into one flat folder without empty subfolders.

## 3. Human Responsibility & Verification

- Every environment detail (`Windows 11 26H2`, `build 26300.10248`, `VS Code 1.149.1`, `Git 2.56.1.windows.2`, `frigga.code0@2.3.5`) was verified directly on the local machine.
- Installation of `frigga.code0@2.3.5` was performed manually by the tester and re-verified with `code --list-extensions --show-versions`.
- **No AI-generated test results or bugs were accepted or recorded.** All 33 test cases remain `NOT EXECUTED` until the tester executes them personally and confirms the real outcomes.
- Secrets, passwords, API keys, tokens, and personal emails are intentionally excluded from this repository.

## 4. What I Learned So Far

- Checking `package.json` and official docs *before* writing test cases prevents inventing features that don't exist.
- Separating **confirmed defects** from minor **usability observations** (like `CodeZero:` vs `Code Zero:` naming) keeps bug reports clear for developers.
- Marking account-gated tests clearly as conditional / `BLOCKED` is far better QA practice than guessing or faking results.
