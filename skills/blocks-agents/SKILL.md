---
name: blocks-agents
description: "Build, set up, test and publish AI agents of a SELISE Blocks project with the blocks CLI: `agents create/update/configure/publish/ask`, `agents soul`, `agents models list`, `agents guardrails list`, plus disable, archive, delete and restore. Use for 'create a support agent', 'change the agent's prompt or model', 'attach a knowledge folder or tool', 'make it sound friendlier', 'ask the agent a question', 'why does the agent ignore its documents'. Not for what is inside the knowledge folders (blocks-agents-knowledge), an agent step in a workflow (blocks-workflow), or chat inside an app: there is no SDK path."
---

When invoking a project-scoped `blocks` command, either use the resolved account's saved selection or pass `--project <tenantId>` for that one command without changing saved state.

# Blocks Agents

An agent is a saved configuration: a model, a prompt, a soul, and what it may use (knowledge folders, tools, skills, subagents). This skill sets that up and tries it from the terminal.

**CLI-only.** `@seliseblocks/client` has no agents namespace, so if the user wants a chat inside their app, say that the CLI and SDK don't cover it; the portal's chat widget is the supported way. **Prerequisite:** a selected project (`blocks use <tenantId>`). If login or project state is unknown, run the blocks-bootstrap skill first.

## Build one

```bash
blocks agents create --name "Support" --description "Answers product questions" --visibility private --dry-run --json
blocks agents create --name "Support" --description "Answers product questions" --visibility private --yes --json
# {"is_success": true, "item_id": "<agentId>", ...}

blocks agents models list --json                  # rows: id, model_name, provider, model_type
blocks agents configure <agentId> --model <modelId> --prompt-file ./prompt.md --folders <folderId> --dry-run --json
blocks agents configure <agentId> --model <modelId> --prompt-file ./prompt.md --folders <folderId> --yes --json
blocks agents soul set <agentId> --content-file ./soul.md --yes --json

blocks agents ask <agentId> "How long do I have to return an item?" --temporary --yes --json
blocks agents publish <agentId> --yes --json
```

Show the user each `--dry-run` result before the matching `--yes`. A new agent starts on a platform default model with a one-line generic prompt, so it is not useful until it is configured.

## What goes where

| The user wants to change | Command |
|---|---|
| Name, description, tags, who can see it | `blocks agents update <id>` |
| What it does and the rules it follows | `blocks agents configure <id> --prompt-file` |
| Who it is, its tone and values | `blocks agents soul set <id>` / `blocks agents soul clear <id>` |
| Model, temperature, answer length | `blocks agents configure <id> --model / --temperature / --max-tokens` |
| Which documents it knows | `blocks agents configure <id> --folders` |
| Tools, agent skills, subagents | `blocks agents configure <id> --tools / --skills / --subagents` |
| How much it retrieves | `blocks agents configure <id> --top-k / --score-threshold` |

## Editing without losing anything

- **Left out means kept** in `update` and `configure`. Changing only the temperature keeps the prompt.
- **A list flag is the complete list.** To add a folder, read `folder_ids` with `blocks agents get <id> --json` and pass the old ids plus the new one. `none` empties a list.
- **`--prompt` and the soul are replaced whole.** Read the current text first (`agents get`, `agents soul get`), edit it, and send all of it.
- **`--model` resets temperature and max tokens** to that model's defaults. Pass them in the same command to keep them.
- **A soul conflict (409) means somebody else saved it** after you read it. Read it again and merge; don't just retry.

## Asking

```bash
blocks agents ask <agentId> "First question" --yes --json
# {"assistantMessageId": "...", "content": "...", "conversationId": "...", "finishReason": "completed"}
blocks agents ask --conversation-id <conversationId> "Follow-up" --yes --json
```

- **It costs AI credits and the agent may really use its tools** (send, write, call). Tell the user before asking an agent that has tools attached.
- It runs the saved configuration. Publishing is not needed to test a change.
- Use `--temporary` for tests. Other conversations stay in the project, and the CLI cannot delete them.
- Any `finishReason` except `completed` is not an answer. `approval_pending` and `auth_pending` wait for a person in the portal (not verified live).
- After `agent_answer_incomplete`, don't send the question again blindly: the first turn may still be running.
- An exhausted credit balance or plan limit is for the user to resolve. Don't retry.

## The agent ignores its documents

1. `blocks agents get <id> --json`: is the folder in `folder_ids`, and is `enable_rag` true?
2. `blocks agents kb test <id> --query "<the question>" --json`: does retrieval find the text?
   - **It doesn't:** the content is missing, still processing, or scored below the threshold. That is the blocks-agents-knowledge skill.
   - **It does:** the model chose not to search. Say in the prompt when to use the knowledge base ("For any question about lending, search the knowledge base first"), or pick a stronger model. Seen live: a small model answered "how many days can I keep a library book?" from general knowledge, and answered correctly once the question named the library.

## Turning off and removing

| Command | Effect |
|---|---|
| `blocks agents disable <id>` / `blocks agents enable <id>` | A flag only. **A disabled agent still answers `agents ask`**, so don't promise that disabling stops it. |
| `blocks agents archive <id>` / `blocks agents unarchive <id>` | Sets the archived flag, independent of disabled. `agents list --archived` finds archived ones. |
| `blocks agents delete <id>` | For every user. `blocks agents restore <id>` brings it back within 10 minutes; after that it is gone. Confirm with the user first. |

`agents list` also shows the platform's ready-made agents next to the project's own. Match by id, and never change one the user did not name.

## Not verified live

These flags exist and their requests are tested, but they were not run against a real project: `--tools`, `--skills`, `--subagents`, `--response-type json` with `--response-schema-file`, guardrails through `--file`, `--generate-avatar`, and a project's own (non-Blocks) models. After using one, check the result with `blocks agents get <id> --json`.

## Portal only

Creating tools and MCP servers, creating agent skills, adding custom model keys, the chat widget, channels and schedules. The CLI can attach existing tools and skills by id but cannot list them; read the ids from an agent that already uses them, or ask the user. Don't work around a gap with raw HTTP.

## Example trigger prompts

- "Make an agent that answers questions about our handbook." → blocks-agents-knowledge for the folder, then `create` and `configure --folders`.
- "Switch the support agent to a cheaper model." → `models list`, then `configure --model`.
- "Make it sound less formal." → `soul get`, edit, `soul set`.
- "Try asking it about refunds." → `ask --temporary`.
