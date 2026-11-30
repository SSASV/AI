# NetSageAI

AI-assisted Cisco-style network troubleshooting project with a Flask REST API and browser dashboard.

## Features
- 30 illustrative network troubleshooting cases
- Deterministic rule checker for common network faults
- Structured diagnosis prompt and explanation layer
- Flask API for case lookup, diagnosis, and human review
- Dashboard to inspect cases and accept, edit, or reject diagnoses
- Responsible AI review history and metrics

## Tech stack
- Python
- Flask
- HTML, CSS, JavaScript
- CSV for case data and review logs

## Run locally
1. Open a terminal in this folder.
2. Install dependencies:
   `pip install -r requirements.txt`
3. Start the server:
   `python app/app.py`
4. Open the dashboard at `http://127.0.0.1:5000/dashboard`.

## API endpoints
| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/` | Backend health |
| GET | `/cases` | List available cases |
| GET | `/check-case/<id>` | Diagnose a case |
| POST | `/review` | Save a human review |
| GET | `/responsible-ai` | Review metrics and history |
| GET | `/dashboard` | Open the dashboard |

## Project structure
```
NetSageAI/
├── app/app.py
├── ai/ai_engine.py
├── ai/diagnose_prompt.md
├── checker/rule_checker.py
├── dashboard/dashboard.html
├── data/cases.csv
├── logs/responsible_ai.csv
└── requirements.txt
```

**Dataset note:** The included 30 cases are illustrative Cisco-style lab cases. Replace them with final Packet Tracer/lab evidence when available. The review log contains the supplied review records; add only genuine human corrections from actual review activity.
