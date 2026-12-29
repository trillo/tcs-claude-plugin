---
description: The Functions step — generate serverless function specs AND Python code from the SoftwareSpec/EntityModel, test them locally (offline pytest + MockCtx) and against the deployed app, and (post-deploy) seed data. Use after EntityModel, or when the user wants to add, edit, or test a function.
---

# Step: Functions — specs + code

Functions are serverless handlers beyond CRUD. You generate the spec **and**
the Python, ground the code on the real toolkit API, and test it. Depends on
`EntityModel` being COMPLETED.

## Generate

> **Never generate authentication/identity functions.** The platform owns the
> *entire* identity surface — login, logout, signup, password set/change/reset
> (incl. admin reset), OTP send/verify, MFA/2FA setup/disable/challenge/validate,
> backup codes, email/phone verification, token issue/refresh/invalidate/revoke,
> session management, user/role admin. These are NOT app functions: they write
> protected platform classes and are dead on arrival. **If a spec lists one
> (e.g. `sendOtp`, `setupMfa`, `resetPassword`), skip it** — don't write a spec
> or code for it. More generally, a function must **never read or write the
> platform identity/secret classes** (`User`, `UserToToken`, `UserToTenant`,
> `AppRole`, `UserToAppRoleToTenant`, `Invitation`, `OAuth*`, `AppSecret`,
> `ExternalService`) — those are reached only through dedicated platform APIs.

1. `step_guide({step:"Functions"})` → prompt + `expectedOutputSchema` +
   `systemClasses` + a toolkit note.
2. **Ground on the installed `aos_toolkit`** typed API (`data`, `files`,
   `email`, `sms`, `um`, `audit`, `responses`, `memory`, `telemetry` for
   OTel-shaped spans/logs/events (routes to Postgres by default, OliverDB
   when the app opts in — see the telemetry callout below), `service` for
   outbound HTTP, `secret` to read app credentials) — run **`toolkit_status()`** to install
   or re-align the toolkit first (setup below). Send SMS with `ctx.sms.send(to, body)`
   or `ctx.sms.send_template(to, name, variables)` (E.164 numbers). **Ground all code on these signatures — do
   not guess the API.** For an **external integration** (Stripe, Gusto, …): read
   the key with `ctx.secret.get("…")` and call the API with `ctx.service`
   (a thin `httpx` client — any method; you pass headers/auth), e.g.
   `key = ctx.secret.get("stripeApiKey"); ctx.service.post(url,
   headers={"Authorization": f"Bearer {key}"}, json=…)`. Don't import `httpx`
   directly, and never read `AppSecret`/`ExternalService` via `ctx.data`.
   **Logging/progress:** use `ctx.task.log("…")` (`.info/.warn/.error`) — console + a
   durable per-task `TaskEvent` (auto-tagged with the conversation for agents). Do **not**
   use `ctx.audit.log` for tracing — that's a separate compliance trail, not in the task
   stream. And in a **sync** function do **not** also `print()` the same lines: sync
   `Result.logs` merges captured `print()` with the `ctx.task.log` buffer, so logging both
   ways duplicates each line — pick `ctx.task.log`.
3. Ground on the model: `md_get SoftwareSpec`, `md_list ClassM` (custom +
   system entities).
4. Write each function — spec **and** Python:
   `md_create modelClassName="FunctionM" name="<camelCaseName>" content={name,
   functionName, description, params, returns, code, runtime, ...}`.
   **Generate both names yourself, in the right case** — don't rely on the
   server to convert:
   - **`name`** — the **camelCase** linkage key, matching the function's name in
     `SoftwareSpec.functions` / agent tool bindings / `/fn/{name}` **exactly**.
     It's the join key across artifacts, so the casing must be stable — always
     camelCase, never snake_case (a snake_case name would be normalized and an
     acronym like `draftHTMLDoc` could drift to `draftHtmlDoc`, breaking the
     match with the spec).
   - **`functionName`** — the **snake_case** form of `name` (functions are
     Python). This is the workspace file/symbol: `functions/<functionName>.py`
     holds the `def handler(...)`, so the code reads naturally snake_case while
     the linkage key stays camelCase. (NodeJS later: `functionName == name`.)
   Example: `name: "draftHTMLDoc"`, `functionName: "draft_html_doc"`,
   file `functions/draft_html_doc.py`.

