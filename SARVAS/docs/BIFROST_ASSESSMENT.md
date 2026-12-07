# Bifrost assessment for SARVAS

Assessment date: 3 December 2026.

## Recommendation

Keep Bifrost optional. The monorepo restructuring does not require an AI gateway, and the current provider abstraction already supports SARVAS's direct model calls. Pilot a separately deployed Bifrost gateway when provider outages, multiple paying teams or centralized spending controls become operational requirements. Do not make it a prerequisite for local Ollama or offline simulation.

Bifrost offers an OpenAI-compatible gateway, provider routing, virtual keys, budgets and observability. Its overview distinguishes these from enterprise capabilities such as clustering, identity integration and audit logs. Select the required edition before assuming those features are available. [Bifrost overview](https://docs.getbifrost.ai/overview)

## What SARVAS already does

`services/sandbox/internal/ai/ai.go` defines `Provider.Generate` and implementations for Gemini, Ollama and OpenAI-compatible endpoints, including a Baseten endpoint alias. Gemini and OpenAI calls retry selected overload responses four times after the initial attempt. The OpenAI adapter consumes streamed text, requests JSON output where needed and counts reported tokens, falling back to a character estimate.

The API owns access checks, repository retrieval and citations. The agent owns the model interaction and Build state machine. Ask and README drafting call the provider from the agent service. Build planning and implementation call it from `agent-runner` inside Docker or Modal. Provider settings and an AI key reach the runner through its runtime configuration. This second call location is essential to gateway adoption.

Task limits and planning/implementation token budgets already exist, but they are not monetary budgets across providers. The in-memory agent store also makes daily Build counting and active tasks restart-sensitive. Bifrost would not fix task persistence, authorization, citation quality or sandbox isolation.

## Where the gateway would help

| Need | Current behavior | Assessment |
|---|---|---|
| Model API normalization | Native Gemini/Ollama plus generic OpenAI adapter | Limited immediate benefit; no adapter rewrite is necessary for a pilot |
| Provider outage recovery | Retries against one configured provider | Useful when approved alternate models can satisfy the same output contract |
| Team spending controls | Request limits and approximate token budgets | Useful, but requires trusted team attribution and scoped credentials |
| Provider credential management | Runtime AI key reaches the runner | Gateway can hold upstream keys; runner should receive only a restricted gateway credential |
| Usage and latency visibility | Application audit and task results | Useful for provider cost/error analysis; prompts require separate privacy controls |
| Semantic cache | Retrieval is repository and revision dependent | Leave off initially; similarity alone cannot establish authorization or freshness |

Retries and fallbacks have separate budgets in Bifrost, and each fallback can retry independently. SARVAS's own retry loop would multiply those attempts. A pilot must set one bounded retry policy and an overall deadline rather than enabling both layers at generous defaults. [Retries and fallbacks](https://docs.getbifrost.ai/features/retries-and-fallbacks)

## Proposed placement

```text
API → agent service → Bifrost → approved model provider
          ↓
     Docker or Modal runner → Bifrost → approved model provider
```

Use Bifrost as an HTTP service rather than embedding its Go SDK into every runner. SARVAS's existing OpenAI adapter appends `/chat/completions` to `AI_BASE_URL`; validate the selected gateway version's compatible base path, authentication and provider-qualified model name with this exact client. A Baseten integration can be evaluated through Bifrost's custom OpenAI-compatible provider configuration. That capability is not proof that SARVAS's streaming and JSON behavior works unchanged. [Custom providers](https://docs.getbifrost.ai/providers/custom-providers)

A Compose hostname reachable by the agent is not necessarily reachable by containers created in the separate Docker-in-Docker daemon. Verify runner DNS and network access explicitly. Modal runners cannot reach a developer's loopback or Compose network; the existing Modal backend uses a TLS hostname allowlist for remote inference. A hosted gateway needs authenticated HTTPS reachable from Modal and inclusion in that allowlist. Checks must remain network-disabled.

## Required integration controls

1. Preserve `AI_SEND_CODE` enforcement. `config.AI.Remote()` currently classifies the OpenAI adapter as remote even when its URL is a local gateway. Keep that conservative behavior: a local gateway can forward code to external providers. Fallbacks must stay inside the approved disclosure policy, and the UI must describe possible destinations rather than imply a single fixed provider.
2. Keep GitHub credentials out of Bifrost. Only model traffic belongs there. Issue restricted gateway credentials to runners; upstream provider keys should stay in the gateway. The existing single AI key cannot provide trustworthy per-user accounting without additional application plumbing.
3. Keep SARVAS approvals, protected-path checks, branch rules, diff pinning and citation checks in their current owners. Bifrost's optional agent/MCP functionality is unnecessary for this integration.
4. Disable prompt/response persistence initially. Configure content logging at both the client and every enabled observability connector; inspect virtual-key/project overrides, request override permissions and object-storage retention. Do not export authorization headers. A global content switch alone does not govern every export path. [Content logging](https://docs.getbifrost.ai/features/observability/content-logging)
5. Leave response caching disabled until keys include repository, commit, authorization scope, prompt version and model, with tested invalidation. Never reuse Build mutations or approval decisions as cached model results.
6. Preserve context cancellation, streaming errors, JSON parsing and token budgets. An upstream fallback can change output quality; run the same citation and guardrail checks regardless of the provider used.

## Pilot and adoption gate

Start with synthetic repositories and a pinned gateway release. Compare direct and gateway calls for Ask, README, Build planning and implementation. Measure end-to-end latency, provider failures, billed usage and operator maintenance effort; vendor overhead benchmarks do not estimate this application's benefit.

Before adoption, demonstrate streamed text and usage handling, valid JSON responses, timeouts/cancellation, bounded retries, allowed-provider fallback and rejection when code-sharing consent is absent. Verify both Docker and Modal runners can reach the gateway without broadening check-container networking. Inspect actual logs and exports to confirm source code, prompts and credentials are absent. Test budget enforcement and reject spoofed team attribution.

Keep direct-provider settings as the rollback path. Switch back for new work and drain or explicitly fail in-flight tasks; do not replay approvals or PR creation. Add an optional deployment profile only after the pilot passes. Production adoption is justified when measured reliability or governance gains exceed the extra hosting, upgrades, monitoring and potential enterprise licensing costs. No gateway is installed or enabled by this assessment.
