# SARVAS

SARVAS is an AI coding platform: use it at
[sarvas.chinmaybharadwaj.in](https://sarvas.chinmaybharadwaj.in), or host it
yourself. People who don't write code can
ask questions about a repository, or describe a change in plain English. The
engineers who own the code keep the final say: SARVAS only ever opens a pull
request, and GitHub branch protection decides who can approve and merge it.

- **Ask.** Questions about a repository are answered from a local index of its
  code, docs and dependencies, with file paths and line links. If the code
  doesn't support an answer, SARVAS says so instead of guessing.
- **Request a change.** You describe a feature, bug or UI change and how you'll
  know it's done. The agent asks questions if anything is unclear, then shows a
  plan with acceptance criteria and a risk level. Once the plan is approved
  (by an engineer if it's medium risk), it makes the change in an isolated
  sandbox and runs the repository's checks. You then review the diff. Approving
  the diff opens a pull request that lists the task, changed files, test
  results, risks and limitations.
- **README.** Add or delete a `README.md` with an exact-diff preview. This is
  the original workflow and is unchanged.
- **Dashboard.** Shows your GitHub name, verified email, organizations, role
  and authorized repositories. It also says which AI model is used and whether
  code leaves your servers. Each task has its own page tracking its status,
  and there is an audit log.

It never asks for a GitHub password, never pushes to a default branch, and
can't approve or merge anything.

**Use it:** sign in at [sarvas.chinmaybharadwaj.in](https://sarvas.chinmaybharadwaj.in).
On the hosted site, repository code is sent to the AI provider (Baseten) and
Build tasks run in [Modal](https://modal.com) sandboxes.

**Host it yourself (optional):** to keep code on your own servers, use
[Docker Compose](docs/SELF_HOSTING.md), run [locally from source](#run-from-source),
or use [Vercel + Render](#deploy-free-page-on-vercel-backend-on-render) with
Modal for Build. [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)
explains how it works and its security model.

## Quick start (Docker Compose)

```bash
cd SARVAS
python3 scripts/setup.py          # guided: GitHub App, model, storage, roles → .env; then validates
docker compose --profile local-ai up -d --build    # drop the profile if you don't use the bundled Ollama
```

Open the address you configured (default <http://localhost:8765>). See
[docs/SELF_HOSTING.md](docs/SELF_HOSTING.md) for the GitHub App settings,
upgrades, backups, troubleshooting and how to revoke access.

See [monorepo boundaries and development](docs/MONOREPO.md) and the
[Bifrost assessment](docs/BIFROST_ASSESSMENT.md).

## How it fits together

```
 Browser (React) ──► web: FastAPI ─────────────────────────────┐   all state on your disk:
   dashboard, Ask,      GitHub sign-in (OAuth, as the user)      │   SQLite (sessions, tasks, audit),
   tasks, approvals     RBAC + every repo access re-checked      │   repo checkouts + full-text index
                        with the user's own GitHub token         │
                        local index → retrieval → citations      │
                                │  excerpts / task requests only │
                                │  (never a user token)          │
                                ▼                                │
                     agent: Go agent-service ◄───────────────────┘
                        AI provider: Ollama (self-hosted) | Gemini (only with consent) | sim
                        Build pipeline: plan → approve → implement → checks → approve → PR
                        GitHub App: per-repo token, contents + PRs only; no merge/review API
                                │ mutual TLS
                                ▼
                     sandbox-docker: throwaway containers, read-only root, no capabilities,
                        checks without network; the host Docker socket is never mounted
```

| Part | Stack |
|---|---|
| `services/ui/` | React 19 + Vite, server-rendered: FastAPI forwards each page request to a small Node renderer (`services/ui/server.js`, loopback only), which fetches the session and page data from the API and returns the HTML; the browser then hydrates it. If the renderer is down or Node isn't installed, pages render in the browser instead. No UI library, strict CSP, and model output is never rendered as HTML |
| `services/auth/` | Python 3.12, FastAPI, httpx, cryptography, stdlib `sqlite3` (FTS5 for the index) |
| `services/sandbox/` | Go (Modal SDK for hosted sandboxes): AI providers, guardrails, GitHub App client, sandbox, pipeline |
| `services/sandbox/image/` | The sandbox image (agent-runner plus git; add your repositories' toolchains) |
| `deploy/compose/`, `docker-compose.yml` | Self-hosted stack |
| `deploy/render/`, `services/ui/vercel.json` | Free hosted demo (no Build tasks) |

## Roles

| | Requester (anyone allowed in) | Engineer | Admin |
|---|---|---|---|
| Ask, request changes, see own tasks | ✓ | ✓ | ✓ |
| Approve the plan of their own **low-risk** task, and its diff (opens a PR) | ✓ | ✓ | ✓ |
| Approve **medium-risk** plans, decide on anyone's task, see all tasks | | ✓ on repos they can push to | ✓ on repos they can push to |
| Full audit log, kill switch, delete a repo's local index | | | ✓ |
| Approve or merge the pull request | GitHub decides (branch protection) | GitHub decides | GitHub decides |

High-risk requests are declined: anything that touches authentication,
payments, infrastructure, CI or credentials. Configure roles with
`SARVAS_ENGINEERS` / `SARVAS_ADMINS`. Engineer powers on a repository also
need GitHub push access to it.

## Demo mode (no GitHub account needed)

To let anyone try the whole flow, set `SARVAS_DEMO_REPO` and `SARVAS_DEMO_TOKEN`.
A **Try the demo** button then appears on the sign-in page.

1. Create a throwaway repository, e.g. `you/sarvas-demo`, containing a small app and a README.
2. Install the SARVAS GitHub App on it. Build tasks use the App to open pull requests.
3. Create a bot GitHub account and add it as a collaborator. Give it a fine-grained PAT
   for **only that repository**, with Contents and Pull requests set to read/write.
4. Set `SARVAS_DEMO_REPO=you/sarvas-demo` and `SARVAS_DEMO_TOKEN=<the PAT>`.

All visitors share one `demo visitor` account (a requester, so medium-risk plans
wait for an engineer). They can see each other's tasks, and the hourly limits are
shared, so one person can't run up your AI bill by clicking again. The server
refuses any other repository for this account, even public ones. Every change still
ends as a pull request on the demo repo, so close or reset them from time to time.

## Run from source

Prerequisites: Python 3.12 with [uv](https://docs.astral.sh/uv/), Node.js 22+,
Go 1.25+, git 2.31+. Docker is needed only for Build tasks and `agent-cli`.

```bash
cp config.example.json config.json
cp .env.example .env              # fill in GitHub App credentials; AI_PROVIDER=sim to try without a model
make install && make run          # agent-service + FastAPI (+ page renderer) on http://localhost:8765
```

For hot reload, run `make run-service` and `make run-web`, then
`npm --prefix services/ui run dev`. Set `web.baseUrl` and the App callback to
`http://localhost:5173`. The Vite dev server renders in the browser; server
rendering needs `npm run build` (FastAPI then starts the renderer on port
`web.ssrPort`, 8767; set it to 0 to turn server rendering off).

## agent-cli (terminal pipeline)

```bash
make sandbox-image
./services/sandbox/bin/agent-cli -config config.json -repo ./my-project -task "add a --version flag"
./services/sandbox/bin/agent-cli -config config.json -repo owner/name  -task "fix the README typo"   # needs github.appId etc.
```

## Deploy free: page on Vercel, backend on Render

The browser talks only to the Vercel address. Vercel serves the static files
(scripts, images, video) and forwards everything else (pages, `/api/*` and
`/auth/*`) to Render, which renders the pages. The sign-in cookie is first-party.

1. **Render** (New → Web Service → Docker): Root Directory `SARVAS`, Dockerfile
   `deploy/render/Dockerfile`, build context `.`, Free instance. Set these
   environment variables: `SARVAS_PUBLIC_URL` (your Vercel address),
   `GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET`, `GEMINI_API_KEY` (or
   `AI_PROVIDER=sim`), `WEB_ENCRYPTION_KEY` (`openssl rand -base64 32`),
   `SARVAS_ALLOWED_USERS`, and optionally `SARVAS_ENGINEERS`,
   `SARVAS_ADMINS` and `AI_SEND_CODE=true`. Without `AI_SEND_CODE=true`, Ask
   stays off with Gemini.
2. **Vercel:** point the three rewrites in `services/ui/vercel.json` at your Render
   address, then import the repo with Root Directory `SARVAS/services/ui`.
3. **GitHub App** callback: `https://<your-vercel-address>/auth/callback`.

Limits: Render has no Docker, so **Build tasks are off** there. The free
instance sleeps after 15 minutes, so the first request may time out (reload
once). Pages are rendered there too, so a sleeping instance delays the first page,
not just the first API call. Its disk is wiped on restart, so sessions, tasks and the index start
fresh.

## Tests and checks

```bash
make test    # go vet + go test, pytest (Python), and a production build of the page
make lint    # gofmt, go vet, ruff, mypy
```

The tests don't need network access, credentials or Docker. They use real git
repositories on disk, a fake GitHub API, a fake sandbox and fake models. See
[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md#what-is-tested) for coverage.

## Layout

```text
SARVAS/
  services/
    ui/                   React app and Node SSR renderer
    auth/                 FastAPI backend, authentication, workflows and index
    migration/            Empty for now
    sandbox/              Go pipeline, service, CLI and runner
      image/              Sandbox Dockerfile
  Liquibase/              Empty for now
  libs/                   Empty for now
  openbaw/                Empty for now
  deploy/                 Compose and Render images and config
  scripts/                Setup and validation
  docs/                   Architecture, operations and Bifrost assessment
```

## License

Apache License 2.0 — see [LICENSE](../LICENSE)
