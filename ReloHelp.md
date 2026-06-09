# Final Review — ReloHelp

**Team:** Mikhail Fadin (`chessnok`), Valentin Hilko (`ValikProgrammer`)
**Repository:** `chessnok/ReloHelp`
**Project:** ReloHelp — AI-assisted relocation helper. Full stack: React 19 SPA, FastAPI backend with cookie-based auth and OpenAI chat, FastMCP server exposing agent tools, RAG pipeline over Telegram threads with ollama + ChromaDB, Telethon-based Telegram scraper, Docker Compose orchestrating 4 services (backend + mcp + db + nginx).
**Semester:** 2026, weeks 7–21 (repo initialized 2026-02-12; public merges 2026-05-16 → 2026-05-18)
**Grading formula:** `FinalGrade(student) = Presentation(student) + ProjectTeamScore × ContributionCoeff(student)`

---

## Final Grades

| Student | Presentation | ProjectTeamScore | ContributionCoeff | FinalGrade |
|---|---|---|---|---|
| Mikhail Fadin  | 30 / 30 | 62.5 / 70 | 1.0 | **93 / 100** |
| Valentin Hilko | 30 / 30 | 62.5 / 70 | 1.0 | **93 / 100** |

---

## ProjectTeamScore — 62.5 / 70

### Result + Quality — 44.5 / 45

Six rubric items, equal weights (7.5 each).

| # | Item | Score |
|---|---|---|
| 1 | User stories end-to-end (demoable, ≥ 2·N = 4) | 7.5 / 7.5 |
| 2 | Used minimum 2 from the "possible topics" list | 7.5 / 7.5 |
| 3 | Reproducible run + config template | 7.5 / 7.5 |
| 4 | Automated checks in CI | 7.5 / 7.5 |
| 5 | Architecture documentation | 7 / 7.5 |
| 6 | Codebase coherence | 7.5 / 7.5 |

- **Item 1.** 15+ demoable user stories against a threshold of 4: 5 auth/user management (registration, cookie-based login with access + refresh, email verification, password reset, protected routes), 3 chat/AI (OpenAI chat endpoint, MCP agent tool calls, dashboard), 4 Telegram/RAG (single-chat scraper, batch export, CSV translation, RAG pipeline with ollama + ChromaDB), 3 operational (Alembic migrations, `/ping` health check, multi-service Docker Compose).
- **Item 2.** The most cutting-edge AI-engineering stack in the cohort: React 19 + TypeScript + Vite; shadcn/ui + Tailwind; FastAPI + SQLAlchemy 2 async + Alembic + PostgreSQL 18; **FastMCP server** (Model Context Protocol); ollama with `mxbai-embed-large` embeddings; ChromaDB vector store; Telethon Telegram client; uv frozen multi-tier (backend, mcp, research as separate uv projects with groups); Docker Compose with 4 services + nginx; OpenAI integration; Langfuse observability; Firecrawl web scraping (MCP tool); marimo notebooks for research workflows; Git LFS for CSV data; Black + ruff dual lint/format.
- **Item 3.** Multi-tier reproducibility: separate uv lockfiles for backend, mcp, and research projects; uv groups (`--group telegram`, `--group rag`, `--group translate`) for tier-specific install; 4-service `docker-compose.yml` (backend + mcp + db + nginx); two `.env.example` files (root for compose interpolation, backend for runtime); Alembic migrations on startup. Ollama runs on the host (heavy ML runtime, standard ML deployment practice) — `curl -fsSL install.sh | sh + model pull` is documented in the README.
- **Item 4.** Production-grade CI: 5 separate workflow files (`check_backend.yml`, `check_frontend.yml`, `deploy.yml`, `docker.yml`, `mcp-tests.yml`) with path filtering (`on: pull_request paths: - "backend/**"`) so only relevant workflows run on each PR — an enterprise optimization pattern. Lint workflows use uv with `--only-group lint` for minimal install footprint. MCP tests alone are 844 LOC (`test_rag.py` 407, `test_server.py` 437) of async pytest. Backend tests organized 1:1 with production layout. Frontend has MSW-style test setup.
- **Item 5 (7 / 7.5).** README has a comprehensive "Stack" section with per-tier roles (Frontend, Backend, MCP, RAG, Telegram scraper, Infrastructure) and a "Repository layout" table mapping `Path → Purpose`. Per-module documentation referenced (`mcp/README.md`, `research/telegram_scrapper/docs.md`). External Notion link to an "App Architecture" page is provided. The half-point reduction is for the absence of an in-repo visual system diagram — the external link is documentation, but in-repo visual is the conventional artifact.
- **Item 6.** Backend layered as `app/{api/v1, services, templates/email, storage, db/models, core, cache}` — services, storage, db, core, and cache each in their own concern boundary. Alembic for migrations. Tests mirror production layout 1:1. MCP is a separately versioned uv project (proper bounded context) that "talks to backend over HTTP, never to the DB" — a clean architectural decision recorded in README. Frontend cleanly separated by concern (`api`, `components/{chat,ui}`, `context`, `layouts`, `lib`, `pages/{ai,auth,dashboard}`). Black + ruff dual tooling.

