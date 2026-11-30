# Repository structure

Production layout for Promptimizer. Runtime code lives under `apps/` and `packages/`. Reference material under `references/` is **not** imported by the app.

```
promptimizer/
├── apps/
│   ├── web/                 # Next.js 15 — marketing, auth, console, portal, production /api/v1
│   │   ├── public/          # Static assets (hero, brand SVGs)
│   │   └── src/
│   │       ├── app/         # App Router pages + route handlers
│   │       ├── components/  # UI
│   │       ├── fonts/       # Local fonts
│   │       ├── lib/         # Client helpers
│   │       └── server/      # Auth, DB, engine, optimizer domain
│   │           └── optimizer/   # Quality-aware routing core (TS)
│   ├── api/                 # FastAPI twin (Compose / self-host)
│   │   ├── app/
│   │   │   ├── api/         # HTTP routes
│   │   │   ├── core/        # Config, sessions
│   │   │   ├── data/        # Static / seed data
│   │   │   ├── domain/      # Classifier, router, cache, optimizer/
│   │   │   └── providers/   # OpenAI-compatible clients
│   │   └── tests/
│   └── docs/                # Mintlify source (docs.promptimizer.site)
├── packages/
│   ├── sdk/                 # npm `promptimizer` — classify + client
│   └── cli/                 # `promptimizer` binary
├── benchmarks/              # k6 scripts + dated local results
├── docs/                    # Internal engineering notes + media
├── notebooks/               # Exploratory notebooks
├── references/
│   └── llm-cost-optimizer/  # Attached ZIP + notebook (reference only)
├── scripts/                 # Publish / ops / smoke scripts
├── .github/workflows/       # CI + npm publish
├── docker-compose.yml
├── Makefile
├── vercel.json
└── .env.example
```

## Source of truth

| Concern | Location |
| --- | --- |
| Production gateway | `apps/web` (`/api/v1`) |
| Auth / Postgres | `apps/web/src/server/{account,db,crypto}.ts` |
| Live routing | `apps/web/src/server/engine.ts` + `optimizer/` |
| Self-host twin | `apps/api` |
| Customer-facing docs | [docs.promptimizer.site](https://docs.promptimizer.site) (`apps/docs` + `apps/web` `/docs`) |

Do not run `references/llm-cost-optimizer` as a second product.
