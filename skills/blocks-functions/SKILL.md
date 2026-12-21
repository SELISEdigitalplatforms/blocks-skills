---
name: blocks-functions
description: "Backend code on the Blocks OS Function App: all of a project's functions are one TypeScript workspace (functions/<id>.ts + .blocks/functions/<id>.json) you pull, edit, push and deploy with `blocks logic function *`; who may call (Public, Signed-in, Restricted + role grants), config and secrets, runs/logs/events, rollback. Call it from app code with `blocksClient.logic.functions.call()/invoke()` or from a workflow `function` step. Not for event graphs (blocks-workflow) or third-party API passthrough (blocks-proxy)."
---

When invoking a project-scoped `blocks` command, either use the resolved account's saved selection or pass `--project <tenantId>` for that one command without changing saved state. `--project` applies to CLI commands only, never SDK calls.

# Blocks Functions

All functions of a project are **one TypeScript app** (the Blocks OS Function App). Its code lives in a git-like workspace on the platform. Each user edits their own **draft**. A **commit** saves the draft, and a **deploy** builds every function of a commit at once. There are two surfaces:

- **CLI: `blocks logic function *`** for writing and operating: pull/push the workspace, create functions, settings, access, deploy, rollback, runs, logs, events, config and secrets. **There is no SDK equivalent.**
- **SDK: `blocksClient.logic.functions.*`** for calling a *deployed* function from app code: `call()`, `invoke()`, `invokeRaw()` (streaming), `url()`.

For CLI work, use blocks-bootstrap first when the account or project context is unknown. Reading needs the `blocks-logic::function::read` permission; changing needs `blocks-logic::function::manage`.

**Local snapshot:** `blocks/logic/functions.json` (written by `blocks pull --only logic`) lists the **live** functions with id, name, visibility, triggers, routes and access. It has no source. Read it before listing, and check `_meta.tenantId` / `_meta.pulledAt`. The code comes from `blocks logic function pull`.

> CLI 0.12.0 and older drive the retired per-function sandbox (`save`, `test`, `versions`, `index.js` handlers). Those commands fail against Blocks OS now. If `blocks --version` is older than the minimum stated in blocks-bootstrap, upgrade first.

## Workspace layout

```text
functions/[a/b/c/]<id>.ts            export default async function (input, ctx); at most 3 folders; the id is the file name, unique in the project
.blocks/functions/<id>.json          settings: visibility, triggers, routes, access, tags, actions, limits
middleware/<name>.ts                 before/after/error hooks, with .blocks/middleware/<name>.json (match by functions or tags)
lib/**/<name>.ts                     shared code, imported as '@lib/<name>'
init.ts                              onStart / onStop
package.json                         npm packages
```

The handler contract, the settings file and the `ctx` rules are in [references/handler.md](references/handler.md). The full loop (create → pull → edit → push → deploy → invoke) is in [flows/author-test-deploy.md](flows/author-test-deploy.md).

## Lifecycle: push is not deploy

```
create / edit ──► push (your draft) ──► commit ──► deploy (build + live) ──► invoke / call
                                                   ▲ deploy commits a changed draft itself
```

- **Pushing and committing never change what callers get.** Callers get the **live commit** until a deploy succeeds. Settings (`set`, `create`) are files in the draft too, so they are not live until deploy. `access grant|revoke` and `config` / `secrets` / `pause` take effect at once.
- **One deploy per project at a time.** `409 FN_DEPLOY_IN_PROGRESS` names the running deploy (`deploys wait|cancel <id>`). Builds per hour are capped (`429 FN_DEPLOY_RATE_LIMIT`; the same input and rollbacks do not count).
- **`deploy` records the live commit in Blocks OS.** After `--no-wait`, always finish with `deploys wait <id>`, or the live commit is not recorded.

## CLI: by task

| Task | Commands |
|---|---|
| Code | `blocks logic function pull [--dir <d>]`, `push [--dry-run] [--force] [--delete-missing]`, `files`, `diff`, `commit [--message]`, `history [--path]`, `drop [--path]`, `merge`, `conflicts <path>`, `revert <commit-id>`, `export` / `import <file.zip>`, `types` |
| Functions | `blocks logic function create <id> [--visibility restricted\|signed-in\|public] [--route "POST /quotes"] [--folder a/b]`, `delete <id>`, `settings <id>`, `set <id> …`, `list [--draft]` |
| Who may call | `blocks logic function access show\|roles\|users <id>`, `access grant\|revoke <id> --role <slug>` |
| Ship | `blocks logic function deploy [--message <m>] [--no-wait]`, `rollback`, `deploys list`, `deploys get <id> [--log]`, `deploys wait\|cancel <id>` |
| App | `blocks logic function status`, `limits`, `rules`, `pause\|resume <id>` (or `--all`), `switches [--websockets on\|off] [--workflow-step on\|off]` |
| Config and secrets | `blocks logic function config list\|set <key> <value>\|unset <key>\|status`, `secrets list\|allow <name>\|remove <name>` |
| Debug | `blocks logic function runs list [--function <id>] [--status error]`, `runs get <request-id>`, `runs logs <request-id>`, `logs [--function] [--level error]`, `stats [--daily]`, `events list [--status failed]`, `events get\|replay\|delete <event-id>`, `events clear` |
| Call | `blocks logic function invoke <id\|route/path> [--method] [--data '<json>'] [--as-impersonated]`, `url <id\|route/path>`, `send-action <id> --action <a> --payload '<json>'`, `run-schedule <id> [--index <n>]` |

