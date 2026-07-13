# Jobs Radar Dashboard

A live "radar" dashboard that tracks whether specific support-flavored roles (e.g. Technical Support Engineer, Customer Support Engineer) are currently open at a curated list of tech companies, using each company's public job board API.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (serves under `/api`)
- `pnpm --filter @workspace/jobs-dashboard run dev` — run the frontend dashboard (serves at `/`)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec after editing `lib/api-spec/openapi.yaml`
- No database required — company/role config is a JSON file, jobs are fetched live and cached in memory.

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React + Vite (`artifacts/jobs-dashboard`)
- Backend: Express 5 (`artifacts/api-server`)
- API contract: OpenAPI spec (`lib/api-spec/openapi.yaml`) → Orval codegen → React Query hooks (`lib/api-client-react`) + Zod schemas (`lib/api-zod`)
- No database — in-memory job cache + file-persisted config (`artifacts/api-server/src/data/config.json`)

## Where things live

- `artifacts/api-server/src/lib/config.ts` — default seed config (companies + roles)
- `artifacts/api-server/src/lib/store.ts` — mutable in-memory store with file persistence (source of truth once running)
- `artifacts/api-server/src/lib/ashby.ts` — job fetchers for Ashby, Greenhouse, and Workday, plus keyword matching
- `artifacts/api-server/src/routes/jobs.ts` — REST endpoints: matrix, refresh, company jobs, and CRUD for companies/roles
- `artifacts/jobs-dashboard/src/pages/matrix.tsx` — main dashboard page (filter bar, matrix grid, job detail side panel)
- `artifacts/jobs-dashboard/src/components/SettingsPanel.tsx` — add/remove/reorder companies and roles
- `artifacts/jobs-dashboard/src/components/FilterBar.tsx` + `src/hooks/useFilters.ts` — client-side filtering (remote only, location, degree required)

## Architecture decisions

- **3 job board providers**: Ashby, Greenhouse, and Workday. Provider is stored per-company; Workday requires a `{tenant, version, board}` block since its API is tenant-hosted.
- **Filters are client-side**: the matrix API always returns full job data; the frontend recomputes cell availability from active filters so toggling filters needs no network round-trip.
- **Config is mutable at runtime**: companies/roles start from `config.ts` defaults but live in an in-memory store, persisted atomically (write-temp-then-rename) to `data/config.json` on every change. Deleting that file resets to defaults.
- **No auth on config-mutating endpoints today**: acceptable for a personal/internal tool; add auth before exposing this API publicly.
- **Static frontend, always-on backend**: the frontend builds to static files, but the backend must run continuously (or on-demand via autoscale) to fetch live job data — this cannot run on GitHub Pages alone.

## Product

Visitors see a grid of companies (rows) × tracked role keywords (columns). Each cell shows whether a matching open role currently exists, with a count. Clicking a cell/row opens a side panel with full job details (title, location, remote status, salary if available, link to apply). A settings panel lets the operator add, remove, and reorder tracked companies and roles without redeploying. A filter bar lets visitors narrow the matrix by remote-only, location, and (where data allows) degree requirement.

## User preferences

- Wants the dashboard usable both as (a) a standalone project mirrored to their own GitHub account, and (b) embedded with full functionality into an existing WordPress.com site (`moorcode.wordpress.com`) that they use to guide people on tech jobs.
- Wants a README that documents the reasoning/decisions behind the GitHub export and embedding approach, not just setup steps.

## Gotchas

- **Uber returns 404** on every provider checked — no accessible public job board API was found (likely behind bot protection). Treated as an accepted gap.
- **WordPress.com iframe embedding requires a paid plan** with "hosting features" (Business plan or higher) — the Custom HTML block strips `<iframe>` tags on Free/Personal/Premium plans. See `README.md` for the embedding options and a plan-agnostic fallback link.
- **Workday search is single-page (20 results) per role keyword** — a company with more than 20 matches for one keyword could miss some listings; pagination isn't implemented yet.
