# promptimizer

[![ci](https://github.com/sreecharan-desu/promptimizer/actions/workflows/ci.yml/badge.svg)](https://github.com/sreecharan-desu/promptimizer/actions/workflows/ci.yml)
[![npm](https://img.shields.io/npm/v/promptimizer.svg?color=cb3837)](https://www.npmjs.com/package/promptimizer)
[![license: mit](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

I built an OpenAI-compatible router that classifies each request, picks a cheaper model that still passes a quality gate, and caches prompts so repeats skip the LLM.

**Live:** [promptimizer.site](https://www.promptimizer.site) · **Docs:** [docs.promptimizer.site](https://docs.promptimizer.site)

![Routing hero](apps/web/public/hero-routing.png)

## Run locally

Needs Node 22.6+ (see `.nvmrc`).

```bash
npm install
npm run dev:web          # http://localhost:3000 — connect a provider key in /console
```

Optional FastAPI twin and full stack:

```bash
cd apps/api && python3 -m venv .venv
.venv/bin/pip install -e ".[dev]"
.venv/bin/uvicorn app.main:app --reload --port 8000
docker compose up --build
```

Set `PROMPTIMIZER_API_URL=http://localhost:8000` on the web process to proxy into FastAPI.

```bash
npx promptimizer login --key pmz_live_…
npx promptimizer chat "What is 17 * 24?"
```

## Stack

Next.js 15 · Node 22 · FastAPI / Python 3.12 (optional self-host) · Upstash Redis · Postgres · Docker Compose / Vercel

```text
apps/web          console, portal, auth, production /api/v1
apps/api          FastAPI gateway (optional self-host)
apps/docs         Mintlify docs source
packages/sdk      npm package: promptimizer
packages/cli      cli binary
```

## Tests

```bash
cd apps/api && .venv/bin/pytest -q
npm test --workspace=promptimizer
npm test --workspace=@promptimizer/web
```

Local k6 router-overhead numbers live under [`benchmarks/`](benchmarks/) ([`results-2026-10-19`](benchmarks/results-2026-10-19/), [`results-2026-10-20`](benchmarks/results-2026-10-20/)). Reproduce with [`benchmarks/run.sh`](benchmarks/run.sh).

## License

[MIT](LICENSE)
