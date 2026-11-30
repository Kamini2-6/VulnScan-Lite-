# VulnScan Lite

> **Only scan websites you own. This tool performs passive analysis only.**

VulnScan Lite is an on-demand web security health checker. Enter a URL and get a
graded report card covering security headers, SSL/TLS and CMS exposure, with
copy-paste fixes for every problem found.

## Features

- **Header analysis:** Content-Security-Policy, X-Frame-Options, Strict-Transport-Security
- **SSL/TLS inspection:** certificate validity, expiry, protocol version, cipher strength
- **CMS detection:** WordPress, Drupal and Joomla fingerprints, outdated or exposed versions, `X-Powered-By` leaks
- **Report card:** score gauge (0-100, letter grade), passed/failed table, "How to fix" snippets
- **Async scanning:** Celery workers with a Redis queue; the UI polls every 2 seconds
- **PDF export** of every report
- **Scan history** with a score-over-time chart per website
- **Rate limiting** and **SSRF protection** (private and internal addresses are refused)

## Architecture

```
React (Vite)  ->  Flask API  ->  Redis queue  ->  Celery worker  ->  scanner/ package
                      |                                  |
                      +----------- SQLite <--------------+
```

| Folder | Purpose |
|---|---|
| `scanner/` | Check modules: headers, ssl_check, cms, grader, safety |
| `api/` | Flask app, Celery tasks, database, PDF generation |
| `frontend/` | React dashboard |
| `tests/` | Unit tests for the scanner |
| `docs/` | Scanning logic documentation |

## Local setup (Windows, PowerShell)

Requirements: Python 3.10+, Node.js 18+, and a Redis-compatible server
(Memurai on Windows, or Redis on Linux/macOS) listening on `localhost:6379`.

```powershell
python -m venv venv
venv\Scripts\Activate.ps1
pip install -r requirements.txt
copy .env.example .env
cd frontend
npm install
```

## Run

Open three terminals.

```powershell
# 1. Worker (repo root, venv active). --pool=solo is required on Windows
celery -A api.celery_app worker --pool=solo -l info

# 2. API (repo root, venv active)
flask --app api.app run --port 5000

# 3. Frontend
cd frontend
npm run dev
```

Open http://localhost:5173.

Run the tests with `python -m pytest -q`.

## API

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/scan` | Start a scan. Body: `{"url": "example.com"}`. Returns `{id, status}` |
| GET | `/api/scan/<id>/status` | `queued`, `running`, `done` (with result) or `failed` |
| GET | `/api/scan/<id>/pdf` | Download the PDF report |
| GET | `/api/history?url=<site>` | Past scores for a website |
| GET | `/api/health` | Health check |

Rate limits: 5 scans per minute and 30 per hour per IP.

## Scoring

Each scan starts at 50 points. Passed checks add points and failed checks remove
them (for example +10 or -10 per security header). The total is capped between
0 and 100 and mapped to a grade from A+ to F. See `docs/scanning-logic.md`.

## Responsible use

VulnScan Lite makes one page request and one TLS handshake per scan. It does not
exploit, fuzz or crawl. Only scan websites you own or have permission to test.
The authors are not responsible for misuse.

## License

Licensed under the MIT License. See [LICENSE](LICENSE).