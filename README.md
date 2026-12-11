# Group 48: Food Cold-Chain Excursion and Batch Quarantine

Phase I conversational AI prototype for the Group 48 topic in AIMLCZG521. It records synthetic batch-temperature readings, identifies excursions, quarantines affected batches, and gates simulated release on a recorded disposition.

The temperature ranges are classroom inputs, not food-safety standards. The prototype does not connect to sensors, notify staff, authenticate reviewers, or move physical inventory.

## Features

- SQLite persistence for batches, readings, incidents, dispositions, and conversation context.
- CLI and Streamlit chat interfaces using the same deterministic pattern-based dialogue manager.
- Multi-turn collection of missing fields and active-batch context.
- Excursion detection, quarantine, disposition handling, and simulated release.
- Explicit validation and fallback responses; unsupported or failed requests do not claim success.

## Project layout

- `01-Database-and-Workflow/` — workflow design, database/business logic, and architecture diagram.
- `02-Conversation-and-Interfaces/` — runnable `cli.py` and `app.py`, conversation examples, and Streamlit dependency.
- `03-Testing-Deployment-and-Docs/` — test suite, test/evidence notes, submission report, and team declarations.

The runnable interfaces import `02-Conversation-and-Interfaces/coldchain.py`. The file with the same name in `01-Database-and-Workflow/` is an identical copy of that module.

## Requirements and setup

Python 3.10 or newer is required. From the repository root, install the Streamlit dependency:

```powershell
python -m pip install -r .\02-Conversation-and-Interfaces\requirements.txt
```

### Run the CLI

```powershell
python .\02-Conversation-and-Interfaces\cli.py
```

### Run the Streamlit interface

```powershell
python -m streamlit run .\02-Conversation-and-Interfaces\app.py
```

The CLI database defaults to `02-Conversation-and-Interfaces/data/coldchain.sqlite3`. The Streamlit database is `02-Conversation-and-Interfaces/data/streamlit-demo.sqlite3`. Set `COLDCHAIN_DB` in the shell before launching the CLI to select another database; the application does not load `.env` files automatically.

### Run the tests

In PowerShell from the repository root:

```powershell
$env:PYTHONPATH = (Resolve-Path .\02-Conversation-and-Interfaces).Path
python -m unittest discover -s .\03-Testing-Deployment-and-Docs\tests -v
```

In the Linux shell used by JupyterLab/Prayogshala:

```bash
PYTHONPATH=02-Conversation-and-Interfaces python -m unittest discover -s 03-Testing-Deployment-and-Docs/tests -v
```

The checked-in test log records 14 passing tests. The test suite uses isolated temporary SQLite databases. See `03-Testing-Deployment-and-Docs/TESTS.md` and `03-Testing-Deployment-and-Docs/evidence/` for scenarios and evidence context.

## Example interaction

```text
you> create batch B-101 product demo yogurt min 0 max 10
assistant> Created batch B-101 for demo yogurt. Configured demo range: 0°C to 10°C. This is not a safety standard.
you> temperature is 12 C
assistant> Excursion detected. Batch quarantined; release is blocked until disposition is recorded.
you> show batch B-101
assistant> B-101 status: QUARANTINED. Product: demo yogurt. Readings: 1; incidents: 1; dispositions: 0.
```

## Design and evidence

- [System design](01-Database-and-Workflow/DESIGN.md)
- [Architecture diagram](01-Database-and-Workflow/docs/architecture.svg)
- [Dialogue-flow diagram](02-Conversation-and-Interfaces/docs/dialogue_flow.svg)
- [Intent examples](02-Conversation-and-Interfaces/docs/intent_examples.json)
- [Test plan and results](03-Testing-Deployment-and-Docs/TESTS.md)
- [Contribution declaration](03-Testing-Deployment-and-Docs/CONTRIBUTIONS.md)
- [Rubric traceability](03-Testing-Deployment-and-Docs/RUBRIC_TRACEABILITY.md)
- [Phase I report PDF](03-Testing-Deployment-and-Docs/report/Group_48_A1_PhaseI_Report.pdf)
- [Stream recording link](03-Testing-Deployment-and-Docs/STREAM_LINK.txt)

The team supplied the screenshots included in the report as Prayogshala/JupyterLab evidence; the RunPod proxy remains visible. At capture time, the workspace showed root-level `app.py` and `tests/`; the current repository organizes these under `02-Conversation-and-Interfaces/` and `03-Testing-Deployment-and-Docs/`. The screenshots show app and test behavior, but do not verify the exact current folder layout. The checked-in unit-test and CLI text logs are separate local software runs, not Prayogshala screenshots or a human-user study.

## Team and submission record

The GitHub repository URL is `https://github.com/2025aa05896/group48-cold-chain`; the Phase I tag is `assignment-1`. The team supplied the recording intervals and reports that the 17:39 Stream video is accessible to anyone with the link. The canonical share URL is in `03-Testing-Deployment-and-Docs/STREAM_LINK.txt`.

| Person | Registration number | Work and repository evidence | Recording interval |
|---|---|---|---|
| Radeesh P | 2025AA05896 | Database and business workflow; commits `ba897a5`, `f949deb` | 00:00–07:40; 17:10–17:39 |
| AV Amruta | 2025AA05944 | Conversation handling and Streamlit interface; commit `0eec4ad` | 07:40–13:05 |
| Soochan Kumar | 2025AA05507 | Tests, deployment notes, and documentation; commit `885290b` | 13:05–17:10 |
| Vinnakota Alekhya | 2025AA05229 | N/A; no technical contribution or video participation | N/A |

The team reports that the instructor accepted Alekhya's N/A exception and confirmed that no separate team coordinator role was needed. The assignment brief itself asks for four people with demonstrable technical work, so the report records the exception openly rather than attributing work that was not done. The word “coordinator” in the project topic names the cold-chain assistant, not a separate team role.

## Limitations

The parser supports a limited set of English patterns. There is no authentication, role-based approval, sensor ingestion, notification, network synchronization, audit export, or trend dashboard. Product ranges are not validated against scientific or regulatory sources. Phase II options for Group 48 include IoT readings, notifications, an authorized release tool, and incident trend analysis.
