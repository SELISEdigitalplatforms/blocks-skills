# Author, test and deploy a function

The working loop: create the function in the draft, pull the workspace into the app repo, edit, push, deploy, then call it. Each write runs with `--dry-run` first and `--yes` after the user approves.

## 1. Find or create the function

```bash
blocks logic function list --json                     # live functions
blocks logic function list --draft --json             # ids in your draft
blocks logic function create quote --route "POST /quotes" --dry-run --json
blocks logic function create quote --route "POST /quotes" --yes --json
```

`create` writes `functions/quote.ts` (a starter handler) and `.blocks/functions/quote.json` **in the server draft**. The default is Restricted, so it also creates the IAM permission `fn::quote::<8 random>` with no roles. Add `--visibility signed-in` or `--visibility public` for the other kinds (see "Who may call a function" in the skill).

## 2. Pull the workspace into the repo

```bash
blocks logic function pull --json                     # draft -> ./functions-app (+ .blocks-sync.json)
blocks logic function types --json                    # FnHandler + ctx.* types -> functions-app/.blocks-types (never pushed)
```

Keep the workspace in `functions-app/` (or `--dir <d>`), not under `blocks/logic/`, which is a read-only `blocks pull` snapshot. Commit `functions-app/` with the app if the user wants it in git; `.blocks-sync.json` records what was pulled and makes `push` safe.

## 3. Write the handler

```ts
// functions-app/functions/quote.ts: the types are global, no import line
export default async function (input: { items: Array<{ sku: string; qty: number }> }, ctx: FnContext) {
  if (!input?.items?.length) ctx.throwError(400, 'NO_ITEMS', 'Send at least one item.');
  const prices = ctx.db.collection('prices');
  let total = 0;
  for (const item of input.items) total += ((await prices.findOne({ sku: item.sku }))?.price ?? 0) * item.qty;
  return { total, currency: ctx.config.CURRENCY ?? 'EUR' };
}
```

Keep this shape: a file with `const quote = …` and `export default quote;` is refused by the API's firewall (`FN_FIREWALL_REFUSED` on push).

Full contract: [../references/handler.md](../references/handler.md). A plain value such as `ctx.config.CURRENCY` is set with `blocks logic function config set CURRENCY EUR`. A secret goes through blocks-secrets plus `secrets allow <name>`.

## 4. Push

```bash
blocks logic function push --dry-run --json           # what would be sent
blocks logic function push --yes --json
blocks logic function files --json                    # the draft: status, conflicts, behind
```

`push` sends only files that differ. It refuses with `FN_CONFLICT` a file that changed both on the server and here since the pull: pull again, merge, push. A failed batch lists `applied` / `notApplied`; run `push` again.

## 5. Let callers in (Restricted functions)

```bash
blocks logic function access grant quote --role sales --dry-run --json
blocks logic function access grant quote --role sales --yes --json
```

This takes effect at once (no deploy needed). Callers need a new token.

## 6. Deploy

```bash
blocks logic function deploy --message "quotes v1" --dry-run --json
blocks logic function deploy --message "quotes v1" --yes --json   # commits the draft, builds, waits, records live
blocks logic function status --json                                # live commit, state
```

A failed build exits with its `FN_DEPLOY_*` code: `blocks logic function deploys get <id> --log --json`. `409 FN_DEPLOY_IN_PROGRESS` names a deploy that is already running: `deploys wait <id>`.

## 7. Test the live function

```bash
blocks logic function invoke quotes --method POST --data '{"items":[{"sku":"A1","qty":2}]}' --json                      # Public
blocks logic function invoke quotes --method POST --data '{"items":[{"sku":"A1","qty":2}]}' --as-impersonated --json   # Restricted / Signed-in: runs as you (warning)
blocks logic function runs get <request-id> --json                                                                    # what ran, errors, logs
```

`invoke` has real side effects. Ask before calling a function that writes, charges or sends.

## 8. Call it from the app

```ts
const { total } = await blocksClient.logic.functions.call<{ total: number }>("quotes", {
  method: "POST",
  body: { items: cart.items }
});
```

## Changing it later

Run `pull` (keeps your local edits and lists them), edit, `push`, `deploy`. `diff --from <liveCommitId> --to draft` (the live commit id comes from `status`) shows what the next deploy changes. `rollback` returns to the previous build.
