# Phase I rubric and deliverable traceability

The supplied brief assigns 10 marks: problem/use cases (1), architecture/design (2), core implementation (4), initial testing/evidence (1), and individual contribution/video (2). We map the repository evidence below and distinguish group-reported evidence from local software logs.

| Criterion | Evidence | Status |
|---|---|---|
| Problem definition and use cases (1) | `01-Database-and-Workflow/DESIGN.md` and the report: target user, scope, measurable objectives, five use cases, boundaries, and Phase II direction. | Prepared. The project scope and Phase II direction follow Group 48's assignment brief. |
| Architecture and design (2) | Architecture and dialogue-flow diagrams, intent examples, state/data model, module interfaces, technology choices, and the report's architecture section. | Prepared. Both CLI and Streamlit interfaces are part of the current implementation. |
| Core implementation (4) | CLI, Streamlit chat, deterministic intent/slot handling, SQLite storage, excursion quarantine, disposition gate, and simulated release. | Implemented. Setup commands for the current folder layout are in the root `README.md`. |
| Initial tests and evidence (1) | `03-Testing-Deployment-and-Docs/TESTS.md`, test suite, captured test/CLI logs, and the report screenshots. | The checked-in text logs are local runs. We supplied JupyterLab screenshots as Prayogshala evidence; the visible RunPod proxy is disclosed in the report. The screenshots show a flat root-level workspace, while the current repository has app and tests in `02/` and `03/`; they document behavior but do not verify that exact current folder layout. They do not establish food-safety validity or user-study results. |
| Individual contribution and video (2) | `CONTRIBUTIONS.md`, report appendices, repository commits, supplied 17:39 Stream recording, and the intervals in `evidence/demo_outline.md`. | Three contributors have recorded work, commits, and video intervals. Vinnakota Alekhya is listed as N/A for contribution and video participation. |

## Submission checks

| Brief requirement | Repository evidence/status |
|---|---|
| Final report PDF named `Group_[ID]_A1_PhaseI_Report.pdf` | `03-Testing-Deployment-and-Docs/report/Group_48_A1_PhaseI_Report.pdf`; contains the team identities, supplied timestamps, report content, and screenshots. |
| GitHub URL, readable commit history, and phase tag | Root `README.md` and report contain the repository URL. The `assignment-1` tag is intended to identify the corrected Phase I snapshot. |
| Microsoft Stream URL and access | `03-Testing-Deployment-and-Docs/STREAM_LINK.txt`; we report that anyone with the link can play the 17:39 recording. |
| Four-person contribution matrix and evidence | `CONTRIBUTIONS.md` and report appendix list all four identities, commits/work evidence, intervals, typed signatures/date, and Vinnakota Alekhya's N/A status. |
| Prayogshala evidence screenshots | Included in the report from JupyterLab screenshots supplied by our group; the RunPod proxy is visible and disclosed. Original screenshots are not stored separately in this repository. |
| Setup, dependencies, tests, limitations, safe environment example | Root `README.md`, `02-Conversation-and-Interfaces/requirements.txt`, `01-Database-and-Workflow/.env.example`, and `TESTS.md`. |
| AI-assistance disclosure | `AI_USAGE.md` and the report. |
