# Flow: Named Blocks instances

A Blocks **instance** is one Blocks deployment. `selise-cloud` is built in, is the default, and cannot be removed or refreshed (`instance_builtin_readonly`). Use this flow when the user names a self-hosted or other Blocks deployment, gives its console URL, asks which instance is active, or a command fails with an instance error code. Users who only work on SELISE cloud stay on `selise-cloud`; do not ask them for a URL.

Everything here goes through `blocks`. Never fetch `/.well-known/blocks.json`, `runtime-config.js`, or any other discovery URL with raw `curl`/`fetch`. Never open or edit the CLI config file or `blocks.json` by hand — `blocks.json` is a project file the CLI writes. Ask the CLI for flags you have not just read: `blocks help instance <command>`.

`blocks instance add`, `import`, and `remove` are local commands. They have no `--dry-run`. Agent runs are not interactive: without `--yes` and without a TTY the CLI exits 1 with `confirmation_required`. Show the printed values, get approval, then re-run with `--yes`. Never add `--yes` before the user approves.

`apiKey` / X-Blocks-Key in `blocks instance list` and `blocks instance show` output is the root tenant ID, a public identifier. You may relay it. Tokens and the CLI's config files stay off-limits.

## Resolution order

Every command resolves its instance in this order, and resolving never calls the network:

1. `--instance <name>`
2. `BLOCKS_CLI_INSTANCE`
3. the nearest `blocks.json` `"instance"` pin
4. the `--account`'s instance
5. the active instance
6. `selise-cloud`

`--instance <name>` or `BLOCKS_CLI_INSTANCE` overrides a folder pin for that one command. Prefer `--instance <name>` for a one-off command on another instance instead of changing the active instance.

## Add from a console URL

Preconditions: the CLI is installed and new enough to know `blocks instance` (see the bootstrap skill). If the user did not give the console URL, ask for it. Do not invent a URL, name, or client ID.

```bash
blocks instance add <console URL>
```

Optional flags from `blocks help instance add`: `--name <n>`, `--display-name <t>`, `--client-id <id>`, `--use`, `--strict-version`, `--json`. Pass `--name` only when the user chose a name. Add `--use` only when the user wants the new instance active now.

The CLI discovers the instance, checks IAM and version, and prints Name, API base URL, X-Blocks-Key, IAM URL, OS URL, and CLI client ID. Show those values to the user and ask them to confirm. After they say yes:

```bash
blocks instance add <console URL> --yes
```

Without a TTY the first run exits 1 with `confirmation_required` after printing the values. That is expected. Do not re-run with `--yes` until the user approves.

If discovery falls back to the console's `runtime-config.js`, the CLI client ID is not published (except on SELISE cloud hosts) and the CLI fails with `instance_client_id_required`. Ask the user or the instance's operator for the CLI client ID and re-run with `--client-id <id>`. Never invent one.

## Manual add

Use manual add only when discovery fails (`instance_discovery_failed` / `instance_discovery_invalid`) and the user or the instance's operator supplies the values:

```bash
blocks instance add <name> --manual --api-url <url> --x-blocks-key <id> --client-id <id>
```

Optional: `--iam-url <url>`, `--os-url <url>`, `--service-version v4`, `--display-name <t>`, `--use`, `--yes`. Missing `--api-url` or `--x-blocks-key` fails with `missing_argument`. Show the values, get approval, then re-run with `--yes`.

## Sign in

After the instance exists and the user wants to sign in to it:

```bash
blocks login --instance <name>
```

Pass `--account <name>` when the user names an account. Without `--account`, a new account on a custom instance is named after the instance. Then continue with [project-selection.md](project-selection.md). `blocks use <tenantId>` also writes the instance pin into `blocks.json`.

On SELISE cloud, keep using `blocks login --account <name>` as the bootstrap skill already says.

## List and show

```bash
blocks instance list --json
blocks instance show --json
blocks instance show <name> --json
blocks instance show <name> --refresh
```

`list --json` returns `{ activeInstance, projectInstance, instances[] }`. `*` marks the active instance; `(project)` marks the one this folder's `blocks.json` pins. `show` with no name prints the resolved instance. `--json` includes `lastAccount`. `--refresh` re-runs discovery and never renames. `--refresh` on `selise-cloud` fails with `instance_builtin_readonly`. If refreshed discovery reports a different `apiBaseUrl`, `apiKey`, or `iamBaseUrl`, the CLI fails with `instance_mismatch` and changes nothing.

## Switch and pin

```bash
blocks instance use <name>
blocks instance use <name> --pin
```

`use` makes the instance active and selects its last-used account. `blocks.json` stays untouched unless `--pin` is given. Use `--pin` only when the user wants this folder pinned. JSON: `{ activeInstance, activeAccount, pinned }`.

`blocks use <tenantId>` writes both the project selection and the instance pin (`name`, `apiBaseUrl`, `apiKey`, `osBaseUrl`; no secrets). `blocks deselect` removes the project selection and leaves the instance pin.