Every write (`push`, `commit`, `drop`, `merge`, `revert`, `import`, `create`, `delete`, `set`, `access grant|revoke`, `deploy`, `rollback`, `deploys cancel`, `pause|resume`, `switches` with a flag, `config set|unset`, `secrets allow|remove`, `events replay|delete|clear`, `send-action`, `run-schedule`) takes `--dry-run` first, then `--yes` after the user approves. `invoke` runs real code with real side effects.

## Who may call a function

| Visibility | Caller needs | Set with |
|---|---|---|
| **Restricted** (default, stored as `private`) | A Blocks token of the project **and** a role that holds the function's IAM permission `fn::<id>::<8 random>` | `create <id>` or `set <id> --visibility restricted` creates that permission **with no roles**, so nobody can call until `access grant <id> --role <slug>` |
| **Signed-in** | Any valid token of the project (a user or client credentials); no permission check | `--visibility signed-in` |
| **Public** | Only the project key (`x-blocks-key`) | `--visibility public` |

- A deploy is refused with `FN_PERMISSION_MISSING` while a Restricted function's permission is missing in IAM.
- A role change reaches a caller only with a **new token**. An old one answers `FN_ACCESS_CHANGED` or `FN_FORBIDDEN`.
- A webhook provider that cannot send a Blocks token needs a **Public** function. Verify the provider's signature inside the handler.

## SDK: calling a deployed function

```ts
import { BlocksFunctionError } from "@seliseblocks/client";
import { blocksClient } from "../../lib/blocks/client";

const quote = await blocksClient.logic.functions.call<{ total: number }>("quote", {
  method: "POST",
  body: { items: [{ sku: "A1", qty: 2 }] }
});
const order = await blocksClient.logic.functions.call("shop/orders/42", { method: "GET" }); // a declared route
```

- **The target** is a function id or a declared custom route path. `path` appends to it, `query` adds parameters, and `method` defaults to POST.
- **`call(target, options)`** returns the parsed body. **`invoke()`** returns `{ status, headers, body, requestId }`. **`invokeRaw()`** returns the unread `Response` for streaming. **`url(target, path?)`** returns the absolute URL to give to another backend.
- **Answers are always synchronous.** There is no 202 + poll token, `waitForResult` or `BlocksFunctionRunError` any more (client 0.4.0). Start long work with `ctx.queue.add` and answer at once.
- **Errors.** A `{ code, message, fix, requestId }` body throws `BlocksFunctionError`, which extends `BlocksApiError` and has `code`, `fix`, `requestId`, `retryable` (429/502/503/504) and `retryAfterSeconds`. Retry only when the function is safe to repeat.
- **Tokens.** The SDK sends the signed-in user's token. Set `auth: false` for a Public function called without a session.

**Callers outside the app:** `blocks logic function url <id>` prints the URL and the headers to send: the project as `x-blocks-key`, plus a Bearer token unless the function is Public.

## Workflow steps

A workflow `function` step calls the deployed function with the run's user token, or with no token when no signed-in user started the run. `blocks logic function list` shows `canBeCalledOverHttp` / `needsSignedInCaller` for each function: a Restricted or Signed-in function fails in a step that has no user. `switches --workflow-step off` stops all such calls. A deploy that deletes a function a published workflow step calls fails with `FN_DEPLOY_FUNCTION_IN_USE`. See blocks-workflow for the node shape.

## Limits

Read the plan's values with `blocks logic function limits`. An HTTP call answers within **120 s** (`504 FN_TIMEOUT`). Background runs (`ctx.queue`, Actions, schedules) get up to **30 min**. On a free plan the app sleeps when idle, so the first call answers `503 FN_WAKING`: retry it. Single runs are kept **7 days** (`runs list`), and the daily summary 365 days (`stats --daily`). A file is at most 512 KiB, and the workspace at most 2000 files / 10 MiB.