### Development Process — 18 / 25

Six rubric items, weighted by importance (sum = 25).

| # | Item | Score |
|---|---|---|
| 1 | Tracker as source of truth | 5 / 5 |
| 2 | Issue ↔ PR link | 3 / 4 |
| 3 | Small, regular deliveries | **0 / 6** |
| 4 | PR workflow enforced | 3 / 3 |
| 5 | Code review required | 3 / 3 |
| 6 | CI as merge gate | 4 / 4 |

- **Item 2 (3 / 4).** 20 of 32 PRs (62%) use formal `Closes #N` syntax — strong formal-compliance rate. The half-step short of full reflects 38% of PRs without the formal link.
- **Item 3 (0 / 6).** All 32 merged PRs landed in the 3-day window 2026-05-16 → 2026-05-18. The repository was initialized on 2026-02-12 with CI setup the same day; substantive work happened on private branches throughout the semester and was merged to public master only at the end. This is "merge-burst from a pre-existing private codebase" — disciplined work compressed into a sprint — but the methodology asks for "small, regular deliveries", which means deliveries to the public repository, and the gap to that requirement is too wide.
- **Item 5 (3 / 3).** 75% peer-review coverage (24 of 32 PRs) with substantive reviews from both students. Mikhail authored 9 reviews (5 meaningful), Valentin 23 reviews (6–7 meaningful). Both sides participated in code review.
- **Item 6 (4 / 4).** Five specialized workflows with path filtering — see R+Q-§4.

---

## Per-Student Evidence

Both coefficients are **1.0 (normal)**. The 3-day merge window was a choice about *when to make work public*, not when to do it: direct inspection of `git log master` (after unshallowing the local clone) shows both students had commits in February. The DP-§3 score (0/6) is the right place to record the late-merge cadence concern; the per-student coefficient correctly reflects that both worked through the semester.

### Mikhail Fadin (`chessnok`) — 1.0

**Domain owner:** Backend + MCP server.

**Merged PRs (semester window): 22 / 5 ✓** — dominant PR contributor.

Timeline (all in May 16-18):
- 2026-05-16: 15 PRs including PR #9 "Move MCP server into a separate top-level module", PR #13 "test: pytest unit tests for backend (excl. mcp)", PR #15 "test: add pytest unit tests for MCP module (closes #12)" — note the formal `closes #12` syntax — plus many feature commits.
- 2026-05-17: continued backend + MCP feature push.
- 2026-05-18: 7 final PRs including PR #57 "fix(mcp): paraphrase Telegram snippets without exposing", PR #55 "fix(backend): lower memory retrieval threshold 0.7 → 0...", PR #59 "feat(mcp,backend): get_user_memory MCP tool for agent-side memory".

You carry the bulk of backend + MCP work: MCP server modularization, pytest infrastructure for both backend and MCP, backend memory-retrieval tuning, agent-side memory tooling. Many of your PR titles follow conventional commit prefixes (`feat:`, `fix:`, `test:`, `closes #N`) — disciplined commit hygiene.

You also initialized the repository on 2026-02-12 ("init project" + same-day "setup CI and add .gitignore") — early project setup that earned the team the full R+Q-§4 / DP-§6 CI credit.

**Issues (closed as assignee): 14 / 5 ✓** — highest issue count on the team.
**Reviews: 9 total, 5 meaningful ✓** — meets the threshold.

