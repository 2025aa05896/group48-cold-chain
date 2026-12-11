# Phase I rubric and deliverable traceability

The supplied brief assigns 10 marks: problem/use cases (1), architecture/design (2), core implementation (4), initial testing/evidence (1), and individual contribution/video (2). This page describes the evidence included in the repository and distinguishes team-reported evidence from local software logs.

| Criterion | Evidence | Status |
|---|---|---|
| Problem definition and use cases (1) | `01-Database-and-Workflow/DESIGN.md` and the report: target user, scope, measurable objectives, five use cases, boundaries, and Phase II direction. | Prepared. The team reports instructor scope confirmation; no separate approval artifact is stored in this repository. |
| Architecture and design (2) | Architecture and dialogue-flow diagrams, intent examples, state/data model, module interfaces, technology choices, and the report's architecture section. | Prepared. Both CLI and Streamlit interfaces are part of the current implementation. |
| Core implementation (4) | CLI, Streamlit chat, deterministic intent/slot handling, SQLite storage, excursion quarantine, disposition gate, and simulated release. | Implemented. Setup commands for the current folder layout are in the root `README.md`. |
| Initial tests and evidence (1) | `03-Testing-Deployment-and-Docs/TESTS.md`, test suite, captured test/CLI logs, and the report screenshots. | The checked-in text logs are local runs. The team supplied JupyterLab screenshots as Prayogshala evidence; the visible RunPod proxy is disclosed in the report. The screenshots show a flat root-level workspace, while the current repository has app and tests in `02/` and `03/`; they document behavior but do not verify that exact current folder layout. They do not establish food-safety validity or user-study results. |
| Individual contribution and video (2) | `CONTRIBUTIONS.md`, report appendices, repository commits, supplied 17:39 Stream recording, and the actual intervals in `evidence/demo_outline.md`. | Three active contributors have recorded work, commits, and video intervals. The team reports that the instructor accepted Vinnakota Alekhya's N/A exception. The assignment text requires four people with technical work, so the exception remains a possible individual-mark risk and is stated openly. |

## Submission checks

| Brief requirement | Repository evidence/status |
|---|---|
| Final report PDF named `Group_[ID]_A1_PhaseI_Report.pdf` | `03-Testing-Deployment-and-Docs/report/Group_48_A1_PhaseI_Report.pdf`; contains the team identities, supplied timestamps, report content, and screenshots. |
| GitHub URL, readable commit history, and phase tag | Root `README.md` and report contain the repository URL. The `assignment-1` tag is intended to identify the corrected Phase I snapshot. |
| Microsoft Stream URL and access | `03-Testing-Deployment-and-Docs/STREAM_LINK.txt`; team reports anyone with the link can play the 17:39 recording. |
| Four-person contribution matrix and evidence | `CONTRIBUTIONS.md` and report appendix list all four identities, commits/work evidence, intervals, typed signatures/date, and the reported N/A exception. |
| Prayogshala evidence screenshots | Included in the report from team-supplied JupyterLab screenshots; the RunPod proxy is visible and disclosed. Original screenshots are not stored separately in this repository. |
| Setup, dependencies, tests, limitations, safe environment example | Root `README.md`, `02-Conversation-and-Interfaces/requirements.txt`, `01-Database-and-Workflow/.env.example`, and `TESTS.md`. |
| AI-assistance disclosure | `AI_USAGE.md` and the report. |

The assignment uses “coordinator” in the Group 48 topic name for the cold-chain assistant. The team reports that a separate team coordinator position was not required by its instructor.