## Error codes

| Code | Meaning / next step |
|---|---|
| `FN_CONFLICT` | `push`: the file changed on the server and here since the last `pull`. Pull, merge by hand, push again; `--force` overwrites only after the user agrees. |
| `FN_NO_SYNC_BASE` | `push` from a folder that was never pulled would overwrite server files. Pull into an empty folder first. |
| `FN_FIREWALL_REFUSED` | The API's firewall refused the upload (HTTP 403). The named files declare `const <name> = …` (or `let`) and `export default <name>`. Rewrite them as `export default async function (input, ctx) { … }` and push again. |
| `FN_TOO_LARGE` | A file over 512 KiB, or the workspace over its limits. Nothing was sent. |
| `FN_MERGE_CONFLICT` | A commit met someone else's change. Run `conflicts <path>`, fix it, push, commit. |
| `FN_DEPLOY_IN_PROGRESS` / `FN_DEPLOY_RATE_LIMIT` | Wait (`deploys wait <id>`) or retry later. |
| `FN_DEPLOY_*` (build failed) | `deploys get <id> --log` shows the build log. |
| `FN_DEPLOY_FUNCTION_IN_USE` | A published workflow step calls a function this deploy removes. |
| `FN_PERMISSION_MISSING` | A Restricted function has no active IAM permission. Run `set <id> --visibility restricted` to make one. |
| `FN_NO_TOKEN` / `FN_FORBIDDEN` / `FN_ACCESS_CHANGED` | The caller has no token, its role lacks the permission, or the token predates a role change. |
| `FN_ROUTE_NOT_FOUND` | Not deployed, wrong id, or no such route. Run `list`, then `deploy`. |
| `FN_FUNCTION_PAUSED` / `FN_TENANT_PAUSED` | Run `resume <id>` / `resume --all`. |
| `FN_WAKING` / `FN_TIMEOUT` / `FN_RATE_LIMIT` | Retry: wake-up, over 120 s, rate limit. |
| `FN_FETCH_BLOCKED` | The function opened a raw connection. Only HTTP/HTTPS calls leave a function. |

## Gotchas

- **Pull before you edit, and pull after `create`.** `create` writes the new files in the server draft, not locally.
- **Deploy after every change you want live**, including settings. `invoke` and the SDK reach the **live** commit, not your draft.
- **`invoke` sends no token by default** (a Public caller), so a Restricted function answers `401 FN_NO_TOKEN`. `--as-impersonated` sends your own impersonated token and prints a warning: the function runs as you, and one with `allowImpersonatedToken: true` receives that token. Use it only on code you have read.
- **Background work runs at least once** (5 attempts with backoff). Give every `ctx.queue.add` / Action an idempotency key and make handlers idempotent. Failed events are kept 7 days: `events get`, then `events replay`.
- **Never put a secret in `config`.** Create it with blocks-secrets, run `secrets allow <name>`, and read it with `ctx.secrets.get(name)`. `config set` refuses a secret-looking key unless `--plain`.
- **HTTP/HTTPS only.** Packages that open their own sockets (SMTP clients, Redis, MongoDB/SQL drivers, AMQP Service Bus, MQTT) fail with `FN_FETCH_BLOCKED`. Use the service's HTTP API with `fetch`, or `ctx.blocks` for Blocks APIs.
- **Don't copy the platform types.** `blocks logic function types` writes them locally for type checks, and `rules` prints the build and runtime rule values.
- **Pick the right tool:** one upstream API call with a hidden key → blocks-proxy; a multi-step graph started by data, a schedule or a webhook → blocks-workflow; custom code → this skill.

## Example trigger prompts

- "Write a function that computes shipping quotes and call it from checkout." → [flows/author-test-deploy.md](flows/author-test-deploy.md), then `blocksClient.logic.functions.call("quote", …)`.
- "Why did my function fail last night?" → `blocks logic function runs list --function <id> --status error --json`, `runs get <request-id> --json`, `logs --function <id> --level error --json`.
- "A background job keeps failing." → `events list --status failed --json`, `events get <id> --json`; fix, deploy, `events replay <id>`.
- "Let Stripe call our function as a webhook." → `set <id> --visibility public --route "POST /stripe"`, deploy, `url stripe`. Verify the signature in the handler.
- "Only managers may call the approval function." → `access grant approve --role manager --dry-run`, then `--yes`.
- "Use our OpenAI key in the function." → blocks-secrets to create it, `secrets allow OPENAI_API_KEY`, `ctx.secrets.get('OPENAI_API_KEY')`.
- "Roll back the last deploy." → `blocks logic function rollback --dry-run`, then `--yes`. To return to an older commit, run `revert <commit-id>`, then `deploy`.
