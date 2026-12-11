# Recorded Microsoft Stream walkthrough index

The team reports a total recording length of 17:39 and supplied the intervals below. The individual segment boundaries have not been independently frame-checked. The link is in `../STREAM_LINK.txt`.

| Supplied interval | Presenter | Related files and explanation |
|---|---|---|
| 00:00–07:40 | Radeesh P | `01-Database-and-Workflow/coldchain.py`, `DESIGN.md`: SQLite records, batch workflow, excursion incident, quarantine, and disposition-gated simulated release. Technical challenge: keep state/history consistent through those transitions. |
| 07:40–13:05 | AV Amruta | `02-Conversation-and-Interfaces/coldchain.py`, `cli.py`, `app.py`: intent/slot handling, active-batch context, CLI and Streamlit interface. Technical challenge: retain known fields across turns while asking only for missing information. |
| 13:05–17:10 | Soochan Kumar | `03-Testing-Deployment-and-Docs/tests/test_coldchain.py`, `TESTS.md`, `evidence/`: test suite, reproducible scenarios, run instructions and limitations. Technical challenge: verify success, failure, context and release gates repeatably. |
| 17:10–17:39 | Radeesh P | Closing remarks and summary, per the team-supplied interval. |
| N/A | Vinnakota Alekhya | No presentation or technical contribution; the team reports the instructor accepted this N/A exception. |

The supplied intervals cover 00:00–17:39 without gaps. The assignment asks all four people to demonstrate technical work; the report records the instructor-reported N/A exception rather than attributing work to Alekhya.
