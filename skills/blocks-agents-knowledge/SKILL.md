---
name: blocks-agents-knowledge
description: "Manage what SELISE Blocks AI agents know, with the blocks CLI: knowledge folders (`agents kb folders list/create/update/delete/agents`), the texts, web links and Q&A pairs in them (`agents kb add-text/add-link/add-qa/list/update/delete`), and retrieval checks (`agents kb test`). Use for 'teach the agent our refund policy', 'add this page to the knowledge base', 'the agent's answer is outdated', 'which agents use this folder', 'why can't it find this'. CLI-only. Not for the agent's prompt, model or attaching a folder (blocks-agents), or for app file storage (blocks-data-storage)."
---

When invoking a project-scoped `blocks` command, either use the resolved account's saved selection or pass `--project <tenantId>` for that one command without changing saved state.

# Blocks Agents Knowledge

Knowledge lives in **folders**; an agent searches the folders attached to it. **CLI-only, no SDK path.** **Prerequisite:** a selected project (`blocks use <tenantId>`). If login or project state is unknown, run the blocks-bootstrap skill first.

## Add knowledge

```bash
blocks agents kb folders list --json                      # reuse a fitting folder before creating one
blocks agents kb folders create --name Handbook --description "Product handbook" --visibility private --dry-run --json
blocks agents kb folders create --name Handbook --description "Product handbook" --visibility private --yes --json
# {"success": true, "data": {"folder_id": "<folderId>", ...}}

blocks agents kb add-text --folder <folderId> --text-file ./returns.md --yes --json
blocks agents kb add-link --folder <folderId> --link https://example.com --yes --json
blocks agents kb add-qa --folder <folderId> --question "Who runs support?" --answer "Ada's team." --yes --json
```

| Content | Command | Limits |
|---|---|---|
| A passage or a text file | `kb add-text` | 100 to 10000 characters. Split a longer text by topic, one item each. |
| A public web page | `kb add-link` | http(s) only. `--recursive` also follows its links; it can pull in a lot, so confirm first. |
| One fact people ask for | `kb add-qa` | One question and its answer. |
| A PDF or Word file | none | File upload is portal-only. Don't paste a converted file in without asking. |

Then attach the folder to the agent. `--folders` is the complete list, so include the ids already in `folder_ids`:

```bash
blocks agents get <agentId> --json
blocks agents configure <agentId> --folders <existingId>,<folderId> --yes --json
```

## Check that it can be found

An add command returns while the item is still processing. Two checks, in this order:

```bash
blocks agents kb list --folder <folderId> --json          # embad_status: "completed" (the field is spelled this way)
blocks agents kb test <agentId> --query "How long can I keep a book?" --json   # result[].documents[]: text, score
```

- `kb test` takes an **agent** id, not a folder id, and needs a folder attached to that agent.
- `kb test` needs no confirmation because it changes nothing, but it spends AI credits. So do adding and changing content.
- Nothing found? Lower the bar for this one test with `--score-threshold 0.1`. If that finds it, lower the agent's own value with `blocks agents configure <agentId> --score-threshold`.
- If `kb test` finds the text and the agent still ignores it, the content is fine. That is a prompt or model matter: the blocks-agents skill.

## Update and remove

```bash
blocks agents kb update <kbId> --type text --content-file ./returns.md --yes --json
blocks agents kb update <kbId> --type qa --question "Who runs support?" --content "Bo's team." --yes --json
blocks agents kb delete <kbId> --dry-run --json
```

- **Update the outdated item; don't add a second one.** With both in the folder, the agent can find either.
- New content replaces the old completely, and is processed again.
- `--type` is the item's own `kb_type`. For `qa`, `--content` is the answer and `--question` must be sent with it.
- Deleting an item or a folder cannot be undone. Confirm with the user first.
- **A folder in use can't be deleted** (`Folder is attached to 1 agent(s); detach it first`). `blocks agents kb folders agents <folderId> --json` names the agents. Detaching changes what those agents know, so ask before doing it.

## Gotchas

- `add-link` and `kb update` return no `kb_id`. Find the item with `kb list`.
- The folder list can include folders the project did not create, such as `SELISE Blocks Catalog`. Match by id and leave the others alone.
- Folder rows use `_id` and `Name`; item rows use `id` and `kb_type`.
- Knowledge may be quoted in answers to anyone who can use the agent. Don't add secrets or personal data.
- **Not verified live:** `--recursive`, and updating a `qa` or `link` item.

## Example trigger prompts

- "Teach the support agent our return policy." → find or create the folder, `add-text`, attach, `kb test`.
- "The opening hours changed." → `kb list --search`, then `kb update`.
- "Which agents use this folder?" → `kb folders agents`.