> **One-shot LLM from a function must be `async` + `await`ed.** A function can call
> `ctx.llm.*` (`generate` / `process_document`) for single-shot document/data
> processing — these are `async`, so the handler must be `async def handler(...)`
> and `await` the call. A missing `await` does **not** raise at the call site; it
> returns a coroutine that fails downstream with a misleading error about the
> model's output. (`ctx.llm` is the runtime — don't list it in `capabilities`.)

> **Sandbox imports are allowlisted.** Function code may import only:
> `json, datetime, math, re, collections, itertools, functools, hashlib, base64,
> uuid, time, typing, asyncio, httpx, csv, secrets, random, string, decimal, hmac,
> io, os, urllib` (plus `aos_toolkit`). Anything else — `inspect`, `requests`,
> `pandas`, `numpy`, … — raises `Importing module '<x>' is restricted` at runtime.
> Notably **`datetime` is available**, so do date/time math with it (no need to
> hand-roll epoch conversions); use `ctx.service` (httpx) for outbound HTTP, never
> `requests`. `exec`/`eval`/`compile`/`__import__` are also blocked.

> **Storing files? Read the file API first.** `ctx.files` has nine methods and **two
> upload paths** that are easy to get wrong: create a **folder first**, then either
> (A) `upload_url` → PUT the bytes → `upload_succeeded` (**finalize required**) for
> large/binary files, or (B) `save_content`/`get_content` (immediate, no finalize)
> for small text/JSON/CSV. Full guide — fetch
> `https://api.trillo.ai/trillo-ai-docs/content/04-developer-guide/23-files-and-folders.md`
> (sharing is a separate topic: `…/11-file-sharing.md`).

> **Managing users? Mind the admin split.** `ctx.um` is **admin-only** except two
> methods a non-admin function may call: **`provision_user`** (create a user on the
> caller's behalf) and **`generate_access_link`** (passwordless sign-in link —
> declare it `grantable:privileged` and never on a guest path). Everything else
> (`add_user`, `update_roles`, `invite_user`, …) needs admin or returns
> `AOSPermissionDenied`. Full guide — fetch
> `https://api.trillo.ai/trillo-ai-docs/content/04-developer-guide/24-user-management.md`.

> **Emitting observability telemetry? `ctx.telemetry` is the surface.**
> Three emit methods: `emit_span(...)`, `emit_log(...)`, `emit_event(...)` —
> plus `query(sql)` for reads. Each emit takes a `sink` kwarg with three
> values: `None` or `"postgres"` → immediate Postgres write (default);
> `"oliverdb"` → OliverDB via a scoped write key AOS provisions, or
> **raises `AOSException`** if the app has `AppConfig.analyticsDbEnabled=false`
> or its `analyticsDbUrl` isn't set. There is no silent fallback — the caller
> either asks for OliverDB (and gets it or a loud failure) or asks for
> Postgres explicitly.
>
> Copy-paste-modify pattern for writers — one line at the top:
> ```
> sink = params.get("telemetrySink", "postgres")
> ctx.telemetry.emit_span(..., sink=sink)
> ```
> **Always set `resource_attributes["service.namespace"] = str(ctx.app_id)`**
> so the scoped read key's row-pin matches your app; without it, your app's
> own reads will filter your own writes out.
>
> `emit_log` / `emit_event` today RAISE on `sink="oliverdb"` because
> OliverDB's tenant schema is span-only. Omit `sink` or pass `"postgres"`
> until the logs/events tables ship upstream.
>
> For **reader** functions supporting both stores, use the **dispatcher
> pattern**: `_handler_postgres` (existing Postgres code) +
> `_handler_oliverdb` (SQL via `ctx.telemetry.query`) both returning the same
> shape, chosen by `params.get("telemetrySink") == "oliverdb"`.
>
> Full guide with copy-pasteable examples, all five failure modes with fixes,
> and pointers to seven working reference implementations:
> `trillo-observability/docs/app_team_oliverdb_guide.md`.

## Permitted APIs (the capability manifest)

