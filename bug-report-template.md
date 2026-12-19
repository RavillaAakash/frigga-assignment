# Bug Report Template

Copy the template below for each **genuine, reproducible defect** found during test execution. Never invent bugs, and verify the issue can be reproduced before assigning a final status.

---

## BUG-XXX: [Short, clear summary of the defect]

| Field | Details |
| :--- | :--- |
| **Bug ID** | `BUG-XXX` |
| **Title** | [What is broken + where it happens] |
| **Related Test Case** | `TC-XXX` |
| **Environment** | Windows 11 (`26H2`, build `26300.10248`), VS Code `1.149.1` (`x64`), `frigga.code0@2.3.5` (build `53`) |
| **Severity** | `[Critical / High / Medium / Low]` *(How badly does it affect the product?)* |
| **Priority** | `[P1-Urgent / P2-High / P3-Medium / P4-Low]` *(How soon should it be fixed?)* |
| **Reproducibility** | `[Always / Intermittent / Once]` |
| **Status** | `Open` *(or `Needs Verification` / `Closed`)* |
| **Reported On** | `YYYY-MM-DD` |

### Preconditions
- [e.g., VS Code open with no folder / dummy Git repo]
- [e.g., Signed out of Frigga account]

### Steps to Reproduce
1. [First exact step]
2. [Second exact step]
3. [Action that triggers the issue]

### Expected Result
[What should happen according to the official docs or standard VS Code behavior.]

### Actual Result
[What actually happened — include exact error message text if shown.]

### Evidence
- Screenshot: `[BUG-XXX-description.png]` (saved in this folder with no sensitive data exposed)
- Output Log (`View -> Output -> CodeZero`): [Attach sanitized excerpt if relevant — remove any tokens, keys, or personal emails.]

---

## Distinction: Confirmed Defect vs. Observation / Suggestion

Keep non-bug items in a separate section (inside `execution-report.md` or `final-report.md`) so developers can triage quickly:

- **Confirmed Defect (Bug):** Actual behavior clearly breaks documented functionality, throws an unexpected error, blocks a workflow, or violates a validation rule — and can be reproduced.
- **Observation / Improvement Suggestion:** The feature works, but wording, spacing, discoverability, or UX could be cleaner (for example, inconsistent naming between `CodeZero:` and `Code Zero:`).
