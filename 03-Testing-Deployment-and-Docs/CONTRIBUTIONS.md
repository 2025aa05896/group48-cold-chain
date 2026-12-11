# Group 48 contribution record and declaration

We record our repository commits, supplied recording intervals, and identities below. The technical challenge summaries describe the implementation visible in the cited files.

| Person | Registration number | Technical work and repository evidence | Demonstrated component | Technical challenge and resolution | Stream interval |
|---|---|---|---|---|---|
| Radeesh P | 2025AA05896 | Database and workflow in `01-Database-and-Workflow/coldchain.py`; design in `DESIGN.md`; commits `ba897a5`, `f949deb`. | Batch history, excursion quarantine, disposition gate, and simulated release. | Challenge: keep records consistent through readings and decisions. Resolution: persist events in SQLite, quarantine excursions, and require a `RELEASE` disposition before simulated release. | 00:00-07:40; 17:10-17:39 |
| AV Amruta | 2025AA05944 | Conversation handling and interfaces in `02-Conversation-and-Interfaces/coldchain.py`, `cli.py`, and `app.py`; commit `0eec4ad`. | Streamlit batch creation, temperature entry, and status views; multi-turn slot handling. | Challenge: retain known values across incomplete turns. Resolution: persist pending slots and active-batch context, ask only for missing fields, and use one dialogue manager in both interfaces. | 07:40-13:05 |
| Soochan Kumar | 2025AA05507 | Tests and documentation in `03-Testing-Deployment-and-Docs/tests/test_coldchain.py`, `TESTS.md`, and `evidence/`; commit `885290b`. | 14-test run and CLI test scenarios. | Challenge: make success and failure behavior repeatable. Resolution: use 14 unittest cases with temporary databases and capture CLI scenarios separately. | 13:05-17:10 |
| Vinnakota Alekhya | 2025AA05229 | N/A; no technical contribution or commit. | N/A; no technical demonstration. | N/A; no technical challenge or resolution to report. | N/A; no video participation |

Our supplied intervals span the reported 17:39 recording. We report that the recording link is accessible to anyone with the link; the canonical link is in `STREAM_LINK.txt`.

## Typed signatures and date

| Name | Typed signature | Date |
|---|---|---|
| Radeesh P | Radeesh P | 11 December 2026 |
| AV Amruta | AV Amruta | 11 December 2026 |
| SOOCHAN KUMAR . | SOOCHAN KUMAR . | 11 December 2026 |
| Vinnakota Alekhya | N/A | N/A |

We confirm that the declaration reflects information supplied by our group.