**Code Feedback.**
- `mcp/app/server.py:1-5` — the module docstring records the architectural decision explicitly: "Tools do NOT touch the database directly. They talk to the backend over HTTP using a shared INTERNAL_API_TOKEN." That single line is the security boundary documented in the place it's most likely to be re-read.
- `mcp/app/server.py:19-76` — the MANDATORY system instructions for the agent are sophisticated prompt engineering: user-context policy (treat injected facts as authoritative, don't re-ask), source-of-truth policy (gov / official + recent ≤ 12 months for jurisdictional facts), and a citation/paraphrase rule for Telegram-derived snippets that prevents the agent from leaking `chat_id`/`doc_id`. The tool-selection cheat sheet at the end is a nice touch for agent reliability.
- `mcp/app/server.py:81-120` (`get_user_email`) — UUID validation up-front, structured `{"email": "", "error": "..."}` returns instead of exceptions, `httpx.AsyncClient` with explicit `timeout=settings.REQUEST_TIMEOUT_SECONDS`, `X-Internal-Token` header for backend-side authorization.
- **To improve.** PR cadence. All 22 of your merged PRs landed in the 3-day window, but `git log master` shows you initialized the repo on 2026-02-12 with CI setup. The team did the work — it just stayed on private branches until the end. For the next project: open a **draft PR** per feature on day 1 (even if the code is incomplete), so teammates can review incrementally and DP-§3 (regularity) doesn't go to 0/6. Draft PRs don't trigger CI; they're free to keep open.

### Valentin Hilko (`ValikProgrammer`) — 1.0

**Domain owner:** Telegram scraper + frontend + RAG pipeline.

**Merged PRs (semester window): 10 / 5 ✓**

Timeline (all in May 16-18):
- 2026-05-16: 7 PRs including PR #3 "Telegram chat export to CSV", PR #4 "Telegram chat expansion code", PR #8 "mv telegram scraper to research/telegram_scrapper, fix ..." — the Telegram scraper workstream + LFS infrastructure for large CSVs.
- 2026-05-17 + 2026-05-18: 3 PRs including PR #47 "Pull request on TG module refactor", PR #54 "frontend: remove Browse templates, fix chat selection, ...", PR #61 "Add shared password policy for backend and frontend auth".

Your scope: Telegram scraper module (the data-acquisition layer for the RAG pipeline), frontend chat UI, and shared auth password policy.

`git log master` shows your earliest commit on 2026-02-12 ("added notion") + substantive Telegram data work on 2026-05-12 ("Parsed t.me/cylaw chat last 1.5k messages") + 2026-05-14 ("reparsed all chats") — engagement throughout the semester, not just the merge window.

**Issues (closed as assignee): 11 / 5 ✓**.
**Reviews: 23 total, 6–7 meaningful ✓** — exceeds the threshold.

**Code Feedback.**
- `research/telegram_scrapper/telegram_scrapper/export.py:45-57` — `coerce_chat_entity` documents a real Telethon-specific gotcha: numeric peer IDs as strings fail (`_get_entity_from_string`), passing int uses the correct MTProto path. That's exactly the kind of comment that earns its keep when someone debugs this in six months.
- Defensive env-parsing utilities: `_env_int` (lines 60-67) cleanly distinguishes "missing", "empty", and "invalid" by returning `None` for all three; `_message_text_or_caption` (lines 70-74) handles the Telethon action-message vs text-message distinction explicitly. Throttling constants exposed at module top (`DEFAULT_SLEEP_BETWEEN_MESSAGES_NUMBER = 500`, `DEFAULT_SLEEP_BETWEEN_MESSAGES_DURATION_SEC = 10.0`) — overridable from CLI, sane defaults.
- Frontend tests use Vitest + MSW-style API mocking — proper testing tooling for a React 19 SPA, not just shallow render tests.
- **To improve.** The late-stage frontend refactors (PR #54 "remove Browse templates, fix chat selection", PR #55 "...") suggest the integration shape wasn't pinned down early. Integration tests for the chat-selection / auth flows added before the refactor would have caught the rendering issue at PR #20-level, not PR #54. Same general feedback as Mikhail: the work is solid; even within "we developed privately", earlier integration checkpoints would have helped.

---

## Team Note

All 32 merged PRs landed in a 3-day window even though the repository was initialized on 2026-02-12 with CI setup the same day. This is the disciplined-late-sprint shape: the codebase has 5 specialized CI workflows with path filtering, 62% formal `Closes #N` syntax, 75% peer review coverage, 1:1 test-mirror-production-layout organization, and conventional commit prefixes throughout. The work is genuinely there — but it was done on private branches and merged in bulk at the end.
