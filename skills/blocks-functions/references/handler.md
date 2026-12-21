# The handler contract

A function is a TypeScript module under `functions/` whose **default export** is the handler function. The types (`FnHandler`, `FnContext`, `FnMiddleware`, `InitHooks`, `FnUser`, …) are **global** in the platform editor and build, so a function needs no import line. They come from the platform, not from `@seliseblocks/client` (its old `@seliseblocks/client/functions` subpath is gone). For local type checks run `blocks logic function types`; for the exact build and runtime rules (names, limits, triggers) run `blocks logic function rules`. Treat those two as the source of truth and never copy them into the app.

```ts
export default async function (input: { name?: string }, ctx: FnContext) {
  ctx.log.info('called', { method: ctx.request.method });
  return { hello: input?.name ?? 'world' };          // any JSON-serializable value
}
```

**Always write `export default async function (input, ctx) { … }`.** Never write `const hello: FnHandler = …; export default hello;`: the web application firewall in front of the Blocks API refuses a file with `const|let <name> = …` and `export default <name>`. The upload fails with HTTP 403, which `push` reports as `FN_FIREWALL_REFUSED` and names the files of that shape. Rewrite those files and push again.

## `ctx`, the members the CLI documents

| Member | Use |
|---|---|
| `ctx.request` | The incoming request (`method`, …). |
| `ctx.log.info/warn/error(message, data?)` | Log lines, read with `blocks logic function logs` / `runs logs <request-id>`. |
| `ctx.throwError(status, code, message)` | Answer with an error the SDK surfaces as `BlocksFunctionError` (`code`, `message`). |
| `ctx.requestId` | This call's id: the one `runs get` takes, and a good idempotency key. |
| `ctx.config.KEY` | Plain settings from `blocks logic function config set KEY value`. Never secrets. |
| `await ctx.secrets.get(name)` | A Blocks Secrets value, only for names allowed with `secrets allow <name>`. |
| `ctx.db.collection(name)` | The app's own document store (`findOne`, …); limits in `blocks logic function limits`. |
| `ctx.queue.add(functionId, payload, { idempotencyKey })` | Run another function in the background (up to 30 min); answer the HTTP call at once. |
| `ctx.cache`, `ctx.send`, `ctx.schedule`, `ctx.channels` | Cache, Actions, schedules, WebSocket channels: read their signatures in the files `types` writes. |
| `ctx.blocks` | A ready `@seliseblocks/client` for calling other Blocks APIs. |

Background work (`ctx.queue`, `ctx.send`, Actions, schedules) runs **at least once**, with 5 attempts and backoff. The same idempotency key runs once. Make every handler with side effects idempotent.

## Settings: `.blocks/functions/<id>.json`

Change the file with `blocks logic function set <id> …` (read-merge-write; only the flags given change) or edit it and `push`. Either way it is **not live until deploy**.

| Field | `set` flag | Meaning |
|---|---|---|
| `name` | `--name` | Display name (≤128 chars). |
| `visibility` | `--visibility public\|signed-in\|restricted` | Who may call; `restricted` is stored as `private`. Switching to restricted creates the IAM permission. |
| `access.resource` | `--access-resource` | The IAM permission `fn::<id>::<8 random>` of a Restricted function. Never change it by hand without a reason. |
| `triggers` | `--triggers http,action,schedule,websocket` | How it may start. |
| `routes` | `--route "METHOD /path"` (repeat, ≤50) / `--clear-routes` | Custom routes, e.g. `GET /orders/:id`; callers use the path instead of the id. Methods: GET, POST, PUT, PATCH, DELETE, HEAD. |
| `tags` | `--tags a,b` | Used by middleware matching. |
| `actions` | `--actions a,b` | Actions it handles. |
| `skipMiddleware` | `--skip-middleware a,b` | Middleware not applied to it. |
| `rateLimitPerMinute` / `bodyLimitBytes` | `--rate-limit <n>\|default`, `--body-limit <n>\|default` | Per-function limits; `default` removes the value. |
| `invalidToken` | `--invalid-token refuse\|anonymous` | What a bad token does; `anonymous` needs `public`. |
| `allowImpersonatedToken` | `--allow-impersonated-token` | Whether an operator's impersonated token reaches the function. |

## Shared code, middleware, start-up

- `lib/**/<name>.ts`: shared code, imported as `@lib/<name>`.
- `middleware/<name>.ts` with `.blocks/middleware/<name>.json`: before/after/error hooks (`FnMiddleware`), matched to functions by id or tag.
- `init.ts`: `onStart` / `onStop` (`InitHooks`), for clients and connections created once per instance. Instances are reused across calls (possibly different users'), so never keep request data or tokens at module level.
- `package.json`: npm packages. Only HTTP/HTTPS leaves a function, so packages that open raw sockets fail at run time (`FN_FETCH_BLOCKED`).

## Timing

An HTTP call must answer within 120 s (`504 FN_TIMEOUT`). Put longer work on `ctx.queue.add` and return at once, and let the caller poll your own record if it needs the result.
