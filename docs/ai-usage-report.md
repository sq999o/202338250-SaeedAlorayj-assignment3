# Assignment 3 — Advanced Functionality
## Supplement to the original AI usage report

**Saeed ALORAYJ · 202338250 · SWE 363**  
Original work: 20 November 2026 · Supplement prepared: 13 December 2026

The [original report](https://github.com/sq999o/202338250-SaeedAlorayj-assignment3/blob/145f3003db0e913ef5db40c53d8d1b09db33b6c5/docs/ai-usage-report.md) identified ChatGPT (Codex) and its contributions. It did not include the formal declaration. This supplement records the scope of assistance retrospectively. It does not establish what was uploaded to Blackboard or when.

## Tools and scope

ChatGPT (Codex) proposed the GitHub repository browser, generated the implementation, adapted the Assignment 2 portfolio, wrote documentation, ran automated checks, and helped publish the work to GitHub. The recorded user steps included supplying the assignment, connecting GitHub, creating the repository and requesting verification. The available record does not establish independent student code edits. The original conversation did not identify the exact model version for each November action.

## Usage log

| ID | Tool | Date | Purpose and files | Change and verification |
| --- | --- | --- | --- | --- |
| C01 | ChatGPT (Codex) | 2026-11-20 | Assignment 3 development and GitHub publication | The archived conversation covers the requirements, setup, upload and review on pages 1–8. Page 9 closes that exchange and begins Assignment 4. |
| A01 | ChatGPT (Codex) | 2026-11-20 | index.html, css/styles.css, js/repositories.js | Added GitHub loading, error recovery, language filtering, sorting and saved preferences. Controlled browser checks covered retry and reloading. |
| A02 | ChatGPT (Codex) | 2026-11-20 | README.md and docs/ | Documented configuration, API flow and AI use. The original report is preserved in this snapshot. |
| A03 | ChatGPT (Codex) | 2026-11-20 | js/script.js, index.html, css/styles.css and README.md | Added an expandable visit timer. Verified timer display and tested existing search, theme and contact behavior. |
| A04 | ChatGPT (Codex) | 2026-11-20 | docs/technical-documentation.md and full project | Recorded tests and performance limits. The GitHub tree was checked against the project files. |
| A05 | ChatGPT (Codex) | 2026-12-13 | Supplement and private evidence assembly | Compared the original disclosure with repository history, recovered an archived PDF and packaged the November Git snapshots. The archived November conversation predates this disclosure work. |
| A06 | ChatGPT (Codex) | 2026-12-13 | Disclosure revision and evidence index | Checked the feedback, revised the supplement and verified the archived conversation and four Git snapshots. |
| A07 | ChatGPT (Codex) | 2026-12-13 | Final disclosure | Recorded the student’s confirmation about the original work and checked the report against the correction branch. |

## Benefits, challenges and verification

AI helped connect several features through one in-memory list and test failure cases. The original browser could not connect directly to GitHub. A separate request returned live data, and a later browser check displayed six real records via a test relay. Simulated responses covered HTTP 503 and empty results. The recorded Lighthouse score of 100 was local with the API unavailable. The earlier report omitted the formal declaration during the documentation rewrite. The November commits also lacked individual AI credit lines. The history is preserved for review.

## Learning outcomes and responsible use

The application keeps fetched repositories in memory and stores only the selected language, sort order and theme in localStorage. Filtering before sorting limits the operation to matching projects. Checking response.ok handles HTTP errors that do not reject the fetch promise. The finally block clears the timeout after either success or failure.

The checks described above were AI-assisted. The December correction concerns documentation and evidence only. GitHub Copilot and Cursor appeared as recommendations in the original report. Only ChatGPT was reported as used.

## AI declaration

**Saeed ALORAYJ · Student ID 202338250 · Confirmed 13 December 2026**

This declaration covers the original Assignment 3 work completed on 20 November. I reviewed the code and evidence and confirm that C01 was the only AI conversation used to complete that work. Later AI assistance in preparing this correction is disclosed separately above.

> I declare that this report and the attached evidence document all of my AI use in this assignment, with complete and unedited conversations, and that I understand and can explain all the code I submitted. I understand that undeclared AI use or a false declaration will be treated as plagiarism according to KFUPM regulations.
