# Workflow node catalogue

Every node in a workflow file carries `id`, `name`, `category`, `type`, `version` (`"v1"` or `"v2"`; `"v3"` for `function`), `position:{x,y}`, `parameters:{...}`, `settings:{}`, and optional `pinData`/`handle`. This file lists every `type`, its exact `parameters` fields, allowed values, and output handles.

**Versions**: the engine picks the executor by (`type`, `version`). Keep the version a fetched workflow returns. `switch`, `merge`, `splitOut`, `iamUser`, `notification`, `blocksEvent`, `errorTrigger` and `manual` exist only as `"v2"`; every other type runs as `"v1"` or `"v2"` alike. An unregistered version of those other types runs as `"v1"`; a `v2`-only type with another version fails the step.

Categories: `trigger` (entry points), `logic` (branching), `transform` (reshape data), `action` (call something). A workflow has exactly one trigger reached first.

**Expressions** (any string parameter): `{{$json.field}}` = the current item; `{{$node["Node Name"].json.field}}` = a named upstream node's output. Code node scripts use their own names, which depend on the node's `mode`; see [`code`](#code).

**Output handles**: every node emits from a single `source` handle **except** `if`, which emits from `if-true` and `if-false`. Wire handles in `edges[].sourceHandle`.

---

## Triggers (`category: "trigger"`)

### `webhook`
Fires when an HTTP request hits the workflow's webhook URL.
- `httpMethod`: `"GET"|"POST"|"PUT"|"PATCH"|"DELETE"` (default `"POST"`)
- `authType`: e.g. `"none"|"blocksAuthorization"`
- `authorizationMode`: e.g. `"RolesOnly"` when `authType` is `blocksAuthorization`
- `roles`: `{ mode: "and"|"or", values: string[] }`
- `permissions`: `{ mode: "and"|"or", values: string[] }`
- `httpResponseMode`: e.g. `"immediate"|"last"`; `httpResponseData`: e.g. `"all"`
- `organizationId`: string (optional)
- `path`: the webhook path segment (usually the node id)

### `dataGateway`
Fires on a Data Gateway collection change.
- `collectionName`: string (required)
- `schemaName`: string
- `operation`: `"Inserted"|"Updated"|"Deleted"` (required)

Output: one item per changed document. Every item has `Operation`, `CollectionName`, `SchemaName`, `Timestamp` (ISO 8601) and `DocumentId` (the row's `_id`). For `Inserted` and `Deleted`, the row's other fields follow at the top level. For `Updated`, the item has no row fields, only `UpdatedFields: [{ FieldName, OldValue, NewValue }]`, with both values as strings (`""` when empty). An event with no documents emits one item with only `Operation`, `CollectionName`, `SchemaName` and `Timestamp`.

```json
{ "Operation": "Inserted", "CollectionName": "Orders", "SchemaName": "Order",
  "Timestamp": "2026-12-02T08:00:00.0000000Z", "DocumentId": "a1", "Name": "x" }
```

```json
{ "Operation": "Updated", "CollectionName": "Orders", "SchemaName": "Order",
  "DocumentId": "a1", "Timestamp": "2026-12-02T08:05:00.0000000Z",
  "UpdatedFields": [ { "FieldName": "Status", "OldValue": "open", "NewValue": "paid" } ] }
```

Row fields with the same name as an envelope field replace it. `blocksAuthentication` nodes downstream act as whoever made the write: a user, or the client credential that wrote it. A write with no authenticated caller leaves none, and those nodes fail.

### `schedule`
Fires on a cron schedule.
- `triggerInterval`: `"minutes"|"hours"|"days"|"weeks"|"months"|"custom"` (default `"days"`)
- `cronExpression`: string (5- or 6-field)
- interval helpers: `secondsBetweenTriggers`, `minutesBetweenTriggers`, `hoursBetweenTriggers`, `monthsBetweenTriggers` (int)
- time-of-day: `triggerAtHour`, `triggerAtMinute`, `triggerAtDayOfMonth`, `triggerAtWeekdays` (string[])

### `email`
Fires on inbound email to a configured mail server.
- `mailServerConfigurationId`: string (required)
- `testSubject`: string (optional)

---

## Logic (`category: "logic"`)

### `if`  — output handles `if-true` and `if-false`
Branches on one or more conditions.
- `conditionType`: `"all"|"and"|"or"` (all conditions vs any)
- `conditions`: array of `{ left, operator, right, type }`
  - `operator`: `"equals"|"not_equals"|"contains"|"not_contains"|"greater_than"|"less_than"|"greater_or_equal"|"less_or_equal"|"is_true"|"is_false"`
  - `type`: `"string"|"number"|"boolean"|"date_time"|"array"`
  - `left`/`right`: values or expressions, e.g. `"{{$json.output.userCount}}"`

---

## Transform (`category: "transform"`)

### `code`
Runs JavaScript. Returns an object (or array) that becomes the node's output.
- `mode`: `"each"` (run per item) | `"all"` (run once over `$items`; the default, and any value other than `"each"` runs as `"all"`)
- `language`: `"js"` (only JS is supported)
- `script`: the code, e.g. `return { total: $json.a + $json.b };`

What a script can read depends on `mode`:

| | `"each"` (per item) | `"all"` (once) |
|---|---|---|
| Current item | `$json` (also `$item`) | not declared: using `$json` fails the step |
| All input items | not declared: using `$items` fails the step | `$items`, an array of `{ json }` items: `$items[0].json.field` |
| Upstream node | `$node["Name"].json.field` | `$node["Name"].first().json.field`, also `.last()`, `.all()`, `.item(i)`; `$node["Name"].json` is undefined, so `.json.field` fails the step |

In mode `"all"`, when the code node follows the webhook directly, the webhook's item is `$items[0].json` (or `$node["Hook"].first().json`). Valid in mode `"all"`: `return [{ json: $node["Hook"].first().json }];`. These names apply to scripts only; parameter expressions keep the `{{$node["Name"].json.field}}` form above.

### `setfield`
Builds/maps an output object without code.
- `mode`: `"manual_mapping"` | `"json"`
- `manualMappingFields`: array of `{ key, value, type }` where `type` is `"string"|"number"|"boolean"|"json"` (used when `mode` is `manual_mapping`)
- `jsonCode`: a JSON string (used when `mode` is `json`)
- `includeOtherFields`: bool; `otherFieldsMode`: `"all"|"include"|"exclude"`; `includedFields`/`excludeFields`: comma-separated field lists

---

## Actions (`category: "action"`)

### `httpRequest`
Calls an HTTP/REST endpoint.
- `httpMethod`: `"GET"|"POST"|"PUT"|"PATCH"|"DELETE"|"HEAD"|"OPTIONS"` (required)
- `url`: string/expression (required)
- `haveQueryParameters`: bool; `queryParameters`: `{ [k]: string }`
- `haveHeaders`: bool; `headers`: `{ [k]: string }` (e.g. `x-blocks-key`; stored in the node and redacted on export)
- `authenticationType`: `"blocksAuthentication"` | `"clientCredential"` | `""`
  - `blocksAuthentication`: acts as whoever started the run (authenticated webhook caller, the user or client credential whose write fired a `dataGateway` trigger, or the editor user for Execute step / Resume). Schedule, email and anonymous-webhook runs have no such user, and the node fails telling you to use Client Credential.
  - `clientCredential`: set `clientId` only. The engine reads the secret from the project's client credentials at run time; a `clientSecret` in the node is legacy and ignored. An unknown, inactive or secret-less `clientId` sends the request without `Authorization` rather than failing the node.
- `havebody`: bool, spelled in lowercase. The engine and the console read `havebody`; a node saved with `haveBody` opens in the console with the body toggle off. `bodyContentType`: `"json"|"xml"|"text"|"html"`; `body`: string/expression

### `dataAction`
CRUD on a Data Gateway collection (GraphQL under the hood). `projectKey` is re-pointed to the destination project on import.
- `actionType`: `"getData"|"insertData"|"updateData"|"deleteData"` (required)
- `collectionName`: string (required); `schemaName`: string; `projectShortKey`: string
- `filter`: `{ [field]: value }` (where conditions); `fieldMapping`: `{ [field]: value }`; `getFields`: string[]
- `rawQueryMode`: bool; `rawQuery`: raw GraphQL string (when `rawQueryMode`)
- `authenticationType`: `"blocksAuthentication"|"clientCredential"`; `clientId` only for the latter. Both behave as in `httpRequest` above.

### `sendMail`
Sends templated email via the Mail service. On import, `EmailTemplate` is namespaced per tenant.
- `template`: mail template id/name (required); `language`: e.g. `"en-US"`
- `to`: string/expression (required)
- `bodyDataContext`: `{ [k]: string }` (template variables)
- `attachments`: string[] (Storage file ids or expressions)

### `agent`
Invokes an AI Agent widget.
- `agentId` / `widgetId`: string (widget required)
- `input`: string/expression (required); `apiBaseUrl`: string

### `proxy`
Routes a request through the Proxy service (no upstream credential in the node).
- `slug`: string (required); `routeMethod`: HTTP method (required); `routePath`: route template with `{name}` segments
- `pathParams`: `{ [name]: expression }`; `haveQuery`: bool; `queryParams`: `{ [k]: expression }`; `havebody`: bool (lowercase, as in `httpRequest`); `body`: JSON/expression

### `function`
Calls a deployed Blocks function over HTTP, once per input item (current node `version` is `"v3"`; v1/v2 steps still run, as a POST by id). The project is always the `x-blocks-key`. The run's user token is sent when a signed-in user started the run; otherwise no token is sent, so a Restricted or Signed-in function fails there (`blocks logic function list` shows `canBeCalledOverHttp` / `needsSignedInCaller`). Each item's output is `{ status, headers, body }`. A non-2xx answer, a timeout or no answer fails the item, and a failed item fails the step. The step fails without calling anything when the project turned function steps off (`blocks logic function switches --workflow-step off`).
- `functionId`: string (required); find ids with `blocks logic function list`
- `route`: a declared route of the function as `"METHOD /path"` (e.g. `"GET /orders/:id"`); empty = call by id
- `method`: method of a call by id (default `"POST"`; a route brings its own)
- `pathParameters`: `{ [name]: expression }` for the route's `:name` parts (and `*`); `queryParameters`: `{ [k]: expression }`
- `headers`: extra headers; `x-blocks-key`, `Authorization` and other platform headers are refused
- `inputMode`: `"item"` (default: the input item as the JSON body), `"expression"` (sends `inputExpression`) or `"none"`; GET and HEAD never send a body
- `inputExpression`: JSON/expression, used only when `inputMode` is `"expression"`
- `timeoutSeconds`: how long to wait, 1–120 (default 60)

---

## Minimal example

A webhook that branches on a number and calls an external endpoint. The webhook is anonymous (`authType: "none"`), so the call carries no Blocks authentication; a `blocksAuthentication` node would fail here (see `httpRequest`).

```json
{
  "name": "Gate By Count",
  "settings": {},
  "nodes": [
    { "id": "n1", "name": "Hook", "category": "trigger", "type": "webhook", "version": "v1",
      "position": { "x": 0, "y": 0 },
      "parameters": { "httpMethod": "POST", "authType": "none", "path": "n1" },
      "settings": {}, "pinData": null },
    { "id": "n2", "name": "Check", "category": "logic", "type": "if", "version": "v1",
      "position": { "x": 260, "y": 0 },
      "parameters": { "conditionType": "all",
        "conditions": [ { "left": "{{$json.output.count}}", "operator": "less_than", "right": "10", "type": "number" } ] },
      "settings": {}, "pinData": null },
    { "id": "n3", "name": "Allow", "category": "action", "type": "httpRequest", "version": "v1",
      "position": { "x": 520, "y": -80 },
      "parameters": { "httpMethod": "POST", "url": "https://api.example.com/allow",
        "authenticationType": "", "havebody": false },
      "settings": {}, "pinData": null }
  ],
  "edges": [
    { "id": "xy-edge__n1-n2", "source": "n1", "target": "n2", "sourceHandle": "source", "targetHandle": "target" },
    { "id": "xy-edge__n2-n3", "source": "n2", "target": "n3", "sourceHandle": "if-true", "targetHandle": "target" }
  ]
}
```

Node ids here are illustrative; `blocks logic workflow import` assigns fresh ids and rewrites the edges to match, so you never have to make ids globally unique yourself — just keep them consistent within the file.
