# SARVAS microservices monorepo

SARVAS has two application services with an HTTP boundary, a browser application and a disposable execution runtime. The monorepo groups code by these existing responsibilities so each service can be built and tested separately while cross-service changes remain one review. This follows the boundary and ownership principles in [Encore's microservices monorepo article](https://encore.dev/articles/microservices-monorepo); it does not introduce the Encore framework or rewrite the Python backend.

## Repository layout

```text
services/
  ui/               React application, Vite builds, Node SSR renderer
  auth/             Existing FastAPI backend, including authentication
  migration/        Empty, reserved for migration tooling
  sandbox/          Go pipeline, agent-service, agent-cli and agent-runner
    image/          Disposable runner image and restricted build context
Liquibase/          Empty, reserved for database changelogs and SQL
libs/               Empty, reserved for shared libraries
openbaw/            Empty, reserved for future work
deploy/             Compose and Render deployment definitions
scripts/            Operator setup and validation
docs/               Architecture, operations and decisions
```

The Go runner stays in the agent module because it shares the provider, configuration and guardrail implementation with the orchestrator. It is a separately built executable and sandbox image, not a continuously running API. The Node renderer stays with the browser app and ships with FastAPI because FastAPI starts it on loopback and proxies page requests to it.

The four direct children of `services/` are `ui`, `auth`, `migration` and
`sandbox`. `Liquibase/`, `openbaw/`, `libs/` and `services/migration/` are
intentionally empty. No SQL scripts, changelogs or migration process have been
introduced. Empty directories exist locally but Git does not track them.

`auth` currently contains the complete FastAPI backend, including repository
workflows and indexing. This layout does not claim that authentication has been
extracted into a separately deployed service. The current API and sandbox HTTP
boundary remains intact.

## Ownership and communication

| Component | Owns | Calls |
|---|---|---|
| API | OAuth, encrypted sessions, CSRF, repository authorization, roles, README changes, SQLite task records and audit log, repository checkout and FTS index | GitHub as the user; agent over authenticated HTTP; local SSR renderer |
| Agent | Model adapters, Build planning and execution, approval state machine, GitHub App credentials, per-repo installation tokens, in-memory pipeline state | Model providers, GitHub as the App, Docker or Modal |
| Web app | Pages, hydration and SSR rendering | Public API; renderer fetches API data over loopback |
| Runner | One task's restricted workspace and model loop | Model provider while generating; checks run without network |

Ask follows API authorization → local retrieval → agent `/v1/ask` → model → API citation validation. Build follows API authorization → agent task creation → sandbox planning → human plan approval → implementation and checks → human diff approval → App-authored PR. README creation/deletion is a separate API-owned workflow using agent drafting/checking.

The API never imports Go internals or reads agent worktrees. The agent does not open the API database. Internal HTTP requests carry the service bearer token, never the user's GitHub token. The public API remains responsible for deciding who may see or approve a task; the agent must remain private.

## Internal contract

The caller is `services/auth/sarvas_web/agent_client.py`; handlers are in `services/sandbox/internal/service/`. Existing wire formats and routes are unchanged.

| Method and route | Purpose |
|---|---|
| `GET /healthz` | Agent health |
| `GET /v1/capabilities` | Provider, code disclosure, Build availability |
| `POST /v1/readme/draft` | Repository facts to Markdown |
| `POST /v1/readme/check` | Content to problems list |
| `POST /v1/ask` | Question and retrieved context to answer |
| `POST /v1/tasks` | Create Build task; returns 202 |
| `GET /v1/tasks/{id}` | Poll pipeline task |
| `POST /v1/tasks/{id}/decision` | Plan or changes approval/rejection |

Coordinate contract changes across both implementations. Add optional fields before making them required; keep consumers compatible with the previous deployed version during rollouts. Tests live with each service; Go service tests exercise the HTTP lifecycle with fake models and sandboxes, while Python workflow tests exercise authorization and the caller using a fake agent. These are not a generated, cross-language contract test suite.

## Development and deployment

Run commands from the SARVAS directory:

| Command | Scope |
|---|---|
| `make install` | Python environment and browser dependencies |
| `make build-agent` | All three Go binaries |
| `make build-web` | Browser and SSR bundles |
| `make test-agent` | Go vet and tests |
| `make test-api` | Python tests |
| `make test-web` | Browser unit tests and both production bundles |
| `make test` / `make lint` | Whole project checks |
| `make run-service` / `make run-web` | Agent / API process |
| `npm --prefix services/ui run dev` | Vite development server |
| `docker compose build web` / `docker compose build agent` | Independently build application images |

Compose service names, ports and persistent volume locations are unchanged. Container paths such as `/app/client/dist` intentionally differ from source paths. Root config paths remain relative to the config file. Existing local configs must change `web.clientDist` from `./client/dist` to `./services/ui/dist`. Recreate a Python virtual environment after moving a checkout if its console scripts still point to the old path; Make uses Python module invocation for checks. Vercel's project root changes to `SARVAS/services/ui`; Render retains its existing root and Dockerfile path.

For CI, web changes select `test-web` and the web image; API changes select `test-api` and the web image; agent changes select `test-agent`, agent and sandbox images. Shared config, deployment, contract or root tooling changes require all affected checks. This dependency selection is a policy for future CI; no hosted CI workflow is installed by this restructuring.

## Remaining coupling

The shared config schema and filesystem kill switch remain explicit operational dependencies. API records are durable in SQLite, but active agent tasks and daily Build counters are held in process memory. Restarting the agent loses active pipeline state; independently scaling it requires durable task storage, globally unique task identifiers and a queue or ownership strategy. SQLite and local index directories also constrain API replication.

Compose provides separate application deployments. Render still runs API, agent and renderer together; it is a compatibility deployment, not evidence of independent scaling. A future auth extraction needs an explicit session-validation contract and ownership of workflow data; moving folders does not supply those boundaries. Durable task recovery and service contract checks remain separate work.
