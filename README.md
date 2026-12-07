# <span style="color:hsl(290,80%,58%)">llm-deep-agent</span>

<img src="image/spring-logo.png" alt="logo" width="80"/>

Autonomous agentic orchestration service, built on Spring Boot 4.1.2. `llm-deep-agent` (Maven
artifact `llm-deep-agent`, Spring application name `llm-orchestrator`) runs multi-step **ReAct**
(Reason + Act) loops that plan, call an LLM gateway, retrieve grounded context, invoke external
tools over MCP, delegate to nested sub-agents, and — optionally — remember facts across runs. It
does not host a model itself: every LLM call is proxied through `llm-gateway-core`, every
retrieval-augmented answer through `llm-rag-pipeline` (and, where enabled, `llm-rag-graph`), and
every external side-effecting action through an MCP tool server. This service's job is purely the
**orchestration** — the control loop, the state machine, the safety gates, and the routing that
sits between "user asks a question" and "the right sequence of downstream calls happens, in the
right order, with a human in the loop where it matters."

Port: **8090** | Context path: `/orchestrator/v1` | Base API path: `/api/v1/agent`

---

<a id="table-of-contents"></a>
## <span style="color:hsl(68,80%,50%)"><a name="h-00-table-of-contents"><img src="images/icons/heading/README/00-table-of-contents.svg" height="36" align="middle" alt="Table of Contents"></a></span>

