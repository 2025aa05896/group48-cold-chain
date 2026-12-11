# Group 48 contribution record and declaration

The repository commits, supplied recording intervals, and team-provided identities are recorded below. The technical challenge summaries describe the implementation visible in the cited files. The team reports that the instructor accepted Vinnakota Alekhya's N/A exception and confirmed that no separate team coordinator role was required.

| Person | Registration number | Technical work and repository evidence | Technical challenge and implementation approach | Stream interval |
|---|---|---|---|---|
| Radeesh P | 2025AA05896 | Database and business workflow in `01-Database-and-Workflow/coldchain.py`; design in `01-Database-and-Workflow/DESIGN.md`; commits `ba897a5` (workflow implementation), `f949deb` (role-folder rename). | Challenge: retain a consistent batch history as readings, excursions, incidents, and reviewer decisions change status. Approach: persist these records in SQLite, quarantine on an out-of-range reading, and require a `RELEASE` disposition before simulated release. | 00:00–07:40; 17:10–17:39 |
| AV Amruta | 2025AA05944 | Conversation handling and interfaces in `02-Conversation-and-Interfaces/coldchain.py`, `cli.py`, and `app.py`; commit `0eec4ad`. | Challenge: handle incomplete requests across turns without losing supplied values or asking for them again. Approach: persist pending fields and active-batch context, request only missing slots, and expose the same dialogue manager through CLI and Streamlit. | 07:40–13:05 |
| Soochan Kumar | 2025AA05507 | Unit tests and documentation in `03-Testing-Deployment-and-Docs/tests/test_coldchain.py`, `TESTS.md`, `evidence/`, and `README.md`; commit `885290b`. | Challenge: make success, failure, context carryover, and release-gate behavior repeatable. Approach: use 14 unittest cases with isolated temporary SQLite databases and capture CLI scenarios separately. | 13:05–17:10 |
| Vinnakota Alekhya | 2025AA05229 | N/A; no technical contribution or repository commit. | N/A; no technical work to report. | N/A; no video participation. |

The supplied intervals span the reported 17:39 recording. The team reports that the recording link is accessible to anyone with the link; the canonical link is in `STREAM_LINK.txt`.

## Typed signatures and date

| Name | Typed signature | Date |
|---|---|---|
| Radeesh P | Radeesh P | 11 December 2026 |
| AV Amruta | AV Amruta | 11 December 2026 |
| SOOCHAN KUMAR . | SOOCHAN KUMAR . | 11 December 2026 |
| Vinnakota Alekhya | N/A | N/A |

The declarations reflect the information supplied by the team. The written assignment asks all four people to own demonstrable technical work; the reported N/A exception is recorded honestly and may affect the individual-contribution assessment. “Coordinator” in the project topic refers to the cold-chain assistant, not a separate team position.
