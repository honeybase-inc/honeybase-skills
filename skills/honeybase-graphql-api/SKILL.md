---
name: honeybase-graphql-api
description: Use the Honeybase GraphQL API with an organization API key (hbk_...) — tasks, processes/workflows, runs, teams, schedules, availability, agents. Honeybase is a workflow-automation platform with no public documentation; AI models are not trained on it, so ALWAYS load this skill before writing any query, mutation or integration against a Honeybase server. Includes the full GraphQL schema as a greppable reference.
version: 2026-12-09
---

# Honeybase GraphQL API

Honeybase is a workflow-automation platform (processes → released workflows → runs, plus human tasks, teams, schedules/availability, and AI agents). This skill is the API documentation — nothing about this API is public or in your training data. Do not guess field or operation names: verify against the bundled schema.

## Endpoint & auth

```
POST {BASE_URL}/api/graphql
Authorization: Bearer hbk_<key>
Content-Type: application/json
Body: {"query": "...", "variables": {...}}
```

- `BASE_URL` is the org's server (e.g. `https://app.honeybase.ai`, or `http://localhost:8080` in dev). Ask the user if unknown.
- The key is an **organization API key** created in *Organization Settings → Developer → API Keys* (or a **personal key** from *Profile → My API Keys*, which acts as its owner within their current role). It is org-scoped and carries an explicit permission set chosen at creation. It is NOT a JWT and never expires mid-session — no refresh dance, just send it on every request.
- **Keys have scopes.** The GraphQL API needs the `graphql` scope (every key created before scopes existed has it; a key created endpoint-only does not and gets 401 here). `endpoint:invoke` scopes let the same key `POST /api/endpoints/<processPublicId>` for exactly the listed endpoints — 403 `{"code":"key_not_scoped"}` for any other endpoint in the organization, 404 for anything else, 401 `{"code":"key_invalid"}` for a dead key, 401 `{"code":"key_revoked"}` if the key is revoked while a call is running, 429 (`Retry-After`) when the key's own per-minute budget or in-flight cap is used up. Scopes are set with `scopes` on `createApiKey`/`createPersonalApiKey` and `updateApiKeyScopes`; `OrgApiKey.graphqlAccess`, `endpointScopes`, `readsRunResults`, `rateLimitPerMinute`, `maxConcurrency` report them.
- A wrong/expired/revoked key → HTTP **401** (uniform; the server won't tell you which). A missing permission → HTTP 200 with an error entry (below). Keys can NEVER manage API keys, rename the org, or do anything the schema marks "Requires Owner or Admin role".

## Token discipline (read this before querying)

1. **Grep `references/schema.gql` instead of introspecting.** The full SDL ships with this skill. `grep -n -A15 '^type TaskMutations'` costs ~20 lines; a full remote introspection costs tens of thousands of tokens. Only fall back to introspection if the target server is likely newer than this snapshot, and then scope it: `{"query":"{ __type(name: \"TaskQueries\") { fields { name } } }"}` — names only, one type at a time, never `__schema` wholesale.
2. **Select only the fields you need.** Never copy a whole type's field list into a selection "just in case".
3. **Ask for small pages.** List operations take `limit`/`offset` (server clamps anyway). Start with `limit: 10`.
4. **Truncate responses before they enter your context**: `curl ... | head -c 2000`, or `| jq '.data.tasks.listTasks | length'` when you only need a count.
5. **Prefer point lookups** (`getTask(taskId:)`, `getProcess(publicId:)`) over list-and-filter.

## Shape of the API

Everything is namespaced one level under the roots. Top-level `Queries` / `Mutations` fields (each resolves to a namespace object whose fields are the operations):

| Namespace | What's in it |
|---|---|
| `tasks` | human work items: list/get/create/update/delete, time series, audit trail (`taskUpdates`) |
| `processes` | processes, workflows (draft/released), runs (`listProcessRuns`, `getProcessRun`), stats |
| `teams` | teams + membership |
| `users` | org members, roles |
| `schedules`, `availability` | job schedules, availability state/history, reassignment |
| `agents`, `tools`, `aiChat` | AI agents, their runs and tools |
| `integrations`, `secrets`, `orgDatabase`, `forms`, `taskViews`, `notifications`, `organize` | as named |
| `dashboards` | SQL charts and dashboards: run ad-hoc SQL (`runDashboardAdhoc`, returns a `queryHandle`), save it as a chart, edit a dashboard with a JSON list of ops (`updateDashboard`, guarded by `expectedVersion`), run a tile with filter values. CSV/JSON export is `GET /api/dashboards/charts/<publicId>/export?format=csv` with the same key |
| `apiKeys`, `organizations`, `oauth`, `auth` | admin/session surfaces — **not usable with an API key** |

**Public (no-login) endpoints.** `processes.setEndpointPublicAccess(processPublicId, enabled, rotate, allowedOrigins, allowAnyOrigin)` makes an endpoint process callable by anyone holding its token at `POST /api/public/endpoints/<token>` (the returned `path`, on the API host); `rotate: true` replaces the token, `enabled: false` revokes it, and `processes.endpointPublicAccess(processPublicId)` reads it (null = not public). Browser pages may call it only from `allowedOrigins` (`[]`, the default, = no website) or, with `allowAnyOrigin: true` (not combinable with a list), from any website; callers without an `Origin` header always pass. Writes need the *Manage releases* and *Build workflows* permissions.

Conventions:
- **Ids are `Long`**; most top entities also have an opaque `publicId` (UUID string). By-id getters dual-accept: pass exactly ONE of `taskId:` / `publicId:`.
- **Dates**: `LocalDate` = `"2026-07-31"`, `ZonedDateTime` = ISO-8601 (`"2026-07-31T12:00:00Z"`). Entity timestamps come back as ISO-8601 strings.
- **`JsonString` fields** (e.g. task `metadata`, integration configs) are JSON **encoded as a string** — double-escape when sending, parse after reading.
- **Permissions**: every operation's docstring in the SDL ends with what it requires (`Requires canManageTasks.`, `Requires Owner or Admin role.`). The key only has the flags granted at creation; grep the docstring before calling and don't retry a `PERMISSION_DENIED`.

## Workflow error policies

Eligible action nodes accept `properties.errorPolicy` with optional `retry` and
`continueOnError`. Read the current input types in the bundled schema. When saving
these settings, send `processes.saveWorkflow(errorPolicyAware: true, ...)`: only
that marker lets the submitted policy set, replace or clear stored settings. An
omitted policy with the marker clears it. Without the marker (or with false),
the server preserves stored policies by node name through database-ID remapping.
Matchers can use `field: reason` with a `FailureReason` name, or `field: httpStatus`
with one code (for example `429` or `503`); both require `kind: exact` and match
trusted diagnostics only. Missing diagnostics do not match; HTTP 402 cannot be
retried or ignored.
Retries can duplicate external writes and spend Honeydrops on every AI attempt.
Policies are stored while disabled and execute only when the server enables them.

## Future process runs

`processes.scheduleProcessRun(input: ...)` accepts numeric `processId`, offset-bearing
ISO `runAt`, optional `triggerNodeName`, JSON-encoded `payload` and replacement `key`.
Requires `canBuildWorkflows` (and `graphql` scope for keys). Time must be more than
one minute ahead, within the configured horizon (default two years); payload is
capped at 65536 UTF-8 bytes. A repeated key moves the pending schedule, retaining
its public UUID. List with `processes.scheduledRuns(processId:, status:, from:, to:,
first:, after:)`: ascending time, inclusive from/exclusive to, page size 50/max 100.
`processes.scheduledRun(id:)` reads one public UUID; alternatively use
`runWorkflowId:` to find the schedule behind a run. `cancelScheduledRun(id:)` affects
only pending schedules (repeating a completed cancellation is safe).

Scheduling returns a pending record, not a started run. Execution uses the latest
release and rechecks the creator/key's authority when due. Paused processes and
exhausted run allowances are skipped. Failed or interrupted starts are not retried.

Scheduled-run replacement keys are limited to 200 characters. Scheduled payloads are visible only to their creator or callers with run-history permission. MCP confirmation shows the replacement key and the existing pending run’s time and creator before replacing it.

## Test runs (`testWorkflow`)

`processes.testWorkflow(scope:, nodeNames:, ...)` runs part of a workflow as a
recorded TEST run and returns the seeded run (poll `getProcessRun` with its
`runWorkflow.runWorkflowId`). It really executes — emails are sent, rows written —
but it is never counted in run metrics or the Runs meter, and Run History badges it
"Test". Requires `canBuildWorkflows`; at most 120 test runs an hour per organization
(`RATE_LIMITED` past that).
- `scope`: `BACKWARD` (the `nodeNames` and everything they need), `STEP` (exactly one
  node), `FORWARD` (one node, then onward like a real run, stopping after `until`).
- Upstream data: `fromRunId` reuses a past run's results for every earlier step that
  has not changed since (the trigger replays that run's real delivery; changed steps
  re-run; a run that never started has no delivery and is refused). The past run is
  never modified; the test links to it. Or `customInputs: [{nodeName, output}]` for
  steps BEFORE the one that runs — `output` is a JSON-encoded step result; the run is
  stored with `testInputs: "custom"` and Run History badges it "Made-up inputs" for
  good. Neither = the triggers' sample payloads.
- `processes.planTestRun` takes the same arguments and runs nothing: it returns what
  would be reused and re-run, and a `graphFingerprint`. Pass that to `testWorkflow` as
  `graphFingerprint` to refuse the run (nothing executes) if the workflow or the replay
  plan changed in between.
- Version: `workflowPublicId` (a draft or release); omit it with `fromRunId` to run the
  exact version that run used.
- A step inside a loop: `STEP` with `fromRunId`, `loopName` (a loop around the step)
  and `iterationIndex` (from 0, an element the run stored; omitted = the last one).
  Loop-body steps cannot start or stop `FORWARD`.

## Errors

GraphQL errors arrive as HTTP 200 with the failed field `null` plus:

```json
{"errors":[{"path":["tasks","createTask"],
  "extensions":{"errorType":"PERMISSION_DENIED","errorMessage":"Permission required: canManageTasks"}}]}
```

`errorType` ∈ `AUTHENTICATION_ERROR` (no/insufficient auth) · `PERMISSION_DENIED` (key lacks the flag — don't retry) · `CONDITION_ERROR` (bad input/state — fix the input) · `EFFECT_ERROR` (server-side failure) · `RELEASE_NOT_APPLIED` (a release, pause or workflow delete did not commit; nothing changed — retry) · `VALIDATION_ERROR`/`PARSING_ERROR` (your query text is wrong — re-check against the schema). Read `errorMessage`: it is written to be user-facing.

## Worked examples

List open tasks:
```bash
curl -s $BASE/api/graphql -H "Authorization: Bearer $KEY" -H "Content-Type: application/json" -d '{"query":
  "query { tasks { listTasks(includeCompleted: false) { taskId name priority dueDate assignedTo } } }"}'
```

Create a task (requires `canManageTasks`; assign to a user OR let a team pick):
```bash
-d '{"query":"mutation($n: String!, $d: LocalDate!, $u: Long) { tasks { createTaskWithAssignment(name: $n, dueDate: $d, priority: \"Medium\", userId: $u) { taskId publicId } } }",
     "variables": {"n": "Follow up", "d": "2026-08-01", "u": 12}}'
```

Run history of a process, newest first:
```bash
-d '{"query":"query { processes { listProcessRuns(processId: 5, limit: 10, offset: 0) { runWorkflowId phase startedAt } } }"}'
```

Who can be assigned (org members):
```bash
-d '{"query":"query { users { listMembers { webUserId firstName lastName email } } }"}'
```

Every task write made with the key is attributed to the key by name in the task's audit trail (`tasks { taskUpdates(taskId:) }`) — you don't need to (and can't) impersonate a user.

## Reference

- `references/schema.gql` — the full SDL. Discovery recipe: `grep -n '^type Queries\|^type Mutations' references/schema.gql` for the roots → `grep -n -A30 '^type <Namespace>Queries'` for operations → `grep -n -B2 -A20 '^type <Entity> '` for fields. Docstrings (in `"..."` above fields) carry argument semantics and required permissions.
- **Human-readable docs** at `https://docs.honeybase.ai` complement this bundle: the GraphQL guides at `https://docs.honeybase.ai/api/` (authentication, conventions, pagination, errors, plus a generated schema reference) and integration setup at `https://docs.honeybase.ai/integrations/` (what each connection's form asks for). Use them for prose and context; keep grepping `references/schema.gql` for authoritative field/operation names.

## Sharing this skill

The folder `.claude/skills/honeybase-graphql-api/` is self-contained — copy it into any project's `.claude/skills/` (or a user's `~/.claude/skills/`) and Claude will load it when asked to work with the Honeybase API. It is also hosted at `https://honeybase.ai/skills/honeybase-graphql-api/` (SKILL.md, references/schema.gql, version.json — compare `version.json` with the `version:` line above to know when to re-download); the MCP `get_graphql_api_skill` tool hands out those URLs. Pair it with an API key scoped to only the permissions the integration needs.
