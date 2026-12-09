# AI Workflow Assessment

A People Operations decision-support dashboard for evaluating **tasks**, not people. It identifies candidates for deterministic automation, AI assistance, or human-led work, and provides an explicit rubric for selecting and evaluating pilots. No LLM is necessary: the scoring logic is explainable and reproducible.

![Dashboard preview](docs/dashboard.png)

## Run locally

Requirements: Python 3.10+ and a modern browser. No pip dependencies or API key.

```bash
python3 app.py
```

Open **http://127.0.0.1:8001**. Use `python3 app.py --port 8081` to change ports.

## Features

- Eight fictional recruiting and HR operations tasks with editable task volume, timing, repeatability, error severity, judgment, and data sensitivity inputs.
- Task-level recommendation, scoring breakdown, opportunity matrix, and pilot eligibility.
- Net time savings calculated after verification effort; eligible aggregate savings exclude blocked or low-return tasks.
- Add, modify, or remove tasks; export the assessment as CSV.
- Evaluate a pilot using observed average times and reviewed error counts. Never authorizes autonomous decisions or rollout.

## Methodology

Use 1–5 ratings, where 1 is low and 5 high. Repeatability measures standardization, error risk measures the severity of a mistake, and judgment measures ambiguity/context needed. Record manual minutes (M), proposed execution minutes (A), verification minutes (V), and weekly volume (N).

```
Projected weekly hours saved = N × (M − A − V) / 60
Net time reduction = (M − A − V) / M
```

Negative savings are shown rather than hidden. The 0–100 score combines these components:

| Component | Weight | Calculation (normalized 0–1) |
|---|---:|---|
| Repeatability | 25 | (repeatability − 1) / 4 |
| Low error severity | 25 | (5 − error risk) / 4 |
| Low judgment need | 20 | (5 − judgment) / 4 |
| Net time reduction | 20 | Clamp net reduction to 0–1 |
| Low verification burden | 10 | max(0, 1 − V/M) |

**Hard gates override the score:** consequential employment decisions, judgment ≥4, or error severity ≥4 remain human-led; sensitive data blocks pilot eligibility pending data approval. For other tasks, repeatability ≥4, error severity ≤2, judgment ≤2, score ≥70 and positive savings identify automation candidates; all others are AI-assisted. Automation means a deterministic process with exceptions and monitoring, not unreviewed model decisions.

A task is eligible for pilot consideration if projected savings are ≥1 hour/week, net reduction ≥20%, verification ≤50% of baseline, score ≥50 and no hard pilot blocks apply.

### Pilot evaluation

Suggested example thresholds: at least 30 reviewed cases, net savings ≥20%, verification ≤50% of baseline, error rate ≤5%, no serious errors, and non-human-led classification. Thresholds are illustrative, not regulatory or statistical validation standards. A real pilot needs a representative sample, defined error severity, approved data handling, named owners and monitoring; even passing the thresholds is not rollout approval. The evaluation form is a separate what-if calculator and does not inherit sensitive-data approval status.

## Architecture

| File | Purpose |
|---|---|
| `app.py` | Local HTTP API and static frontend server |
| `assessment.py` | Scoring, policy gates, savings and pilot evaluation |
| `data/tasks.json` | Eight synthetic workflow examples |
| `static/` | Interactive dashboard and CSV export |
| `tests/` | Regression tests |

API: `GET /api/tasks`, `POST /api/assess` with `{"tasks": [...]}`, and `POST /api/pilot` with `category`, `baseline_minutes`, `pilot_minutes`, `verification_minutes`, `cases`, `errors`, `serious_errors`. Invalid inputs return HTTP 400.

## Tests

```bash
python3 -m unittest discover -s tests -v
```

CI is configured for Python 3.10 and 3.12. See [validation notes](docs/validation.md) for build checks.

## Limitations

This is a transparent assessment framework, not a trained ML model or live HR automation platform. All numbers are assumptions or user-entered observations, not measured business outcomes. Edits are in-memory in the browser and lost on refresh; export them as CSV. No applicant scoring, employee monitoring, protected attributes, or employment decisions are automated. Production use would require stakeholder calibration, governance, data permissions, validation and monitoring. The sample thresholds and weights are design choices for demonstration and should be adapted before operational use.
