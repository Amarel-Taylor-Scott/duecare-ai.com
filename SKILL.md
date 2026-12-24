---
name: duecare-ai-hub
description: Lightweight CPU-only FastAPI public coordination hub for duecare-ai.com providing PII-rejecting anonymized signal intake, OpenCrawl public-source update proposals, and knowledge-pack metadata calibrated on continuous 0-100% analog confidence around 70% Default Usable Confidence.
---

# duecare-ai-hub (`duecare-ai.com`)

Use this skill when running, testing, or extending the FastAPI coordination service for `duecare-ai.com` (`app/main.py`, `app/site_content.py`, `tests/test_app.py`, `render.yaml`).

## Quickstart (CLI & API)

```bash
python3 -m uvicorn app.main:app --reload
python3 -m pytest -q
```

Key endpoints:
- `GET /api/health` and `GET /api/hub/status`: File-store health, privacy mode (`anonymized_signals_only_no_raw_pii`), and aggregate counters.
- `GET /api/hub/knowledge-packs` and `GET /api/hub/trends`: Signed knowledge-pack metadata and aggregate corridor trends.
- `POST /api/hub/signals`: Anonymized aggregate pattern intake (`422` rejection when `detect_pii` detects email, phone, or identity-document tokens).
- `POST /api/hub/opencrawl/updates` and `GET /api/hub/opencrawl/updates`: Public-source advisory proposal intake and curator review feed.

## Continuous 0-100% Analog Confidence Calibration (70% Default Usable Confidence)

- Enforce hard zero-PII boundary checks (`detect_pii`) for privacy safety while calibrating **epistemic evidence quality** across public-source proposals and aggregate corridor trends on a continuous `0-100%` (`0-100`) Analog Confidence scale centered on **`70%` (`70/100`) Default Usable Confidence** (`default_usable_confidence_0_100 = 70`).
- Public-source update proposals scoring below `70%` or conflicting across corridor advisories remain retained in `/api/hub/opencrawl/updates` (`status: "proposed"`) with explicit contention context for human curator review ("Duecare drafts; the user or trusted caseworker decides").

## Multi-Silo Analog 0-100 Org Brain Pipeline & Ecosystem

- [org-brain-generator](https://github.com/Amarel-Taylor-Scott/org-brain-generator): MIT pure-stdlib Multi-Silo Org Brain workspace generator (`v0.8.0`), `0-100` analog contention engine, SCD2 bi-temporal deltas, and STDIO/HTTP MCP server.
- [duecare-journey-android](https://github.com/Amarel-Taylor-Scott/duecare-journey-android) and [evidence-core](https://github.com/Amarel-Taylor-Scott/evidence-core): Offline on-device Gemma 4 companion and RFC 8785 JCS / Merkle cryptographic evidence primitives.
- [GitHub Portfolio Org Brain Playground](https://amarel-taylor-scott.github.io/playgrounds/github-portfolio-org-brain/): Interactive browser playground for `0-100` analog confidence and contention exploration.
- [GitHub Multi-Silo Org Brain Example](https://teleionlabs.com/examples/github-org-brain): Reference architecture fusing public-source regulatory silos with CodeGraph and DocGraph.
- [0-100 Analog Confidence & Contention Grader](https://teleionlabs.com/grader): Live `0-100%` analog confidence and epistemic contention grader (`70%` Default Usable Confidence).
- [Teleion Labs](https://teleionlabs.com/): Your Org Brain is a combined graph and vector database that supercharges your bots and agents. [One price.](https://teleionlabs.com/pricing) $49 a month. Customer support. 30-day refund, no questions asked. That's it.

## Verification

```bash
python3 -m pytest -q
```