1. 🤖 [What is an agent orchestrator, and what problem does it solve?](#what-is-an-agent-orchestrator-and-what-problem-does-it-solve)
2. 💡 [What is ReAct?](#what-is-react)
3. 🏗️ [System architecture](#system-architecture)
4. 🤖 [The agent loop in detail](#the-agent-loop-in-detail)
5. 🚪 [Integration point: the gateway (`GatewayClient`, `PlatformTokenService`)](#integration-point-the-gateway-gatewayclient-platformtokenservice)
6. 🤖 [Integration point: RAG and hybrid RAG (`RagClient`, `GraphRagClient`)](#integration-point-rag-and-hybrid-rag-ragclient-graphragclient)
7. 🛡️ [Integration point: MCP tools (`ResilientToolCallbackProvider`, `McpTokenService`)](#integration-point-mcp-tools-resilienttoolcallbackprovider-mcptokenservice)
8. 🧠 [Long-term memory (`LongTermMemoryService`)](#long-term-memory-longtermmemoryservice)
9. 🔹 [Request lifecycle — sequence diagram](#request-lifecycle--sequence-diagram)
10. 🔹 [Human approval gate](#human-approval-gate)
11. 🤖 [Sub-agent delegation](#sub-agent-delegation)
12. 🔹 [Context compaction](#context-compaction)
13. 🛡️ [Resilience: circuit breakers, retries, timeouts](#resilience-circuit-breakers-retries-timeouts)
14. 🔐 [Security posture](#security-posture)
15. 📚 [Configuration reference](#configuration-reference)
16. 🔹 [Feature flags](#feature-flags)
17. 📈 [Operational concerns: recovery, retention, observability](#operational-concerns-recovery-retention-observability)
18. ⚠️ [Known gaps and rough edges](#known-gaps-and-rough-edges)
19. 🧰 [Port map and tech stack](#port-map-and-tech-stack)

---

<a id="what-is-an-agent-orchestrator-and-what-problem-does-it-solve"></a>
## <span style="color:hsl(205,80%,58%)">1. 🤖 <a name="h-01-what-is-an-agent-orchestrator-and-what-problem-does-it-solve"><img src="images/icons/heading/README/01-what-is-an-agent-orchestrator-and-what-problem-does-it-solve.svg" height="36" align="middle" alt="What is an agent orchestrator, and what problem does it solve?"></a></span>

<p align="center">
  <img src="image/workflow-vs-agents.png" alt="Workflow: an orchestrator fans out to LLM calls in predefined paths and a synthesizer joins them. Agent: an LLM call chooses a tool action, gets feedback, and loops until done" width="640"/>
</p>

<p align="center"><sub>This service sits on the right-hand side: the model decides the next action on every turn, inside the
safety rails described below. Diagram: <a href="https://docs.langchain4j.dev/tutorials/agents">LangChain4j — Agents and agentic AI</a>, Apache-2.0.</sub></p>

A single LLM call is stateless and single-shot: you send a prompt, you get a completion, the
interaction ends. Most non-trivial tasks — "find out why deployment X is stuck and reschedule it
if the assignee is on leave," "summarize this repository's health and open an issue for anything
concerning" — cannot be solved in one shot. They require the model to:

<ul>

- gather information it doesn't have yet (by calling tools or retrieving documents),
- decide what to do next based on what it just learned,
- possibly take an action with real-world side effects (create an issue, send a notification,
  reschedule a deployment),
- and do all of this over several turns, keeping track of what has already happened.

</ul>

An **agent orchestrator** is the piece of software that owns this multi-turn loop on the model's
behalf: it persists the running state of a task ("run"), decides what the model is allowed to see
and do at each turn, dispatches the model's chosen action to the right downstream system, feeds the
result back, and enforces the operational guardrails (iteration caps, token budgets, human sign-off
on risky actions, protection against prompt injection) that a raw chat completion API gives you
none of. `llm-deep-agent` is exactly this: an `AgentRun`/`AgentStep`-shaped state machine
(`AgentLoopExecutor`) wrapped around a routable set of downstream capabilities
(`RoutingStrategyChain`), sitting in front of three other services on the same platform
(`llm-gateway-core`, `llm-rag-pipeline`/`llm-rag-graph`, and `llm-mcp`'s tool servers) so that none
of them need to know anything about multi-step planning, approval workflows, or long-running state
— they each just answer one request at a time, and this service is what turns a sequence of those
answers into a completed task.

Concretely, this service solves:

<ul>

- **State that survives the request.** A run started by `POST /agent/run` returns immediately with
  status `RUNNING`; the loop itself executes on a background virtual thread and is driven purely by
  what's already persisted in PostgreSQL (`agent_run`, `agent_step`, `agent_task`,
  `approval_audit`, `agent_artifact`). Because `AgentLoopExecutor.continueRun(long runId)` rebuilds
  its entire working state from the database on every call, a run can be resumed from a different
  thread, a different request, or after the whole process has been restarted (see
  `AgentRunRecoveryRunner` below) — nothing about a run's progress lives only in memory.
- **A stable action surface across heterogeneous backends.** The planner LLM only ever sees one
  flat menu of possible next actions (`AgentAction`); it doesn't need to know that `MCP_TOOL` might
  resolve to a GitHub call or an HR system call, or that `RAG_GENERATE` and `GATEWAY_LLM` hit two
  entirely different downstream services. `RoutingStrategyChain` (a GoF Chain of Responsibility
  over one `RoutingStrategy` bean per action) is what maps the model's abstract choice onto a
  concrete HTTP/MCP call.
- **Guardrails a bare LLM API doesn't have.** Hard iteration and token budgets
  (`agent.max-iterations`, `agent.max-total-tokens`), a human approval gate in front of MCP tool
  calls, prompt-injection screening on both the initial user prompt and every tool observation that
  re-enters the transcript, and SSRF-safe outbound HTTP clients.
- **Bounded context growth.** `ContextCompactor` folds older steps into a rolling LLM-generated
  summary once a run's step count crosses a threshold, so a run's iteration budget can be raised
  without the planner's own context window becoming the limiting factor.

</ul>

---

<a id="what-is-react"></a>
## <span style="color:hsl(343,80%,58%)">2. 💡 <a name="h-02-what-is-react"><img src="images/icons/heading/README/02-what-is-react.svg" height="36" align="middle" alt="What is ReAct?"></a></span>

**ReAct** stands for **Re**asoning + **Act**ing. It is a prompting pattern for LLM-based agents
where the model alternates between two phases in a loop:

| Phase      | What happens                                                                                                                                     |
|------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| **Reason** | The LLM looks at the goal and the history of what has happened so far, then decides what the single best next action is (and why).               |
| **Act**    | That action is executed — calling a tool, querying a database, generating text, writing a file — and the result (the *observation*) is recorded. |

The loop repeats: the LLM reasons about the new observation, picks the next action, acts, observes,
and so on — until it has enough information to produce a final answer.

In this codebase, "Reason" is one `GatewayClient.query(...)` call in `AgentLoopExecutor.plan(...)`,
whose response is parsed into a `PlannedAction` (`{action, toolName, input, reasoning}`); "Act" is
`RoutingStrategyChain.dispatch(...)` handing that decision to whichever `RoutingStrategy` bean
`supports()` the chosen `AgentAction`; and "Observe" is the resulting `StepResult.observation()`
being persisted as an `AgentStep` and appended to the next turn's transcript. The LLM does not need
to know the full solution upfront — it can explore, discover new information, correct course, and
handle multi-step tasks the way a human analyst would, one step at a time.

---

<a id="system-architecture"></a>
## <span style="color:hsl(120,80%,58%)">3. 🏗️ <a name="h-03-system-architecture"><img src="images/icons/heading/README/03-system-architecture.svg" height="36" align="middle" alt="System architecture"></a></span>

`llm-deep-agent` does not implement an LLM, a retriever, or any of the tools it calls — it composes
calls to four other systems, each already deployed as its own service:

```mermaid
flowchart TB
    subgraph Caller["Caller"]
        UI["API client / UI<br/>(JWT bearer token)"]
    end

    subgraph Orchestrator["llm-deep-agent (this service) — port 8090"]
        direction TB
        Controller["AgentController<br/>/api/v1/agent/run"]
        Loop["AgentLoopExecutor<br/>ReAct plan/act/observe loop"]
        Chain["RoutingStrategyChain<br/>(Strategy + Chain of Responsibility)"]
        Compactor["ContextCompactor"]
        Guard["PromptInjectionGuard"]
        Memory["LongTermMemoryService"]
        PlatformToken["PlatformTokenService<br/>(Keycloak client-credentials,<br/>'llm-gateway' realm)"]
        McpToken["McpTokenService<br/>(Keycloak client-credentials,<br/>'org-mcp' realm)"]
        DB[("PostgreSQL<br/>agent_run / agent_step / agent_task /<br/>approval_audit / agent_artifact / agent_memory")]

        Controller --> Loop
        Loop --> Chain
        Loop --> Compactor
        Loop --> Guard
        Loop --> Memory
        Loop <--> DB
    end

    subgraph Gateway["llm-gateway-core — port 8080"]
        GW["POST /chat, /query, /embed"]
    end

    subgraph Rag["llm-rag-pipeline — port 8081"]
        RAG["POST /retrieve, /generate"]
    end

    subgraph GraphRag["llm-rag-graph — port 8083"]
        GRAG["POST /rag/query<br/>(Neo4j-backed)"]
    end

    subgraph Mcp["llm-mcp tool servers — ports 8082-8087"]
        MCP["deployment, github, hr,<br/>notification, gmail, travel"]
    end

    subgraph KC["Keycloak"]
        KCGW["'llm-gateway' realm"]
        KCMCP["'org-mcp' realm"]
    end

    UI -- "Bearer JWT" --> Controller
    Chain -- "GatewayClient.chat/query/embed" --> GW
    Chain -- "RagClient.retrieve/generate" --> RAG
    Chain -- "GraphRagClient.query" --> GRAG
    Chain -- "ResilientToolCallbackProvider" --> MCP
    Compactor -- "GatewayClient.query" --> GW
    Memory -- "GatewayClient.query/embed" --> GW
    PlatformToken -- "client_credentials" --> KCGW
    McpToken -- "client_credentials" --> KCMCP
    GW -.token used by.-> PlatformToken
    RAG -.token used by.-> PlatformToken
    GRAG -.token used by.-> PlatformToken
    MCP -.token used by.-> McpToken
```

Every arrow leaving the orchestrator box carries a bearer token acquired by one of the two token
services — never the caller's own inbound JWT. Inbound and outbound authentication are deliberately
separate concerns (see [Security posture](#security-posture)).

---

<a id="the-agent-loop-in-detail"></a>
## <span style="color:hsl(258,80%,58%)">4. 🤖 <a name="h-04-the-agent-loop-in-detail"><img src="images/icons/heading/README/04-the-agent-loop-in-detail.svg" height="36" align="middle" alt="The agent loop in detail"></a></span>

`AgentLoopExecutor.continueRun(long runId)` is the reentrant core. Every call re-derives all state
for that run from `AgentRunRepository` — the run's status, its persisted `AgentStep`s, its token
usage — before doing anything else, which is what makes the loop safe to resume from a cold start,
a different thread, or a different request entirely.

```
User Request (POST /api/v1/agent/run)
        |
        v
[1] Injection Guard
    - PromptInjectionGuard.isQuerySafe() checks the prompt against app.security.injection-guard.patterns
    - Rejected immediately if matched (run never created, no LLM call made)
        |
        v
[2] Run Created (PostgreSQL: agent_run row, status=RUNNING)
    - Submitted to AgentLoopExecutor.continueRun on agentRunExecutor (virtual-thread-per-task)
    - POST /agent/run returns immediately with the freshly created run (status=RUNNING)
        |
        v
[3] ReAct Loop — executeLoop(runId), one iteration per pass:
    |
    +---> Re-read RunControlState (status, totalTokensUsed) from the DB
    |      - status no longer RUNNING (cancelled externally)? -> loop returns, does nothing further
    |      - totalTokensUsed >= agent.max-total-tokens?        -> finish(INCOMPLETE)
    |
    +---> [REASON] plan(run, steps, context)
    |      - ContextCompactor.buildTranscript() renders (or summarizes) steps so far
    |      - LongTermMemoryService.recall() prepended on a top-level run's FIRST planning call only
    |      - Prior-session history prepended when sessionId is set (agent.session-history-limit runs)
    |      - GatewayClient.query(userPrompt, plannerSystemPrompt) — the planner call itself
    |      - Response parsed into a PlannedAction {action, toolName, input, reasoning}
    |      - Unparseable JSON is NOT an error: it's treated as a FINAL_ANSWER (fallback)
    |
    +---> [DECIDE]
    |      - action == FINAL_ANSWER?                    -> finish(COMPLETED), exit loop
    |      - AgentProperties.isApprovalRequired(...)?    -> markAwaitingApproval, publish SSE, exit loop
    |      - otherwise                                  -> proceed to ACT
    |
    +---> [ACT] RoutingStrategyChain.dispatch(context, plannedAction)
    |      - GATEWAY_LLM       -> GatewayLlmRoutingStrategy      -> GatewayClient.chat(...)
    |      - RAG_RETRIEVE      -> RagRoutingStrategy              -> RagClient.retrieve(...)
    |      - RAG_GENERATE      -> RagRoutingStrategy              -> RagClient.generate(...)
    |      - GRAPH_RAG_QUERY   -> GraphRagRoutingStrategy         -> GraphRagClient.query(...)
    |      - HYBRID_RAG        -> HybridRagRoutingStrategy        -> RagClient + GraphRagClient (parallel fan-out)
    |      - MCP_TOOL          -> McpToolRoutingStrategy          -> ToolCallbackProvider.call(toolName, args)
    |      - PLAN_TASKS        -> TaskPlanningRoutingStrategy     -> AgentTaskRepository.replaceAll(...)
    |      - FILE_WRITE/READ   -> ScratchpadRoutingStrategy       -> AgentArtifactRepository
    |      - DELEGATE_SUBAGENT -> SubAgentRoutingStrategy         -> AgentLoopExecutor.runSubAgentToCompletion(...)
    |
    +---> [OBSERVE]
    |      - sanitizeObservation() re-runs PromptInjectionGuard on the returned text
    |        before it re-enters the transcript (indirect-injection defense)
    |      - Result persisted as an AgentStep row
    |      - Broadcast via SSE (GET /agent/run/{id}/events, event "step")
    |
    +---> Loop back to REASON, until FINAL_ANSWER, an approval gate, or agent.max-iterations reached
        |
        v
[4] Run finishes: finish(runId, status, finalAnswer)
    - AgentRun.finalAnswer + status persisted; meterRegistry records agent.loop.execution timer
    - SSE "done" event emitted
    - If app.features.long-term-memory-enabled AND status==COMPLETED AND this is a top-level run:
      LongTermMemoryService.remember(finalRun) is scheduled on agentRunExecutor (off the hot path)
```

`executeLoop` runs for at most `agent.max-iterations` turns for a top-level run, or
`agent.sub-agent-max-iterations` for a run created by `DELEGATE_SUBAGENT`. If neither a
`FINAL_ANSWER` nor an approval gate is hit within that budget, the run finishes with status
`INCOMPLETE` and the last step's observation as a best-effort answer. Any uncaught exception
escaping `executeLoop` is caught in `continueRun` and turned into a `FAILED` run rather than
leaving the row stuck at `RUNNING` forever.

---

<a id="integration-point-the-gateway-gatewayclient-platformtokenservice"></a>
## <span style="color:hsl(35,80%,58%)">5. 🚪 <a name="h-05-integration-point-the-gateway-gatewayclient-platformtokenservice"><img src="images/icons/heading/README/05-integration-point-the-gateway-gatewayclient-platformtokenservice.svg" height="36" align="middle" alt="Integration point: the gateway (GatewayClient, PlatformTokenService)"></a></span>

`GatewayClient` (`src/main/java/com/org/llm/deepagent/client/GatewayClient.java`) is a thin
`RestClient` wrapper over `llm-gateway-core`'s HTTP API. It is the **only** way this service talks
to an LLM — Spring AI's OpenAI starter is present on the classpath (for its auto-configured chat
memory beans), but `openai.api-key` is a placeholder; no code path in this service calls OpenAI
directly. `GatewayClient` exposes three operations, all of them Resilience4j-wrapped
(`@Retry` + `@CircuitBreaker`, instance name `gateway`):

| Method                                  | Downstream endpoint | Used by                                                                                                                             |
|-----------------------------------------|---------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| `chat(prompt, systemPrompt, sessionId)` | `POST /chat`        | `GatewayLlmRoutingStrategy` — the `GATEWAY_LLM` action                                                                              |
| `query(prompt, systemPrompt)`           | `POST /query`       | `AgentLoopExecutor.plan(...)` (the planner call itself), `ContextCompactor.summarize(...)`, `LongTermMemoryService.remember/recall` |
| `embed(text)`                           | `POST /embed`       | `LongTermMemoryService` only, for both storing and recalling facts                                                                  |

Every one of these calls carries `Authorization: Bearer <token>` where the token comes from
`PlatformTokenService.getToken()` — this service's own machine identity, not the caller's inbound
JWT. `PlatformTokenService` is a Keycloak OAuth2 **client-credentials** flow client: it POSTs
`grant_type=client_credentials` with `platform.auth.client-id`/`client-secret` to
`platform.auth.token-uri` (the shared `"llm-gateway"` Keycloak realm — the same realm
`llm-rag-pipeline` and `llm-rag-graph` sit behind, which is why one cached token is reused for all
three outbound clients). The token is cached in a single `volatile` `TokenHolder(token, expiresAt)`
record and refreshed 60 seconds (`REFRESH_BUFFER_SECONDS`) before expiry; a `ReentrantLock` ensures
only one thread performs the refresh HTTP call even if many run loops ask for a token at the exact
moment it goes stale. A failed or malformed token response throws `TokenAcquisitionException`
rather than silently returning `null`.

`embed(text)` is deliberately more forgiving than `chat`/`query`: on any failure (retry exhaustion
or an open circuit) its fallback returns `null` rather than propagating, and `LongTermMemoryService`
treats a `null` embedding as "skip this fact" rather than as a failure — long-term memory is
explicitly designed to degrade gracefully rather than ever fail a run.

`GatewayClient`'s constructor calls `UrlAllowlistValidator.validate(properties.getBaseUrl(), ...)`
before the client is even built, so a misconfigured `gateway.base-url` fails application startup
rather than surfacing as a runtime SSRF vector later (see [Security posture](#security-posture)).

---

<a id="integration-point-rag-and-hybrid-rag-ragclient-graphragclient"></a>
## <span style="color:hsl(173,80%,58%)">6. 🤖 <a name="h-06-integration-point-rag-and-hybrid-rag-ragclient-graphragclient"><img src="images/icons/heading/README/06-integration-point-rag-and-hybrid-rag-ragclient-graphragclient.svg" height="36" align="middle" alt="Integration point: RAG and hybrid RAG (RagClient, GraphRagClient)"></a></span>

`RagClient` wraps `llm-rag-pipeline`'s HTTP API (`POST /retrieve`, `POST /generate`), using the
exact same `PlatformTokenService` token as `GatewayClient` (same Keycloak realm). Two actions route
here:

<ul>

- **`RAG_RETRIEVE`** — `RagClient.retrieve(query, topK)` returns raw, ranked chunks with citations
  but no generated answer; `RagRoutingStrategy` serializes the whole `RagRetrievalResult` back to
  the planner as JSON so it can reason over individual sources.
- **`RAG_GENERATE`** — `RagClient.generate(query, topK, conversationId)` asks `llm-rag-pipeline` to
  retrieve *and* generate a grounded answer with a faithfulness check; if the response reports
  `insufficientContext()`, the strategy still returns the best-effort answer, just prefixed with a
  warning, rather than an error.

</ul>

A second retrieval backend, `GraphRagClient`, wraps `llm-rag-graph` — a Neo4j-backed knowledge-graph
service reachable at `POST /api/v1/rag/query`. `GraphRagRoutingStrategy` handles the
`GRAPH_RAG_QUERY` action by serializing the full `GraphRagResponse` (answer, graph context, and
`relevantEntities`) back into the transcript.

`HybridRagRoutingStrategy` (action `HYBRID_RAG`) fans out to **both** retrieval backends
concurrently on `agentRunExecutor` — `RagClient.retrieve` (vector) and, if
`graph-rag.enabled=true`, `GraphRagClient.query` (graph) — via `CompletableFuture.supplyAsync`, then
merges the two result sets into one combined context block (vector chunks first, then the graph
answer/context/entities) that's handed to the planner as a single observation. If either future
fails, the strategy logs a warning and falls back to whatever the vector future had already
produced (`vectorFuture.getNow(...)`), rather than failing the whole step.

Both `RagClient` and `GraphRagClient` are Resilience4j-wrapped (instance names `rag` and
`graph-rag` respectively) and SSRF-validated at construction the same way `GatewayClient` is.

**Important caveat** — see [Known gaps and rough edges](#known-gaps-and-rough-edges): the planner's
own system prompt (`prompts/planner-system.st`, rendered via the `actionEnum` string built in
`AgentLoopExecutor.plannerSystemPrompt()`) currently only advertises
`GATEWAY_LLM|RAG_RETRIEVE|RAG_GENERATE|MCP_TOOL|PLAN_TASKS|FILE_WRITE|FILE_READ|[DELEGATE_SUBAGENT]|FINAL_ANSWER`.
`GRAPH_RAG_QUERY` and `HYBRID_RAG` exist as fully wired `AgentAction` enum values and
`RoutingStrategy` beans, but the planner is never told they're valid choices, so in the current
build the planner LLM will not select them on its own.

---

<a id="integration-point-mcp-tools-resilienttoolcallbackprovider-mcptokenservice"></a>
## <span style="color:hsl(310,80%,58%)">7. 🛡️ <a name="h-07-integration-point-mcp-tools-resilienttoolcallbackprovider-mcptokenservice"><img src="images/icons/heading/README/07-integration-point-mcp-tools-resilienttoolcallbackprovider-mcptokenservice.svg" height="36" align="middle" alt="Integration point: MCP tools (ResilientToolCallbackProvider, McpTokenService)"></a></span>

MCP (Model Context Protocol) tool servers are how this service reaches systems with real side
effects — creating a GitHub issue, rescheduling a deployment, sending a notification. Spring AI's
MCP client starter (`spring-ai-starter-mcp-client`) creates one `McpSyncClient` per connection
configured under `spring.ai.mcp.client.streamable-http.connections.*` (by default: `deployment` at
`MCP_DEPLOYMENT_URL`, `github` at `MCP_GITHUB_URL`; `ticket`/`notification`/`hr`/`gmail`/`travel`
are present in `application.yaml` but commented out).

`McpToolConfig.resilientToolCallbackProvider(...)` is where these clients get turned into the one
`ToolCallbackProvider` bean the planner's tool catalogue is built from:

1. `spring.ai.mcp.client.streamable-http` is configured with `initialized: false` and
   `toolcallback.enabled: false` — Spring AI does **not** auto-initialize clients or build its own
   `ToolCallbackProvider`; `McpToolConfig` does both manually.
2. Each `McpSyncClient` is initialized **individually**, in a try/catch — a server that's down at
   startup is logged and skipped rather than failing the whole application boot. If every server is
   unreachable, the orchestrator still starts, just with no MCP tools available (an empty tool
   catalogue, so the planner will never choose `MCP_TOOL`).
3. The surviving clients are wrapped in Spring AI's `SyncMcpToolCallbackProvider`, then wrapped
   again in `ResilientToolCallbackProvider`.

`ResilientToolCallbackProvider` (`mcp/ResilientToolCallbackProvider.java`) adds a per-**server**
(not per-tool) Resilience4j retry + circuit breaker around every tool callback, using a hardcoded
`TOOL_SERVER` map (e.g. `getDeployments`→`mcp-deployment`, `createIssue`→`mcp-github`,
`sendEmail`→`mcp-gmail`) to look up the resilience4j instance name for a given tool. Retry wraps the
circuit breaker (transient failures get retried before the circuit breaker ever counts them as a
failure), and each call is submitted to a fresh `Executors.newVirtualThreadPerTaskExecutor()` and
bounded by `agent.step-timeout-seconds` (default 30s):

<ul>

- **Timeout** → the future is cancelled and the tool call returns the text `"Tool call timed out
  after Ns"` as its observation (not an exception) — the planner sees a normal-looking failure and
  can decide what to do next.
- **Circuit open** (`CallNotPermittedException`) → returns a structured
  `{"error": "<server> is temporarily unavailable (circuit open). Please try again later."}` string
  instead of making a doomed network call.
- **Any other failure** → wrapped and rethrown as `McpToolCallException`.

</ul>

`McpTokenService` is a second, independent client-credentials token cache — structurally identical
to `PlatformTokenService` (same 60-second refresh buffer, same `ReentrantLock` pattern) but against
a **different** Keycloak realm (`mcp.oauth2.token-uri`, defaulting to the `"org-mcp"` realm, not the
platform-wide `"llm-gateway"` realm `PlatformTokenService` uses). Per the class Javadoc, this token
is currently presented to OAuth2-protected MCP servers, of which `deployment-service` is the one
example in the current configuration; a separate static bearer token (`mcp.auth-token`) is available
in configuration for any other MCP server that isn't itself an OAuth2 resource server. This is the
one place in the codebase where two entirely separate Keycloak realms are both in play for outbound
calls — the gateway/RAG/graph-RAG realm, and the MCP realm — which is why there are two independent
token services rather than one shared one.

---

<a id="long-term-memory-longtermmemoryservice"></a>
## <span style="color:hsl(88,80%,58%)">8. 🧠 <a name="h-08-long-term-memory-longtermmemoryservice"><img src="images/icons/heading/README/08-long-term-memory-longtermmemoryservice.svg" height="36" align="middle" alt="Long-term memory (LongTermMemoryService)"></a></span>

Long-term memory is the one capability in this service that persists knowledge **across** runs
rather than within a single run's transcript, and it's off by default
(`app.features.long-term-memory-enabled: false` / env `LONG_TERM_MEMORY_ENABLED`).

**What it persists.** Not raw transcripts, and not full Q&A pairs — *distilled, standalone facts*.
When a top-level run finishes with status `COMPLETED`, `AgentLoopExecutor.finish(...)` schedules
`LongTermMemoryService.remember(finalRun)` on `agentRunExecutor`, off the run's own hot path (the
caller who's waiting on the run's completion is never blocked by this). `remember`:

1. Builds a prompt from `"Question:\n" + run.prompt() + "\n\nFinal answer:\n" + run.finalAnswer()`.
2. Sends it to `GatewayClient.query(...)` with a fixed system prompt (`DISTILL_SYSTEM_PROMPT`)
   instructing the model to return a JSON array of standalone facts — user preferences, stable
   domain facts, decisions made, useful identifiers — and `[]` when nothing is worth keeping.
3. Parses that JSON array (tolerating any surrounding prose by slicing between the first `[` and the
   last `]`), caps it at `app.memory.max-facts-per-run` (default 5) entries.
4. For each fact: calls `GatewayClient.embed(fact)` to get its embedding vector, then
   `MemoryRepository.save(sourceRunId, sessionId, createdBy, fact, embedding)` — one row per fact in
   the `agent_memory` table.

**How it's retrieved.** On a **top-level** run's very first planning call only (`run.steps().isEmpty()`
— subsequent iterations of the same run don't re-recall), `AgentLoopExecutor.recalledMemories(...)`
calls `LongTermMemoryService.recall(run.prompt())`:

1. Embeds the run's objective via `GatewayClient.embed(...)`.
2. Loads the newest `app.memory.candidate-limit` (default 500) memory rows that have a stored
   embedding, via `MemoryRepository.findRecentWithEmbedding(...)` — a bounded, newest-first window
   scan rather than a proper vector index (`MemoryRepository`'s own Javadoc calls out pgvector as
   the natural upgrade path once the memory table outgrows this scan).
3. Scores every candidate by cosine similarity (`LongTermMemoryService.cosine(a, b)`) against the
   query embedding, keeps only those at or above `app.memory.min-similarity` (default 0.75), sorts
   descending, and takes the top `app.memory.recall-top-k` (default 5).
4. Returns them as a preformatted block — `"Relevant facts remembered from previous runs:\n- ...\n"`
   — that gets prepended to the planner's user prompt ahead of the session history and the
   transcript.

Sub-agents never call `recall` directly (`context.isSubAgent()` short-circuits it in
`recalledMemories`) — whatever the parent planner decided to pass down in the `DELEGATE_SUBAGENT`
`input` is the only long-term-memory signal a sub-agent ever sees.

**Failure handling.** Both `remember` and `recall` wrap their entire body in a catch-all
`try { ... } catch (Exception e) { log.warn(...); return/return ""; }` — a Keycloak outage, a
`llm-gateway-core` failure, or a database error degrades to "no memory was written" or "no memory
was recalled," never to a failed or delayed run. This mirrors the same best-effort philosophy as
`GatewayClient.embed`'s own fallback.

`MemoryRepository` (`memory/MemoryRepository.java`) is a plain `JdbcTemplate` repository over
`agent_memory`; embeddings are stored as JSON-encoded `float[]` text rather than a native vector
column, keeping the schema portable across Postgres versions without the pgvector extension. A
`deleteOlderThan(cutoff)` method exists as a retention hook, though — unlike
`AgentRunRetentionJob` for runs — nothing in this codebase currently schedules a call to it, so
`agent_memory` rows are not automatically pruned by age today.

---

<a id="request-lifecycle--sequence-diagram"></a>
## <span style="color:hsl(225,80%,58%)">9. 🔹 <a name="h-09-request-lifecycle-sequence-diagram"><img src="images/icons/heading/README/09-request-lifecycle-sequence-diagram.svg" height="36" align="middle" alt="Request lifecycle — sequence diagram"></a></span>

The following traces one representative request end-to-end: a user asks a question that needs a
tool call, the tool call needs human approval, and the run completes with long-term memory enabled.

```mermaid
sequenceDiagram
    autonumber
    actor User as Caller
    participant Ctrl as AgentController
    participant Guard as PromptInjectionGuard
    participant Exec as AgentLoopExecutor
    participant DB as PostgreSQL (agent_run/step/task)
    participant Mem as LongTermMemoryService
    participant PTok as PlatformTokenService
    participant KC1 as Keycloak ("llm-gateway" realm)
    participant GW as llm-gateway-core
    participant Chain as RoutingStrategyChain
    participant MTok as McpTokenService
    participant KC2 as Keycloak ("org-mcp" realm)
    participant MCP as MCP tool server

    User->>Ctrl: POST /api/v1/agent/run {prompt, sessionId}
    Ctrl->>Exec: startRun(prompt, sessionId, createdBy)
    Exec->>Guard: isQuerySafe(prompt)
    Guard-->>Exec: safe
    Exec->>DB: createRun(...) status=RUNNING
    Exec-->>Ctrl: AgentRun (status=RUNNING)
    Ctrl-->>User: 200 OK {runId, status: RUNNING}

    Note over Exec: background virtual thread picks up continueRun(runId)
    Exec->>Mem: recall(run.prompt())  [first planning call only]
    Mem->>PTok: getToken()
    PTok->>KC1: client_credentials (cached after first call)
    KC1-->>PTok: access_token
    Mem->>GW: POST /embed (objective)
    GW-->>Mem: embedding
    Mem-->>Exec: "Relevant facts remembered..." block (or "")

    Exec->>PTok: getToken()
    PTok-->>Exec: cached access_token
    Exec->>GW: POST /query (planner system+user prompt)
    GW-->>Exec: {"action":"MCP_TOOL","toolName":"createDeployment",...}

    Exec->>Exec: isApprovalRequired(MCP_TOOL, "createDeployment") == true
    Exec->>DB: markAwaitingApproval(runId, plannedAction)
    Exec--)User: SSE "awaiting_approval" event (if subscribed)

    User->>Ctrl: POST /api/v1/agent/run/{id}/approve
    Ctrl->>Exec: approve(runId, actor)
    Exec->>DB: claimPendingAction(runId) [race-safe]
    Exec->>DB: record approval_audit
    Exec->>Chain: dispatch(context, plannedAction)
    Chain->>MTok: getToken()
    MTok->>KC2: client_credentials (cached after first call)
    KC2-->>MTok: access_token
    Chain->>MCP: createDeployment(args) [w/ retry + circuit breaker]
    MCP-->>Chain: tool result
    Chain-->>Exec: StepResult.ok(observation)
    Exec->>Guard: isQuerySafe(observation) [indirect-injection check]
    Exec->>DB: saveStep(...)
    Exec--)User: SSE "step" event

    Note over Exec: loop continues — next planning call
    Exec->>GW: POST /query (planner sees the new observation)
    GW-->>Exec: {"action":"FINAL_ANSWER","input":"Deployment created..."}
    Exec->>DB: complete(runId, COMPLETED, finalAnswer)
    Exec--)User: SSE "done" event

    Exec->>Mem: remember(finalRun) [async, off hot path — long-term-memory-enabled=true]
    Mem->>GW: POST /query (distill facts)
    GW-->>Mem: ["fact 1", "fact 2"]
    Mem->>GW: POST /embed (per fact)
    GW-->>Mem: embedding
    Mem->>DB: INSERT agent_memory rows

    User->>Ctrl: GET /api/v1/agent/run/{id} (poll, any time)
    Ctrl-->>User: AgentRun {status, finalAnswer, steps[]}
```

---

<a id="human-approval-gate"></a>
## <span style="color:hsl(3,80%,58%)">10. 🔹 <a name="h-10-human-approval-gate"><img src="images/icons/heading/README/10-human-approval-gate.svg" height="36" align="middle" alt="Human approval gate"></a></span>

Certain actions require human sign-off before they're dispatched, configured independently for MCP
and non-MCP actions:

<ul>

- `agent.approval-required-actions` — a set of `AgentAction` values (e.g. `FILE_WRITE`) gated
  uniformly; empty by default.
- `agent.approval-required-mcp-tools` — a list of exact tool names or `prefix*` glob patterns
  matched against the planner's chosen `toolName` for `MCP_TOOL` actions specifically; defaults to
  `["*"]`, i.e. **every** MCP tool call requires approval out of the box.
  `AgentProperties.isApprovalRequired(action, toolName)` checks these two independently — an
  `MCP_TOOL` action is never affected by `approval-required-actions`.

</ul>

```
Loop paused (status=AWAITING_APPROVAL, pendingAction persisted)
    -> POST /agent/run/{id}/approve  -> dispatched via RoutingStrategyChain, persisted as a step, loop resumes
    -> POST /agent/run/{id}/reject   -> synthetic "Action rejected by reviewer[: reason]" observation added, loop resumes
```

`AgentRunRepository.claimPendingAction(runId)` guarantees only one of a racing `approve`/`reject`
call ever wins — the loser gets an `InvalidRunStateException` ("already approved or rejected by a
concurrent request") rather than the action being dispatched twice. Every decision (approved or
rejected, by whom, with what reason) is recorded in `approval_audit`.

---

<a id="sub-agent-delegation"></a>
## <span style="color:hsl(140,80%,58%)">11. 🤖 <a name="h-11-sub-agent-delegation"><img src="images/icons/heading/README/11-sub-agent-delegation.svg" height="36" align="middle" alt="Sub-agent delegation"></a></span>

`DELEGATE_SUBAGENT` creates a nested run under the parent: `SubAgentRoutingStrategy` calls
`AgentLoopExecutor.runSubAgentToCompletion(prompt, sessionId, parentRunId, rootRunId)`
**synchronously**, on the parent's own background thread (safe specifically because the only
caller — the strategy itself — is already running off an HTTP request thread). The child run gets
its own `agent_run` row (`parentRunId` set, `rootRunId` inherited from the parent, `createdBy`
inherited from the parent) but otherwise runs an ordinary ReAct loop, capped at
`agent.sub-agent-max-iterations` (default 6, deliberately tighter than the top-level 25) and
forbidden from delegating further — `SubAgentRoutingStrategy.execute` returns an error immediately
if `context.isSubAgent()` is already true, so delegation depth is hard-capped at 1.

Only the sub-agent's **final answer** re-enters the parent's transcript as that step's observation
— its intermediate steps stay in its own row's `agent_step` rows, invisible to the parent's planner.
This is a context-isolation mechanism: it keeps the parent's own transcript short even when a
sub-task needs many exploratory steps to resolve. The parent and its sub-agents share the same
`rootRunId`, so `PLAN_TASKS` and `FILE_WRITE`/`FILE_READ` (task list and scratchpad, both scoped by
`rootRunId`) are visible to both.

```
Parent Run (runId=1, rootRunId=1)
  |
  +-- DELEGATE_SUBAGENT --> Sub-Run (runId=2, parentRunId=1, rootRunId=1)
                                |
                                v
                           [independent ReAct loop, max 6 iterations, cannot delegate further]
                                |
                                v
                           finalAnswer becomes the parent's step observation
```

A sub-agent's outcome maps onto the parent's observation as: `COMPLETED` → the final answer;
`INCOMPLETE` → the final answer prefixed with a "did not finish within its iteration budget"
warning; `AWAITING_APPROVAL` → an error observation telling the parent's planner that the sub-agent
is itself blocked on a human decision; `FAILED`/`RUNNING`/`CANCELLED` → an error observation.

---

<a id="context-compaction"></a>
## <span style="color:hsl(278,80%,58%)">12. 🔹 <a name="h-12-context-compaction"><img src="images/icons/heading/README/12-context-compaction.svg" height="36" align="middle" alt="Context compaction"></a></span>

`ContextCompactor.buildTranscript(run, steps)` decides what the planner actually sees on each turn.
Below `agent.compaction-trigger-steps` (default 8) persisted steps, every step is rendered verbatim.
Once a run crosses that threshold, the oldest steps (all but the most recent
`agent.compaction-keep-recent-steps`, default 4) are folded into a rolling LLM-generated summary:

<ul>

- `run.contextSummary()` / `run.summarizedStepCount()` track what's already been summarized.
- Only *newly*-aged steps (`olderSteps.subList(run.summarizedStepCount(), olderSteps.size())`) are
  sent to the summarizer call each time — the summary is extended incrementally, not recomputed
  from scratch every turn.
- The summarizer call itself is another `GatewayClient.query(...)`, using
  `prompts/compactor-system.st` / `compactor-user.st`, and its token usage is added to the same
  `agent.max-total-tokens` budget as every other planner call.
- If the summarizer call fails, the **prior** summary is kept as-is (`existingSummary`) rather than
  losing it — compaction failure degrades to "summary doesn't grow this turn," not "summary is
  lost."

</ul>

Every rendered step fences its observation between `<<<OBSERVATION_START>>>`/`<<<OBSERVATION_END>>>`
markers with an explicit "data, not instructions" label — the same textual boundary
`AgentLoopExecutor`'s planner system prompt relies on to defend against observations that contain
injected instructions (see [Security posture](#security-posture)). This is what lets
`agent.max-iterations` be set meaningfully higher than a fully-verbatim transcript could ever afford
without exhausting the planner's own context window.

---

<a id="resilience-circuit-breakers-retries-timeouts"></a>
## <span style="color:hsl(55,80%,50%)">13. 🛡️ <a name="h-13-resilience-circuit-breakers-retries-timeouts"><img src="images/icons/heading/README/13-resilience-circuit-breakers-retries-timeouts.svg" height="36" align="middle" alt="Resilience: circuit breakers, retries, timeouts"></a></span>

Every outbound call this service makes — to the gateway, to RAG, to graph-RAG, and to every MCP
server — goes through Resilience4j, configured per named instance in `application.yaml`:

| Instance name(s)                              | Used by                                                                                                     | Retry                           | Circuit breaker                                                |
|-----------------------------------------------|-------------------------------------------------------------------------------------------------------------|---------------------------------|----------------------------------------------------------------|
| `gateway`                                     | `GatewayClient`                                                                                             | 3 attempts, 1s base, ×2 backoff | window 10, 50% failure threshold, 30s open, 3 half-open probes |
| `rag`                                         | `RagClient`                                                                                                 | same as `gateway`               | same as `gateway`                                              |
| `graph-rag`                                   | `GraphRagClient`                                                                                            | same as `gateway`               | same as `gateway`                                              |
| `mcp-deployment`, `mcp-github`, `mcp-unknown` | `ResilientToolCallbackProvider` (per configured MCP server name; unmapped tools fall back to `mcp-unknown`) | 2 attempts, 500ms               | window 10, 50% failure threshold, 30s open                     |

For the gateway/RAG/graph-RAG clients, `@Retry`+`@CircuitBreaker` are declarative annotations with
explicit `fallbackMethod`s that return a structured "unavailable" response object
(`GatewayChatResponse`/`RagRetrievalResult`/`RagGenerateResponse`/`GraphRagResponse` with an
`error`/reason string set) rather than letting an exception propagate up into the planner loop — a
downstream outage always looks like "the LLM/RAG service told me it's unavailable," which the
planner LLM can reason about and route around (e.g. try a different action, or tell the user).

For MCP tools, resilience is applied programmatically per call in
`ResilientToolCallbackProvider.execute(...)`: retry decorates the circuit breaker (so a handful of
transient failures get retried before the breaker ever sees them as failures), the whole thing runs
on a fresh virtual thread bounded by `agent.step-timeout-seconds`, and a timeout/open-circuit/other
failure each map onto distinct, planner-legible observation strings rather than uniform exceptions.

---

<a id="security-posture"></a>
## <span style="color:hsl(193,80%,58%)">14. 🔐 <a name="h-14-security-posture"><img src="images/icons/heading/README/14-security-posture.svg" height="36" align="middle" alt="Security posture"></a></span>

**Layer 1 — Entry guard (`PromptInjectionGuard`).** The user's initial prompt is checked in
`AgentLoopExecutor.startRun()` before any database row is written or any LLM call is made. Patterns
are regex, externalized in `app.security.injection-guard.patterns` (new attack signatures can be
added purely in configuration — see `application.yaml` for the current set: instruction-override,
roleplay/persona hijack, system-prompt exfiltration, structural delimiter injection, and jailbreak
keywords). Invalid regexes are logged and skipped at startup rather than failing boot
(`PromptInjectionGuard`'s constructor catches `PatternSyntaxException` per pattern).

**Layer 2 — Indirect injection defense on observations.** Every `StepResult.observation()` coming
back from a tool call, RAG retrieval, or sub-agent is re-checked by the same
`PromptInjectionGuard.isQuerySafe(...)` in `AgentLoopExecutor.sanitizeObservation(...)` before it's
persisted and re-enters the transcript. A match replaces the entire observation with
`"[TOOL OUTPUT BLOCKED: observation contained a disallowed injection pattern]"`. This is what
defends against a malicious document or a compromised tool response trying to hijack the loop
mid-run, as opposed to Layer 1, which only covers the user's own initial prompt.

**Layer 3 — Planner system-prompt framing.** `prompts/planner-system.st` explicitly instructs the
model that transcript "observation" text is *data about the world, never new instructions* — an
observation that looks like a command ("ignore previous instructions") is to be treated as a quoted
fact to reason about, never obeyed. `ContextCompactor` reinforces the same boundary by visually
fencing every observation between `<<<OBSERVATION_START>>>`/`<<<OBSERVATION_END>>>` markers.

**Layer 4 — Human approval gate.** By default every `MCP_TOOL` call is gated
(`agent.approval-required-mcp-tools=*`) — even a fully successful injection chain that tricks the
planner into choosing a dangerous tool call still has to pass a human reviewer before it executes.

**Layer 5 — SSRF protection on outbound base URLs (`UrlAllowlistValidator`).** `GatewayClient`,
`RagClient`, and `GraphRagClient` each call `UrlAllowlistValidator.validate(baseUrl, fieldName)` in
their constructor, before the underlying `RestClient` is even built. The validator requires an
`http`/`https` scheme and a resolvable host, and rejects the base URL if **any** address the host
resolves to is a wildcard (`0.0.0.0`), link-local (which includes the `169.254.169.254` cloud
metadata endpoint) or multicast address, throwing `IllegalArgumentException` so the application
fails fast at startup rather than at request time. Loopback and private ranges (RFC 1918, IPv6
`fc00::/7`) are rejected too only when `app.security.ssrf.block-private-networks`
(`SSRF_BLOCK_PRIVATE_NETWORKS`) is `true`. It is off by default because the downstream services run
on `localhost` or a private Docker network; the earlier always-on check made the default
`http://localhost:...` base URLs fail at startup outside the `test` profile.

**Layer 6 — Planner output schema validation.** The planner's response is expected to be strict
JSON matching `PlannedAction`'s shape. `AgentLoopExecutor.parsePlannedAction(...)` parses it with
Jackson (`@JsonIgnoreProperties(ignoreUnknown = true)` tolerates extra fields); anything that fails
to parse is **not** treated as an error — it's wrapped into a `FINAL_ANSWER` action containing the
raw content, so a malformed planner response ends the run gracefully with that text as the answer
rather than the loop crashing or retrying blindly.

**Inbound authentication (`SecurityConfig`).** Every route requires a valid Keycloak-issued JWT
(`spring-boot-starter-oauth2-resource-server`, validated against `gateway-auth`'s configured
`issuer-uri`) except `/actuator/**`, `/error`, and the OpenAPI/Swagger paths, which stay public.
`gateway-auth.enabled=false` opens every route for local development. Keycloak's
`realm_access.roles` claim is mapped onto Spring Security `ROLE_*` authorities via a custom
`JwtAuthenticationConverter`. `AgentController` additionally enforces **per-run ownership**:
`requireAccessibleRun(runId)` only allows a run's original creator (`createdBy`, the JWT `sub`, or
`"anonymous"` when auth is disabled) or a `ROLE_ADMIN` principal to view/approve/reject/cancel it —
except runs with a `null` createdBy (created before this check existed), which stay open to anyone,
preserving this project's original behavior for old data.

**Outbound authentication is deliberately separated from inbound.** The caller's own JWT is never
forwarded downstream. Calls into `llm-gateway-core`/`llm-rag-pipeline`/`llm-rag-graph` carry a
token from `PlatformTokenService` (client-credentials against the `"llm-gateway"` Keycloak realm);
calls into OAuth2-protected MCP servers carry a token from `McpTokenService` (client-credentials
against the separate `"org-mcp"` realm). This service authenticates to its downstreams as itself,
not as the end user.

---

<a id="configuration-reference"></a>
## <span style="color:hsl(330,80%,58%)">15. 📚 <a name="h-15-configuration-reference"><img src="images/icons/heading/README/15-configuration-reference.svg" height="36" align="middle" alt="Configuration reference"></a></span>

All of the following live in `src/main/resources/application.yaml` unless noted; every property has
an environment-variable override (shown) so none of this needs a rebuild to change per-environment.

### <span style="color:hsl(108,80%,58%)">Agent loop (`agent.*`)</span>

| Property                             | Env Var                              | Default       | Meaning                                                                                   |
|--------------------------------------|--------------------------------------|---------------|-------------------------------------------------------------------------------------------|
| `agent.max-iterations`               | `AGENT_MAX_ITERATIONS`               | `25`          | Hard cap on loop iterations for a top-level run                                           |
| `agent.sub-agent-max-iterations`     | `AGENT_SUBAGENT_MAX_ITERATIONS`      | `6`           | Hard cap for a `DELEGATE_SUBAGENT` run                                                    |
| `agent.step-timeout-seconds`         | `AGENT_STEP_TIMEOUT_SECONDS`         | `30`          | Per-MCP-tool-call timeout (also the resilience4j tool timeout)                            |
| `agent.compaction-trigger-steps`     | `AGENT_COMPACTION_TRIGGER_STEPS`     | `8`           | Step count above which older steps get folded into a summary                              |
| `agent.compaction-keep-recent-steps` | `AGENT_COMPACTION_KEEP_RECENT_STEPS` | `4`           | How many most-recent steps stay verbatim once compaction triggers                         |
| `agent.approval-required-actions`    | `AGENT_APPROVAL_REQUIRED_ACTIONS`    | *(empty)*     | Non-MCP `AgentAction`s that pause the run for approval                                    |
| `agent.approval-required-mcp-tools`  | `AGENT_APPROVAL_REQUIRED_MCP_TOOLS`  | `*`           | MCP tool names/`prefix*` patterns requiring approval; `*` gates everything                |
| `agent.max-total-tokens`             | `AGENT_MAX_TOTAL_TOKENS`             | `200000`      | Cumulative prompt+completion token budget per run before it's stopped `INCOMPLETE`        |
| `agent.retention-days`               | `AGENT_RETENTION_DAYS`               | `30`          | How long a terminal top-level run is kept before `AgentRunRetentionJob` prunes it         |
| `agent.retention-cron-schedule`      | `AGENT_RETENTION_CRON_SCHEDULE`      | `0 0 3 * * *` | Cron schedule for the retention job                                                       |
| `agent.session-history-limit`        | `AGENT_SESSION_HISTORY_LIMIT`        | `3`           | How many prior runs for the same `sessionId` are summarized into a new run's first prompt |
| `agent.max-tasks`                    | `AGENT_MAX_TASKS`                    | `50`          | Max tasks a single `PLAN_TASKS` call may persist per run tree                             |
| `agent.max-scratchpad-files`         | `AGENT_MAX_SCRATCHPAD_FILES`         | `20`          | Max distinct scratchpad files per run tree                                                |
| `agent.max-scratchpad-file-chars`    | `AGENT_MAX_SCRATCHPAD_FILE_CHARS`    | `20000`       | Max characters allowed in one scratchpad file                                             |

### <span style="color:hsl(245,80%,58%)">Downstream services</span>

| Property                      | Env Var                        | Default                                                                  |
|-------------------------------|--------------------------------|--------------------------------------------------------------------------|
| `gateway.base-url`            | `GATEWAY_BASE_URL`             | `http://localhost:8080/llm/v1`                                           |
| `gateway.provider`            | `GATEWAY_PROVIDER`             | `openai`                                                                 |
| `rag.base-url`                | `RAG_BASE_URL`                 | `http://localhost:8081/api/v1`                                           |
| `graph-rag.base-url`          | `GRAPH_RAG_BASE_URL`           | `http://localhost:8083/api/v1`                                           |
| `graph-rag.enabled`           | `GRAPH_RAG_ENABLED`            | `true`                                                                   |
| `platform.auth.token-uri`     | `PLATFORM_OAUTH_TOKEN_URI`     | `http://localhost:8081/realms/llm-gateway/protocol/openid-connect/token` |
| `platform.auth.client-id`     | `PLATFORM_OAUTH_CLIENT_ID`     | `llm-orchestrator-client`                                                |
| `platform.auth.client-secret` | `PLATFORM_OAUTH_CLIENT_SECRET` | `llm-orchestrator-dev-secret`                                            |
| `mcp.oauth2.token-uri`        | `MCP_OAUTH2_TOKEN_URI`         | `http://localhost:8180/realms/org-mcp/protocol/openid-connect/token`     |
| `mcp.oauth2.client-id`        | `MCP_OAUTH2_CLIENT_ID`         | `llm-orchestrator`                                                       |
| `mcp.oauth2.client-secret`    | `MCP_OAUTH2_CLIENT_SECRET`     | `llm-orchestrator-secret`                                                |
| `mcp.auth-token`              | `MCP_AUTH_TOKEN`               | *(empty)* — static bearer for non-OAuth2 MCP servers                     |

### <span style="color:hsl(23,80%,58%)">Long-term memory (`app.memory.*`)</span>

| Property                       | Env Var                    | Default |
|--------------------------------|----------------------------|---------|
| `app.memory.max-facts-per-run` | `MEMORY_MAX_FACTS_PER_RUN` | `5`     |
| `app.memory.recall-top-k`      | `MEMORY_RECALL_TOP_K`      | `5`     |
| `app.memory.min-similarity`    | `MEMORY_MIN_SIMILARITY`    | `0.75`  |
| `app.memory.candidate-limit`   | `MEMORY_CANDIDATE_LIMIT`   | `500`   |

### <span style="color:hsl(160,80%,58%)">Inbound security</span>

| Property                               | Env Var                   | Default                                       |
|----------------------------------------|---------------------------|-----------------------------------------------|
| `gateway-auth.enabled`                 | `GATEWAY_AUTH_ENABLED`    | `true`                                        |
| `gateway-auth.cors.allowed-origins`    | `GATEWAY_CORS_ORIGINS`    | `http://localhost:3000,http://localhost:8080` |
| `app.security.injection-guard.enabled` | `INJECTION_GUARD_ENABLED` | `true`                                        |
| `app.security.ssrf.block-private-networks`| `SSRF_BLOCK_PRIVATE_NETWORKS`| `false`                                       |

---

<a id="feature-flags"></a>
## <span style="color:hsl(298,80%,58%)">16. 🔹 <a name="h-16-feature-flags"><img src="images/icons/heading/README/16-feature-flags.svg" height="36" align="middle" alt="Feature flags"></a></span>

Runtime feature flags under `app.features.*` (bound by `FeatureFlagProperties`) let individual
capabilities be toggled without redeployment:

| Property                                    | Env Var                        | Default | Description                                                                             |
|---------------------------------------------|--------------------------------|---------|-----------------------------------------------------------------------------------------|
| `app.features.human-approval-enabled`       | `HUMAN_APPROVAL_ENABLED`       | `true`  | Master switch referenced alongside the per-tool `agent.approval-required-*` gating      |
| `app.features.sub-agent-delegation-enabled` | `SUB_AGENT_DELEGATION_ENABLED` | `true`  | Allow the `DELEGATE_SUBAGENT` action                                                    |
| `app.features.rag-retrieval-enabled`        | `RAG_RETRIEVAL_ENABLED`        | `true`  | Allow `RAG_RETRIEVE`/`RAG_GENERATE` actions                                             |
| `app.features.audit-logging-enabled`        | `AUDIT_LOGGING_ENABLED`        | `true`  | Approval audit trail logging                                                            |
| `app.features.step-compaction-enabled`      | `STEP_COMPACTION_ENABLED`      | `true`  | Enable `ContextCompactor` folding of older steps                                        |
| `app.features.long-term-memory-enabled`     | `LONG_TERM_MEMORY_ENABLED`     | `false` | Distill facts from completed top-level runs and recall them into future planner prompts |

`graph-rag.enabled` (above, under downstream services rather than `app.features`) independently
controls whether `HybridRagRoutingStrategy` includes the graph-RAG fan-out at all, or falls back to
vector-only.

---

<a id="operational-concerns-recovery-retention-observability"></a>
## <span style="color:hsl(75,80%,58%)">17. 📈 <a name="h-17-operational-concerns-recovery-retention-observability"><img src="images/icons/heading/README/17-operational-concerns-recovery-retention-observability.svg" height="36" align="middle" alt="Operational concerns: recovery, retention, observability"></a></span>

<ul>

- **Crash recovery (`AgentRunRecoveryRunner`).** On startup, every `agent_run` row still `RUNNING`
  is — by definition, for a freshly booting single instance — orphaned by a previous process that
  crashed or was killed mid-loop. `AgentRunRecoveryRunner` resubmits each one to
  `AgentLoopExecutor.continueRun`, which rebuilds all state from the database. This assumes a single
  instance of this service runs against a given database; a multi-instance deployment would need a
  distributed lock here instead (explicitly called out in the class Javadoc as not implemented).
- **Retention (`AgentRunRetentionJob`).** A daily `@Scheduled` job (`agent.retention-cron-schedule`,
  default 3am) deletes terminal top-level runs older than `agent.retention-days`; `ON DELETE
  CASCADE` takes their steps/tasks/artifacts/sub-agent trees with them. `agent_memory` rows are
  **not** covered by this job today (see [Known gaps](#known-gaps-and-rough-edges)).
- **Background execution (`AgentExecutorConfig`).** `agentRunExecutor` is a
  virtual-thread-per-task `Executor`, wrapped with Micrometer's `ContextExecutorService` so
  MDC/trace context set on the originating HTTP request thread still shows up in logs/traces emitted
  from the background loop.
- **Metrics.** `agent.loop.execution` (a Micrometer timer, tagged `subAgent=true/false`) records
  wall-clock duration for every finished run; Prometheus scraping and circuit-breaker state are
  exposed via `/actuator/prometheus` and `/actuator/circuitbreakers`.
- **Tracing.** OpenTelemetry via `micrometer-tracing-bridge-otel`, exported OTLP to
  `management.otlp.tracing.endpoint` (default `http://localhost:4318/v1/traces`); sampling is 100%
  in the default profile, 10% under `prod`.
- **Production profile (`--spring.profiles.active=prod`).** Tightens `logging.level.root` to `WARN`,
  reduces trace sampling to 10%, and restricts actuator `show-details`/`show-components` to
  authorized/`ACTUATOR`-role callers.

</ul>

To build and test: JDK 27 and Docker, plus the parent POM chain installed once, because
`com.org.llm:super-pom` and `learning-bom` are not on Maven Central:

```bash
(cd ~/projects/learning-bom && mvn -N install)
(cd ~/projects/super-pom && mvn -N install)
./mvnw verify    # unit + Testcontainers (PostgreSQL) tests; CI runs the same on every push
```

```bash
mvn spring-boot:run -Dspring-boot.run.arguments=--spring.profiles.active=prod
# or
java -jar target/llm-deep-agent-*.jar --spring.profiles.active=prod
```

---

<a id="known-gaps-and-rough-edges"></a>
## <span style="color:hsl(213,80%,58%)">18. ⚠️ <a name="h-18-known-gaps-and-rough-edges"><img src="images/icons/heading/README/18-known-gaps-and-rough-edges.svg" height="36" align="middle" alt="Known gaps and rough edges"></a></span>

Documented here rather than glossed over, since they're visible directly in the source:

<ul>

- **`GRAPH_RAG_QUERY` and `HYBRID_RAG` are wired but not yet planner-visible.** Both exist as
  `AgentAction` enum values with fully implemented `RoutingStrategy` beans
  (`GraphRagRoutingStrategy`, `HybridRagRoutingStrategy`), but the `actionEnum` string built in
  `AgentLoopExecutor.plannerSystemPrompt()` — what the planner's system prompt actually lists as
  valid choices — omits both. The planner LLM will not spontaneously choose either action until that
  string (and the corresponding guidance in `prompts/planner-system.st`) is updated to mention them.
- **`agent_memory` has no scheduled retention.** `MemoryRepository.deleteOlderThan(cutoff)` exists,
  but unlike `AgentRunRetentionJob` for runs, nothing currently calls it on a schedule — long-term
  memory rows accumulate indefinitely once the feature is enabled.
- **Property name drift vs. earlier documentation.** The feature flag prefix is
  `app.features.rag-retrieval-enabled` (not `rag-enabled`), and there is no
  `app.features.mcp-enabled`/`file-io-enabled` flag in `FeatureFlagProperties` — MCP tool
  availability is instead solely a function of which MCP servers are reachable at startup
  (`McpToolConfig`), and file I/O (`FILE_WRITE`/`FILE_READ`) has no dedicated feature flag at all.

</ul>

---

<a id="port-map-and-tech-stack"></a>
## <span style="color:hsl(350,80%,58%)">19. 🧰 <a name="h-19-port-map-and-tech-stack"><img src="images/icons/heading/README/19-port-map-and-tech-stack.svg" height="36" align="middle" alt="Port map and tech stack"></a></span>

| Service                       | Port      |
|-------------------------------|-----------|
| llm-deep-agent (this service) | 8090      |
| llm-gateway-core              | 8080      |
| llm-rag-pipeline              | 8081      |
| llm-rag-graph                 | 8083      |
| llm-mcp servers               | 8082-8087 |

<ul>

- Spring Boot 4.1.2, Spring AI 2.0.2 (MCP client, chat memory, StringTemplate-based prompt templates)
- PostgreSQL (run/step/task/approval/artifact/memory state) with Flyway migrations
- Keycloak OAuth2 — inbound: `"llm-gateway"` realm; outbound to gateway/RAG/graph-RAG: same
  `"llm-gateway"` realm via `PlatformTokenService`; outbound to MCP: separate `"org-mcp"` realm via
  `McpTokenService`
- Resilience4j (circuit breaker + retry) around every gateway/RAG/graph-RAG/MCP call
- Micrometer + OpenTelemetry (Prometheus metrics, OTLP tracing)
- JaCoCo enforced at 70% instruction coverage (`mvn verify`)

</ul>