Never switch the active instance unless the user asks.

## Remove

`blocks instance remove <name>` is destructive: it logs out and deletes the instance's accounts, then deletes the instance. If it was active, `selise-cloud` becomes active.

```bash
blocks instance show <name>
blocks instance show <name> --json
```

Name the accounts (`Last account` in text output; `lastAccount` in `--json`). Get explicit approval, then:

```bash
blocks instance remove <name> --yes
```

`blocks instance remove selise-cloud` fails with `instance_builtin_readonly`.

## Export and import

Move an instance between the CLI and the browser extension with:

```bash
blocks instance export <name>
blocks instance export <name> --format extension
blocks instance export --format cli
blocks instance import <file>
blocks instance import -
```

Default export format is `extension`: `{ "BLOCKS_PUBLIC_API_BASE_URL", "BLOCKS_X_BLOCKS_KEY" }`. `--format cli` prints `{ "blocksInstances": 1, "instances": [...] }` and exports every instance when no name is given. Exports never contain tokens or accounts. Any other format fails with `invalid_argument`.

Import accepts either format. Extension JSON without `--name` in a non-interactive run fails with `missing_argument`. Show the printed values, get approval, then re-run with `--yes`. Optional import flags: `--name <n>`, `--client-id <id>`, `--display-name <t>`, `--use`, `--strict-version`.

## CI variables

- `BLOCKS_CLI_INSTANCE` — select the instance for this process.
- `BLOCKS_CLI_API_URL` — override the resolved instance's API base URL.
- `BLOCKS_CLI_OIDC_URL` — override the resolved instance's IAM URL.
- `BLOCKS_CLI_OS_URL` — override the resolved instance's console URL.
- `BLOCKS_CLI_ROOT_TENANT_ID` — override the resolved instance's X-Blocks-Key.
- `BLOCKS_CLI_CLIENT_ID` — override the resolved instance's CLI client ID.
- `BLOCKS_CLI_STRICT_VERSION=1` — refuse a platform version outside the CLI's supported range.
- `BLOCKS_CONFIG_DIR` — isolate CLI config; do not set it for ordinary local work.
- `BLOCKS_STRICT_FLAGS=1` — hard-fail an unrecognized flag.

## Error codes

| Code | Agent response |
|---|---|
| `instance_not_found` | Run `blocks instance list --json`; ask the user which instance; never pick one. |
| `instance_not_configured` | The folder's `blocks.json` pins an instance not in this CLI. Offer `blocks instance add <osBaseUrl from the error's next step>` after asking the user. |
| `instance_mismatch` | The pin or refreshed discovery disagrees with the local instance. Report both values; do not remove or re-add without approval. |
| `instance_exists` | Already added; use `blocks instance show <name>` and, if wanted, `blocks instance use <name>`. |
| `instance_name_invalid` | Ask for a name of 1–63 lower-case letters, digits and `-`, not `selise-cloud`. |
| `instance_url_insecure` | Ask for an `https://` URL. |
| `instance_discovery_failed` / `instance_discovery_invalid` | Report what was tried; ask the user whether to use manual add with values from the instance's operator. Never fetch the discovery URL with curl. |
| `instance_iam_unreachable` | Report; ask the user to check the IAM URL with the operator. |
| `instance_client_id_required` | Ask the user or operator for the instance's CLI client ID; re-run with `--client-id <id>`. Never invent one. |
| `instance_unsupported_version` / `instance_routing_unsupported` | Report; do not add `--strict-version` removal advice beyond the CLI's own next step. |
| `instance_builtin_readonly` | `selise-cloud` cannot be removed or refreshed. |
| `instance_import_invalid` | Report the field message; ask for a corrected file. |
| `confirmation_required` | Show the printed values, get approval, re-run with `--yes`. |
| `account_instance_mismatch` | The `--account` belongs to another instance. Report both; ask which to use. Never send with another account. |
| `account_not_selected` (custom instance, no account) | Run `blocks login --instance <name>` after asking. |
| `config_migration_failed` | Report the CLI's next step (make the config directory writable); never edit the config file. |
| `missing_argument` / `invalid_argument` | Read `blocks help instance <command>` and supply the missing or corrected argument; never invent a value. |

If `blocks instance` is an unknown command, the CLI is older than the minimum. Compare `blocks --version` with the minimum CLI version in [../SKILL.md](../SKILL.md) and follow that skill's upgrade-confirmation rows. Never install without a yes.

## Verify

- `blocks instance list --json` shows the instance the user intended, and `activeInstance` / `projectInstance` match what they asked for.
- After sign-in, `blocks auth status` prints `Instance: <name>`.
- You have not written a URL, client ID, or X-Blocks-Key from memory — every value came from CLI output or the user.
- You have not opened the CLI config file or edited `blocks.json` by hand.