Populate **`content.capabilities`** — the platform APIs this function is allowed to
call (shown in the Trillo AI UI as **"Permitted APIs"**). Under manifest enforcement a
function may call only its ambient defaults **plus** what's listed here, so derive it
by reading the `ctx.*` calls in the code you just wrote (this is why the field exists —
Claude Code knows the calls; a heuristic can't). Two entry shapes:

- **Data** — each `ctx.data.<op>("ClassName", …)` → `{ "op": "<read|create|update|
  delete>", "className": "ClassName" }`. Map: get/list/query/count/exists → `read`;
  create → `create`; update → `update`; upsert → **both** `create` and `update`;
  delete/soft-delete → `delete`. One
  entry per (op, class). **List every data class the code touches** — there is no
  ambient data for function code.
- **Platform** — `ctx.email` / `ctx.sms` / `ctx.files` / `ctx.um` / `ctx.audit` /
  `ctx.secret` / … → `{ "method": "POST", "path": "/api/v2.0/…" }`, the REST endpoint
  that `ctx.*` method calls (it's in the installed `aos_toolkit` source —
  e.g. `ctx.email.send` → `POST /api/v2.0/email/send`).

**Do NOT list:** `ctx.service` (outbound HTTP to external APIs — not an AOS endpoint,
not gated by the manifest); `ctx.llm` / `ctx.agent` / `ctx.memory` (the runtime itself);
`ctx.task` / `ctx.telemetry` (task-log + OTel-emit primitives — ambient; OliverDB is
addressed by per-invocation scoped keys, not the manifest); and **calling other
functions** (`ctx.run_function`) — invoking is ambient, and the callee runs under
its *own* manifest. `ctx.run_function` runs the callee **in-process** (no HTTP hop;
inherits your identity/tenant); from an **async** handler use
`await ctx.run_function_async(...)`. Even so, avoid large per-row fan-outs — prefer one
bulk call.

An **empty `capabilities`** is correct when the code only does ambient things (calls no
AOS data/platform APIs — e.g. pure compute, or it only calls other functions). The
field rides the def to AOS on deploy — no extra step.

```json
"capabilities": [
  { "op": "read", "className": "Order" },
  { "op": "create", "className": "Shipment" },
  { "method": "POST", "path": "/api/v2.0/email/send" }
]
```

## Test locally first (offline, MockCtx — fast, no deploy)

Run logic tests in seconds with the toolkit's `MockCtx`. **Default-on: do this
before deploying.** These are *logic* tests against mocked AOS — they catch most
bugs in seconds; the deployed test (next section) is the integration truth.

**One-time workspace setup:**
- **Install the toolkit** — run `toolkit_status()`; it returns the `pip install`
  command for the `aos_toolkit` version this build deploys (a wheel from the
  toolkit's public GitHub release) plus `checkLocalCmd` to see what's installed.
  Install into a venv — the toolkit needs **Python 3.11+**, so if `python3 --version`
  is older (macOS ships 3.9) build the venv with `python3.11` (`brew install python@3.11`):
  `pip install "aos-toolkit[test] @ <url from toolkit_status>"`.
  That provides `aos_toolkit` + `aos_toolkit_mock` (MockCtx) + pytest + the typed
  stubs. Do this once per workspace (skip if `aos_toolkit` already imports at that
  version); if it drifts from the deployed platform, `toolkit_status` shows both
  versions and the re-align command. The user owns the toolkit; don't modify the
  installed files.
- If `.trillo/<appId>/functions/conftest.py` is missing, create it — it supplies
  the `ctx` fixture and puts the functions dir on `sys.path`:

  ```python
  """Workspace test conftest — `ctx` (MockCtx) for local function tests."""
  from __future__ import annotations
  import sys
  from pathlib import Path
  import pytest
  import aos_toolkit
  from aos_toolkit_mock import MockCtx

  _FUNCTIONS = Path(__file__).resolve().parent
  if str(_FUNCTIONS) not in sys.path:
      sys.path.insert(0, str(_FUNCTIONS))

  @pytest.fixture
  def ctx(monkeypatch):
      mock = MockCtx()
      monkeypatch.setattr(aos_toolkit, "ctx", mock)
      for mod in list(sys.modules.values()):  # patch any loaded function module's ctx
          f = getattr(mod, "__file__", None)
          if f and str(_FUNCTIONS) in str(f) and hasattr(mod, "ctx"):
              monkeypatch.setattr(mod, "ctx", mock, raising=False)
      return mock
  ```

**Write the test** `functions/tests/test_<functionName>.py` — **happy + negative
branches** (mirror the toolkit examples): preload the reads the handler makes,
call `handler({...})`, assert on the result and on writes/effects. (`<functionName>`
is the snake_case file name; import the module by that name.)

```python
from <functionName> import handler

def test_happy(ctx):
    ctx.data.preload_get("Product", 1, {"id": 1, "inventory": 10})
    result = handler({"productId": 1, "quantity": 2})
    assert result["success"] is True
    assert ctx.data.was_called("create", class_name="Order")

def test_rejects_missing_param(ctx):
    assert handler({})["success"] is False  # missing required params
```
Assertion surface: `ctx.data.preload_get/preload_create`, `ctx.data.last_call(...)`,
`ctx.data.was_called(...)`, `ctx.audit.was_called(...)`, `ctx.email.was_called(...)`.
Cover happy path + missing/invalid params + not-found + guard failures.

**Run:** `pytest functions/tests/test_<functionName>.py` (offline). Read
failures, fix `functions/<functionName>.py`, re-run — seconds, no deploy.

> Get local tests green **before** deploying. If the user says deploy anyway,
> warn and proceed — local pass is a quality signal, not a hard gate (some
> functions need real data; the deployed test is the real check).

## Test against AOS (integration truth, post-deploy)

After local tests pass → push (`md_update`) → `deploy_app` → `function_test_sync`
(load the `activities` group via `discovery_load_group` if needed): runs the
real function against live AOS data — the check `MockCtx` can't give. Fix
(`md_update FunctionM`) → re-test (no redeploy between code edits; the test sends
your current code).

**Test as a specific role.** AOS behavior is often role- and identity-dependent
(ownership filters, the onboarding matrix, per-role ACL). `function_test_sync`
runs as tenant-admin; to exercise the app **as any role**, mint a role-scoped
token and call AOS directly:
1. **Pick a tenant.** Single-tenant app → use tenant 0 (the default). For a
   **multi-tenant** app (`AppConfig.multiTenant`), `tenant_list({appId})` to see
   tenants; `tenant_create({appId, name})` to make a dev test tenant (multi-tenant
   apps only — single-tenant apps return `APP_NOT_MULTI_TENANT`). Note its
   `tenantId`.
2. `aos_token({appId, role, tenantId})` (activities group) → `{aosToken, aosUrl,
   role, tenantId, expiresAt}`. AOS lazily creates a reserved `_user_<role>`
   test user in that tenant. `role` must be one of the app's `AppRole`s (or
   `admin`); list via `md_list(modelClassName="AppRole", appId=...)`. `tenantId`
   defaults to 0.
3. Exercise with Bash + curl: `POST {aosUrl}/api/v2.0/fn/{name}` (or `/data/...`)
   with header `Authorization: Bearer {aosToken}`. Compare what each role can do.
   Re-mint when the token expires (short TTL). **Dev-only** — refused for
   prod-promoted apps.

**Act as a real tenant user (attribution).** Pass `userId` to `aos_token` / `aos_call`
to mint AS an *existing* user in the tenant (e.g. the tenant's admin) rather than the
synthetic `_user_<role>` — actions then log against the real user. Errors if the tenant
or user is absent (`TENANT_NOT_FOUND` / `USER_NOT_FOUND` / `USER_NOT_IN_TENANT`).
**Switch once instead of repeating ids:** `aos_switch_tenant({appId, tenantId, userId})`
sets an *active identity* for this app, so subsequent `aos_call` / `aos_token` act as that
user automatically (they echo `actingAs`); omit `userId` to reset to the app-admin. This
switches the **app tenant** you act as — never your Trillo AI developer identity (two
distinct axes: your authoring login vs. a tenant inside the deployed app).

## Seed data (optional, post-deploy)

If the app needs seed/reference data, populate it with the AOS data tools
**after deploy** (data tools are deploy-gated).

## Access files

If the app has `access/functions.json` (`app_metadata_get`), every new,
renamed or removed function needs its entry updated in the same change — a
function the file doesn't name is refused after deploy, and its access is set
in the file, not the spec. See **trillo-overview** §6.

## Add one / confirm

Single function: `step_guide({step:"Functions.add"})` (`AOSAddFunction`).
`app_status` → `Functions: COMPLETED`, `Agents: READY`. Summarize, ask to
proceed.
