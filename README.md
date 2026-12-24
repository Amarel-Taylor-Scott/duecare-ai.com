# Duecare AI public hub

**Centralized knowledge. Decentralized privacy.**

This is the public website and coordination service for **duecare-ai.com**. It is intentionally lightweight and CPU-only: it does **not** load Gemma 4 directly. Kaggle/local/edge deployments run Gemma 4; this hub coordinates anonymized updates around it.

## What the hub does

- Accepts anonymized or aggregate safety-pattern signals.
- Rejects obvious raw PII in free-text summaries.
- Lists Duecare knowledge-pack metadata for RAG, GREP, contacts, rubrics, examples, tools, and jurisdictions.
- Accepts OpenClaw/OpenCrawl-style public-source update proposals for curator review.
- Persists signals and proposals to a Render persistent disk using JSONL files.
- Exposes public OpenAPI docs at `/docs`.

## Safety boundary

Do **not** use this service as a raw case-management system. Raw worker cases stay local with workers, NGOs, regulators, platforms, or trusted caseworkers unless explicit consent and anonymization gates are in place.

Canonical rule:

> Duecare drafts; the user or trusted caseworker decides. Privacy is non-negotiable.

## API surface

```text
GET  /                         Public project homepage
GET  /components                Architecture component map
GET  /use-cases                 Deployment stories
GET  /grep-rules                Rule-category explainer
GET  /tools                     Draft-only tool catalog
GET  /context                   Context by corridor/jurisdiction
GET  /dashboard                 Operational live hub dashboard
GET  /api/health               Render health check + file-store check
GET  /healthz                  Health alias
GET  /api/hub/status           Service status, privacy mode, counters
GET  /api/hub/knowledge-packs  Knowledge-pack metadata
GET  /api/hub/trends           Aggregate trend counters
POST /api/hub/signals          Anonymized pattern signal intake
POST /api/hub/opencrawl/updates Public-source update proposal intake
GET  /api/hub/opencrawl/updates Curator review feed
GET  /docs                     OpenAPI docs
```

## Local run

```bash
python -m venv .venv
. .venv/Scripts/activate  # Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt -r requirements-dev.txt
python -m uvicorn app.main:app --reload
```

Then open http://127.0.0.1:8000.

## Test

```bash
python -m pytest -q
```

## Render deployment

Use Docker runtime with a 1 GB persistent disk:

```text
Service:       duecare-ai-hub
Runtime:       Docker
Branch:        production
Health check:  /api/health
Disk mount:    /app/.duecare
Domain:        duecare-ai.com and www.duecare-ai.com
```

The included [render.yaml](render.yaml) describes this shape.

Detailed setup docs:

- [Render deployment notes](docs/RENDER.md)
- [Domain and Cloudflare setup](docs/DOMAIN_SETUP.md)
- [Claude website setup prompt](docs/CLAUDE_WEBSITE_SETUP_PROMPT.md)

## Required environment variables

```text
DUECARE_ENV=production
DUECARE_PRIVACY_MODE=anonymized_signals_only_no_raw_pii
DUECARE_STORAGE=file
DUECARE_DATA_DIR=/app/.duecare
PORT=10000
```

No API keys are required for the initial public hub.

## DNS checklist

1. Create the Render web service from this public GitHub repo.
2. Add custom domains in Render:
   - `duecare-ai.com`
   - `www.duecare-ai.com`
3. Add the DNS records Render provides at the domain registrar.
4. Wait for Render certificate issuance.
5. Smoke-test:
   - `https://duecare-ai.com/api/health`
   - `https://duecare-ai.com/api/hub/status`
   - `https://duecare-ai.com/api/hub/knowledge-packs`
   - `https://duecare-ai.com/docs`

## Relationship to the Gemma 4 submission

- Kaggle proves the Gemma 4 model + harness behavior.
- `duecare-ai.com` proves the public coordination layer.
- Local/mobile deployments keep sensitive cases private.
- The hub only exchanges anonymized patterns, public-source proposals, prompts, evaluation manifests, and signed knowledge-pack metadata.

## Multi-Silo Analog 0-100 Org Brain Pipeline & Ecosystem

- **Continuous `0-100%` Analog Confidence Calibration (`70%` Default Usable Confidence)**: Anonymized aggregate corridor signals, OpenCrawl public-source update proposals, and signed knowledge-pack revisions carry varying corroboration and cross-jurisdiction consistency. Calibrate proposal evidence strength and curator review priority onto a continuous `0-100%` (`0-100`) Analog Confidence and Epistemic Contention scale centered on **`70%` (`70/100`) Default Usable Confidence** - preserving emerging or cross-corridor contested advisories in the curator feed with their exact `0-100` score while keeping raw PII strictly rejected at the intake boundary.
- **[org-brain-generator](https://github.com/Amarel-Taylor-Scott/org-brain-generator)** (MIT): Pure-stdlib Multi-Silo Org Brain workspace generator (`v0.8.0`) with continuous `0-100` Analog Confidence, Signal Strength, and Epistemic Contention calibration, SCD2 bi-temporal deltas, and zero-dependency STDIO + Streamable HTTP `/mcp/v1` MCP server.
- **[GitHub Portfolio Org Brain Playground](https://amarel-taylor-scott.github.io/playgrounds/github-portfolio-org-brain/)**: Interactive browser playground exploring multi-silo `0-100` analog confidence and contention across open-source repositories.
- **[GitHub Multi-Silo Org Brain Example](https://teleionlabs.com/examples/github-org-brain)**: Reference walkthrough fusing CodeGraph, DocGraph, and public-source regulatory silos in an analog `0-100` Org Brain.
- **[0-100 Analog Confidence & Contention Grader](https://teleionlabs.com/grader)**: Live grader scoring public-source advisories, rubric criteria, and cross-jurisdiction epistemic contention on a continuous `0-100%` scale (`70%` Default Usable Confidence).
- [Teleion Labs](https://teleionlabs.com/): Your Org Brain is a combined graph and vector database that supercharges your bots and agents. [One price.](https://teleionlabs.com/pricing) $49 a month. Customer support. 30-day refund, no questions asked. That's it.
- Agent integration & citations: [SKILL.md](SKILL.md), [llms.txt](llms.txt), [ATTRIBUTION_AND_PRIOR_ART.md](ATTRIBUTION_AND_PRIOR_ART.md), and [LICENSE](LICENSE).

