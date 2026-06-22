# Contributing to Duecare AI public hub

Thanks for your interest! This is the lightweight, CPU-only public coordination
hub for duecare-ai.com (it does **not** run Gemma 4 itself).

## Development setup

```bash
git clone https://github.com/Amarel-Taylor-Scott/duecare-ai.com.git
cd duecare-ai.com
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt -r requirements-dev.txt
cp .env.example .env          # config flags only — no secrets required to run locally
uvicorn app.main:app --reload --port 10000
```

## Before you open a PR

Mirror CI (`.github/workflows/ci.yml`):

```bash
python -m compileall -q app scripts tests
pytest -q
```

- Keep the hub **privacy-first**: it accepts only anonymized/aggregate signals
  and must reject raw PII in free-text. Never weaken the PII guards without a
  strong, reviewed reason.
- No secrets in code — everything sensitive comes from environment variables.
- Update tests for behavior you change; update `CHANGELOG.md` for user-facing
  changes.

## Pull request process

1. Fork and branch (`feat/...` or `fix/...`).
2. Make the change with tests; keep it focused.
3. Run compile + tests.
4. Open a PR using the template and describe how you verified it.

## Reporting

Use the issue templates for bugs/features. For security issues, see
[SECURITY.md](SECURITY.md). Never commit `.env` or any credential.
