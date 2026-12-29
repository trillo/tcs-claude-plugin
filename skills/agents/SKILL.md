---
description: The Agents step — generate AI agents (codeless conversational, codeful handler, or one-shot document processors) from the SoftwareSpec, bind their tools, generate + test handler code locally (MockCtx + role-play), and deploy. Use after Functions, when the user wants to add/edit/test/tune an agent.
---

# Step: Agents — AI agents (codeless / codeful / oneshot)

Generates the app's AI agents (`AgentM`), binds the function-tools they call,
and — for coded agents — generates and tests the Python handler. Depends on
`Functions` being COMPLETED.

**Three kinds** (the agent's `kind`, classified by discovery):
- **codeless** — a conversational agent the platform loop runs as-is. No code.
- **codeful** — needs imperative pre/post logic around the loop: a Python handler
  with `boot`/`restore`/`post_process` hooks + a thin `handle`.
- **oneshot** — a single-shot document/data processor: one `ctx.llm` call, no loop,
  no conversation. Runs **like a function**. May be **code-free** — a declarative
  `oneshot` (inline `prompt` + `responseSchema` + `model`, no handler) is run by the
  platform's built-in one-shot handler; add a `.py` handler only when the shot needs
  custom pre/post logic (resolve which file to read, post-persist the result, etc.).

Handler code follows the canonical contract — the `handle(params)` entrypoint, the `params` it
receives, the `setup()`/`execute()` pair, `result.stop_reason`/`result.output`, and the per-kind
scaffolds are all in the **Agents** reference (fetch
`https://api.trillo.ai/trillo-ai-docs/content/04-developer-guide/04-agents.md`). Ground every `ctx.*`
call on the installed `aos_toolkit` (now includes `ctx.llm`/`ctx.agent`). Don't guess the API.

## Generate

1. `step_guide({step:"Agents"})` → prompt + `expectedOutputSchema` (carries
   `kind`) + `systemClasses`.
2. **Ground on the installed `aos_toolkit`** typed API incl. `ctx.agent`
   (`setup`/`execute`/`state`/`render`) and `ctx.llm`
   (`generate`/`process_document`) — run **`toolkit_status()`** to install it if
   needed. Ground handler code on these.
3. Ground: `md_get SoftwareSpec` (its `aiAgents` section), `md_list FunctionM`
   (the tools an agent can use), `md_list ClassM`.
4. Write each agent (camelCase `name`, snake_case file), **by kind**:
   - **codeless** → spec only: `agents/specs/<name>.json` + `md_create
     modelClassName="AgentM" name="<agent>" content={name, kind:"codeless",
     instructions, tools, ...}`. No `.py`.
   - **oneshot** → two forms. **Code-free (default when no imperative logic is
     needed):** spec only — `md_create content={..., kind:"oneshot", instructions,
     responseSchema, model}`, no `.py`, no `code`/`handlerName`; the platform's
     built-in handler runs the single shot. **With a handler (custom pre/post
     logic):** `agents/<snake_name>.py` (the `oneshot` scaffold — one
     `await ctx.llm.process_document(agent=...)` call) + spec + `md_create
     content={..., kind:"oneshot", code, handlerName:"handle", responseSchema}`.
   - **codeful** → handler `agents/<snake_name>.py` (the **factored** scaffold:
     `boot`/`restore`/`post_process` + `handle`) + spec + `md_create
     content={..., kind:"codeful", code, handlerName:"handle"}`.
   The spec is `content` **minus** `code`; the `.py` is `content.code`. If an
   agent needs a function-tool that doesn't exist yet, add it via **functions**
   first.

### Tools: list every tool the agent uses

A new conversational agent (codeless or codeful) gets only the tools you list. Set these in its
`content`:

```json
"strictTools": true,
"memoryEnabled": true,
"tools": ["fn:getOrders", "data_query", "agent:shippingAgent"]
```

- **`strictTools: true`** turns off what an agent otherwise gets without asking: the discovery
  tools, `run_agent` / `run_function`, and `request_tool`. Always set it on a new agent. Deploy
  warns about an agent that sets it neither way.
- **`memoryEnabled: true`** keeps long-term memory (facts saved about a user and recalled in later
  conversations), which strict mode would also turn off. Set it to `false` for an agent that
  should not remember users. The current conversation's history is kept either way.
- **`tools`** — list everything the agent needs:
  - `fn:<functionName>` — a function of this app.
  - `data_query`, `data_get`, … — data tools, only when the agent works on records directly.
  - `agent:<agentName>` — another agent of this app it may hand work to. Exact names, no wildcards.
    The model sees each one as its own tool, with that agent's description.
  - `list_classes`, `describe_class`, `list_functions`, … — discovery tools, only for a general
    assistant that has to find out what the app contains.
  - `run_agent` lets the agent call **any** agent of the app. Prefer `agent:<name>`.
- The prompt `step_guide` returns says the built-in tools are always available and that
  `call_agent` routes to other agents. For a strict agent this section wins: list them, and use
  `agent:<name>`.
- **oneshot** agents run without tools or memory: leave these settings out.
- **Existing agents:** don't add `strictTools` on an unrelated edit. When the user asks for it,
  first add the discovery, delegation and data tools the agent relies on to its list.

A handoff is checked like a direct call: the user must be allowed to run the second agent
(`access/agents.json`, or its `role` + `allowedAppRoles`). An agent the user may not run is not
offered as a tool.

### Writing hardened codeful agents (runtime control)

For any codeful agent that performs writes, enforces confirmations, needs an exact
tool sandbox, or must avoid platform prompt/memory noise, use the runtime control
surface on `ctx.agent` and `ctx`:

- **Strict tool sandboxing & clean prompt (`ctx.agent.setup(...)`):**
  ```python
  from aos_toolkit import ToolDecision, ctx

  turn = await ctx.agent.setup(
      strict_tools=True,              # disables discovery, save_memory, run_agent/run_function, request_tool & auto-promote
      allow_memory=False,             # skips RAG lookup + save_memory
      tools=["saveMealPlan"],         # optional explicit allowlist override (or [] for zero tools)
      system_prompt=ctx.agent.render(PROMPT_TEMPLATE),  # verbatim system prompt
      timezone="America/New_York",    # sets ctx.agent.context["today"] & ["now"] to local date/time
  )
  ```
  (Codeless agents can set matching optional `AgentM` metadata flags: `strictTools`,
  `discoveryEnabled`, `memoryEnabled`, `delegationEnabled`, `requestToolEnabled`.)
- **Pre-execution veto & argument sanitization (`before_tool_call`):**
  Pass a sync or async `guard(name, args)` to `await ctx.agent.execute(turn, before_tool_call=guard)`:
  - Return `ToolDecision.allow()` (or `None`/`True`) to allow unchanged.
  - Return `ToolDecision.allow(args={...})` (or a `dict`) to overwrite untrusted IDs/dates before dispatch.
  - Return `ToolDecision.deny("reason", code="confirmation_required")` (or `False` / `("deny", "reason")`) to block with zero side effects and return a structured error to the LLM.
- **Deterministic post-turn verification (`result.tool_calls`):**
  Inspect `result.tool_calls` (`[{"name", "args", "result", "status": "ok"|"error"|"blocked"}, ...]`)
  in `post_process` to verify whether writes actually succeeded instead of trusting prose claims.
- **Real app roles & memory management:**
  Use `ctx.app_roles`, `ctx.has_role("...")`, and `ctx.is_admin` (not coarse `ctx.role`) for role checks,
  and `ctx.memory.list(agent_name)` / `delete(memory_id)` / `clear(agent_name)` when managing memories.
- **Deterministic orchestrator hand-offs:**
  For multi-agent routers that must preserve the user's exact words without LLM paraphrasing,
  run with `strict_tools=True, allow_delegation=False` (or `ctx.llm.generate` classification)
  and call `await ctx.run_agent(specialist, {"query": raw_user_text, ...})` directly in Python.

> **`responseSchema` is a Gemini `Schema`, not JSON Schema.** Express a nullable
> field as a single `type` plus `"nullable": true` (e.g.
> `{"type": "string", "nullable": true}`) — the Gemini form, not a JSON-Schema
> `{"type": ["string", "null"]}` union. `enum` and `format` also follow the Gemini
> dialect. Applies wherever you pass `responseSchema` (oneshot agents and `ctx.llm`).

> **`ctx.llm` is awaitable.** `ctx.llm.generate` / `process_document` /
> `process_documents` are `async` — a oneshot handler must `await` them (agent
> handlers are already `async def`). A missing `await` returns a coroutine that
> fails later with a misleading error about the model's output.

## Permitted APIs (the capability manifest)

Populate **`content.capabilities`** — the platform APIs this agent is allowed to call
(shown in the Trillo AI UI as **"Permitted APIs"**). Under manifest enforcement the
agent may call only its ambient defaults **plus** what's listed here, and — unlike
functions — an agent acts through **two** channels, so derive from both:

- **The agent's bound `tools`** (agents call these via MCP, which is gated):
  - **data tools** (`data_get`/`data_list`/`data_query`/`data_create`/`data_update`/
    `data_delete`, or the `data_*` glob) → `{ "op": "<read|create|update|delete>",
    "className": "…" }` for **each class the agent operates on** (from its spec /
    instructions). read = get/list/query/count/exists; create; update; upsert = **both**
    create and update (an upsert that inserts needs create, one that updates needs
    update); delete.
  - **platform tools** (`email`, `sms`, `file_*`, `knowledge_*`, `drive_*`, …) →
    `{ "method": "POST", "path": "/api/v2.0/…" }`, the endpoint the tool maps to
    (in the installed `aos_toolkit` source).
- **The handler's `ctx.*` calls** (codeful / oneshot only) — same rules as a function:
  data → `{op, className}`, platform → `{method, path}`.

**Do NOT list:** `fn:*` / function-name tools, `agent:*` tools and `run_agent` — invoking a
function/agent is ambient, and the callee runs under its *own* manifest; discovery
tools (`list_classes`, `describe_class`); and `ctx.llm` / `ctx.agent` / `ctx.memory` /
`ctx.task` / `ctx.telemetry` (the agent runtime + the ambient task-log + OTel-emit
primitives). De-dupe the combined list.

> **Handing work to another agent in this app:** list it in `tools` as `agent:<agentName>`,
> or call `ctx.run_agent(name, params)` in a handler. Neither goes in `capabilities`.
> Note `call_agent` is a **different** tool, for an
> **external / cross-app** agent (`run_* = same app, in-process; call_* = external`)
> — don't reach for `call_agent` for in-app routing.

**Logging/progress:** in a codeful/oneshot handler use `ctx.task.log("…")`
(`.info/.warn/.error`) — console + a durable `TaskEvent` on the turn's task, **auto-tagged
with the `conversationId`** so the whole conversation is traceable at
`GET /api/v2.0/tasks/<cid>/events` (the conversation id is the task id). Don't use `ctx.audit.log` for tracing
(separate compliance trail, not in the task stream).

An **empty `capabilities`** is correct for an agent that only orchestrates ambient
things (converses, calls functions/other agents, own conversation state). It rides the
def to AOS on deploy — no extra step.

```json
"capabilities": [
  { "op": "read", "className": "Listing" },
  { "op": "create", "className": "Inquiry" },
  { "method": "POST", "path": "/api/v2.0/email/send" }
]
```

## Test locally first (codeful / oneshot — offline, MockCtx)

Before deploying, unit-test the handler **logic** in seconds with `MockCtx` —
no pod, no model (mirrors the functions step). codeless agents skip this (no code).

- One-time: install the toolkit — run `toolkit_status()` and `pip install` the
  wheel it points at (`pip install "aos-toolkit[test] @ <url>"`, into a venv) —
  gives `aos_toolkit` + `aos_toolkit_mock` + pytest.
- Create `agents/conftest.py` if missing — the `ctx` fixture that swaps a fresh
  `MockCtx` into the handler module (same shape as `functions/conftest.py`).
- Write `agents/tests/test_<snake_name>.py`. `MockCtx` mocks the loop + LLM:
  - **codeful** → drive the hooks: `ctx.agent.preload_result(
    stop_reason="completed"|"incomplete", tool_calls=[...])` to exercise branches
    and `post_process` verification; assert on the result, `ctx.agent.state`,
    `ctx.agent.setup_kwargs`, `ctx.agent.executed_hooks`, `ctx.app_roles`, and
    recorded calls. (Worked handler + test example in the testing reference:
    `https://api.trillo.ai/trillo-ai-docs/content/04-developer-guide/22-agent-testing.md`.)
  - **oneshot** → `ctx.llm.preload({...})`; assert the handler persists/returns it
    (a function-style test).
  - **orchestrator/router** (a codeful agent that routes to sub-agents via
    `ctx.run_agent`) → `ctx.preload_agent("<subAgent>", {"response": "...",
    "output": {...}})`, run the handler, assert on `ctx.run_agent_calls` (which
    specialist got which query).
  - Handlers are `async` → call with `asyncio.run(handle(params))`.

> **Orchestrator → specialist routing** ("chief of staff" — one front-door agent routes a
> user's query to the right specialist by intent, single thread). Very common once an app
> spans domains. Two ways: a **codeless** orchestrator that lists its specialists in `tools`
> as `agent:<name>` and lets the LLM pick one (the default; its instructions say when to use each), or a **codeful** orchestrator that classifies intent and routes in code via
> `ctx.run_agent(name, params)`. Make specialists **codeful** so they keep their own context
> across turns. Full guide (fetch the **Agents** reference):
> `https://api.trillo.ai/trillo-ai-docs/content/04-developer-guide/04-agents.md` →
> "Orchestrator → specialist routing".
- **Run:** `pytest agents/tests/test_<snake_name>.py` (offline). Fix the `.py`,
  re-run — seconds, no deploy.

## Access files

If the app has `access/agents.json` (`app_metadata_get`), every new, renamed
or removed agent needs its entry updated in the same change — an agent the
file doesn't name is refused after deploy, and its access is set in the file,
not the spec. See **trillo-overview** §6.

## Add one / confirm

Single agent: `step_guide({step:"Agents.add"})` (`AOSAddAgent`).
`app_status` → `Agents: COMPLETED`. Summarize, then ask whether to proceed to
**ui-scenario** or straight to **deploy**.

## Role-play to iterate on the prompt (post-deploy)

Agents run on the execution pod at runtime. Before the slow **deploy → open the
chat UI → converse** loop, iterate on an agent's **instructions + tool bindings**
fast by **role-playing the agent yourself** — adopt its system prompt, let the
user drive turns, and **actually call its tools** against the deployed app.

> This is *prompt/behavior* iteration, not bit-fidelity. You are not the agent's
> real model (Gemini) and there's no selection-narrowing step or memory here — so
> it catches prompt, tool-binding, and output-format issues, **not** model-specific
> quirks. The deployed agent in the chat UI is the integration truth.

**Setup (needs the app deployed):**
1. `md_get AgentM name=<agent>` → `instructions`, `tools` (globs: `data_*`,
   `fn:*`, function names), `model`, `scope`.
2. **Get the real system prompt** — `agent_prompt({appId, name:"<agent>"})`
   (activities group) returns `{prompt}`: the agent's instructions wrapped in the
   platform common-preamble + common-appendix, placeholders substituted, exactly
   as the runtime composes it. **Adopt that `prompt` as your operating prompt for
   the role-play.** To preview *edited, not-yet-deployed* instructions without a
   redeploy, pass them: `agent_prompt({appId, name, instructionsOverride:"<edited
   instructions>"})`.

**Resolve each bound tool to a real call:**
- **FunctionM tools** (`fn:*` / a function name) → `function_test_sync({appId,
  name, params})`.
- **`data_*` tools** → `curl {aosUrl}/api/v2.0/data/...` with an `aos_token`.
  Agents act as a **delegated user**, so mint the token for the **role the agent
  serves** (not admin) so ownership/ACL behave realistically. Multi-tenant app →
  pick/create the tenant first (`tenant_list` / `tenant_create`), then mint in it.
- **discovery tools** (`list_classes`, `describe_class`) → answer from
  `md_list`/`md_get`. **`save_memory`** → stub (acknowledge, don't persist).

**The loop:** under the agent's system prompt, answer each user turn the developer
types; when the agent would call a tool, **execute the real call**, append the
result, and continue (cap ~10 tool hops, like the pod). Show the turns + tool
calls so the developer can judge the behavior.

**Iterate:** tweak `instructions` (`md_update AgentM` / `agents/specs/<agent>.json`)
and re-run — no redeploy needed: call `agent_prompt` again with
`instructionsOverride` set to the edited body to get the freshly-composed prompt.
Redeploy when you want the canonical, exactly-as-deployed check.

In plain English: *"role-play the ListingAssistant agent as a homeowner so I can
tune its prompt."*

### Codeful agents — role-play the loop, run the hooks for real

A codeful handler is the loop **sandwiched between Python hooks**, so role-play
the whole handler by running the hooks as real Python around the loop role-play:
1. **`boot`/`restore`** — run as real Python (a one-liner harness: import
   `agents/<snake_name>.py`, call `boot(params)` / `restore(params, state)`; their
   `ctx.*` lookups hit the deployed app). Get `state`.
2. **The loop** — role-play exactly as above (adopt `agent_prompt`, drive turns,
   execute real tools) → a final markdown + a `stop_reason` you pick.
3. **`post_process`** — run as real Python with the role-played result + `state`
   (it persists via `ctx.*`).

> **If the AgentM declares an `outputSchema` (B6):** the deployed pod extracts the
> turn's structured output automatically and exposes it as `result.output`. The
> role-play loop does **not** run that step — so when you build the role-played
> `result`, also **produce the structured output yourself** (act as the extractor:
> map the conversation to the `outputSchema`) and set it as `result.output` before
> calling `post_process`. Otherwise `result.output` is `None` locally and you won't
> exercise the handler's output-handling branch. For MockCtx unit tests, use
> `ctx.agent.preload_output({...})`.

This runs the actual hook code (the part codeful adds) while you role-play the
loop — no agent redeploy. (This is why the hooks are factored into named
functions.) For **oneshot**, there's no loop: just produce the structured output
for the `ctx.llm` call (or use the MockCtx test above).

> **Testing layers** (full detail — fetch the testing reference:
> `https://api.trillo.ai/trillo-ai-docs/content/04-developer-guide/22-agent-testing.md`):
> (1) MockCtx unit (above) → (2) role-play (here) → (3) local-pod fidelity
> (future) → (4) deployed `agent-test`. Layers 1–2 need no agent redeploy.
