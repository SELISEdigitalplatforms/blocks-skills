# Step 3 — Import the rules into AGENTS.md, and point the other instruction files at it

Part of the [BOOTSTRAP.md](../BOOTSTRAP.md) runbook. Previous: [Step 2](step-2-manifest.md). Next: [Step 4](step-4-skills.md).

Import **only** the distributable region — never the whole file. Everything outside those markers is source-repo-only: skill-authoring conventions, notes about where skill sources live, statements about a particular checkout. None of it is true in a consumer repo, and some of it goes stale the moment it is copied.

```bash
awk '/blocks-skills:distributable:start/{f=1;next} /blocks-skills:distributable:end/{f=0} f' \
  "$RULES/AGENTS.md" > "$TMP/region-new.md"
```

The imported region says skills are vendored files but not *where* this repo put them, so the block gets a **scoping header** in front of it. The header mentions pointer stubs only when [Step 5](step-5-stubs.md) writes some, so it has two variants, chosen by `skill-fronts.txt` from [Step 0](step-0-ask.md):

```bash
if grep -q . "$TMP/skill-fronts.txt"; then
  cat > "$TMP/agents-header.md" <<'HEADER'
## SELISE Blocks

These rules govern Blocks work in this repo. Skills are vendored at `.agents/skills/<name>/SKILL.md`;
an agent that does not read that directory finds the same set through a pointer stub in its own skills
directory. Read the `.agents` copy directly; there is no CLI command that serves a skill. Re-vendor
with BOOTSTRAP.md. Add project rules below the `blocks-skills:end` marker; the block is maintained
by BOOTSTRAP.md.
HEADER
else
  cat > "$TMP/agents-header.md" <<'HEADER'
## SELISE Blocks

These rules govern Blocks work in this repo. Skills are vendored at `.agents/skills/<name>/SKILL.md`.
Read them there; there is no CLI command that serves a skill. Re-vendor with BOOTSTRAP.md. Add project
rules below the `blocks-skills:end` marker; the block is maintained by BOOTSTRAP.md.
HEADER
fi
```

The `HEADER` terminators must stay at the start of their lines. The header is regenerated on every run and never merged: older installs carry older wordings of it, so merging it would conflict on every update. Edits a project made to the header paragraph itself are not kept. Only a full run picks the variant again, so adding the first stub front or dropping the last one with [front-doors.md](front-doors.md) leaves the header's stub sentence out of date until the next update.

Imported content always lives between markers:

```
<!-- blocks-skills:start -->
...header, one blank line, imported region...
<!-- blocks-skills:end -->
```

For `AGENTS.md`:

| Target state | Action |
|---|---|
| File absent | Create it containing the marker block, with `$TMP/region-new.md` as the region. |
| File exists, markers present | Run the [block guard](#block-guard--before-replacing-an-existing-block) below. Then replace **only** what is between the markers, with the region the guard settled on. Leave the rest byte-for-byte alone. |
| File exists, no markers | **Never overwrite.** Append the marker block at the end, with `$TMP/region-new.md` as the region, then tell the user what was appended and where. If the existing file's instructions contradict the imported ones, surface the conflict — do not resolve it silently. |

The marker block is always the header, one blank line, then the region. To replace an existing block, match the **whole** marker comments, never a bare `blocks-skills:end`: the header names that text, so a range ending on the substring stops inside the header and leaves the old region and a second end marker behind.

```bash
REGION="$TMP/region-new.md"   # or "$TMP/region-final.md" after the block guard
{ cat "$TMP/agents-header.md"; echo; cat "$REGION"; } > "$TMP/agents-block.md"

# existing markers only: swap what is between them, keep every other line as it is
awk -v blk="$TMP/agents-block.md" '
  /<!-- blocks-skills:start -->/ { print; while ((getline l < blk) > 0) print l; skip=1; next }
  /<!-- blocks-skills:end -->/   { skip=0 }
  !skip' AGENTS.md > "$TMP/AGENTS.md.new" && mv "$TMP/AGENTS.md.new" AGENTS.md
```

## Block guard — before replacing an existing block

Projects add their own rows to the routing table, and their own rules, inside the block. A plain replacement drops them and still reports success. So before replacing, rebuild the region the stamped commit installed (the **base**), compare the current region with it, and three-way merge.

Only the region is compared and merged, never the header. The current region is the block with the header stripped: the `## SELISE Blocks` heading, its paragraph, and the blank lines around them. Carriage returns are dropped first, so a checkout with CRLF line endings compares like any other. A block that does not start with that heading can't be split safely and is treated as having no base. The base is the stamped commit's `AGENTS.md`, cut with the same `awk` as above. A stamp written before skills moved out of `blocks-cli` has `rules_commit=` for this; its rules always came from `blocks-skills`, so read that commit there, never from `skills_repo`. [Step 4](step-4-skills.md)'s guard clones the stamped commit later, so this step makes its own clone:

```bash
STAMP_FILE=.agents/skills/.blocks-skills-source
rm -f "$TMP/region-final.md"
tr -d '\r' < AGENTS.md | awk '/<!-- blocks-skills:end -->/{f=0} f; /<!-- blocks-skills:start -->/{f=1}' \
  > "$TMP/block-current.md"
awk '
  s==0 && /^$/                 { next }         # blank lines before the header
  s==0 && /^## SELISE Blocks$/ { s=1; next }    # the header heading
  s==0                         { s=3 }          # no header: everything is region
  s==1 && /^$/                 { next }
  s==1 && !/^<!--/             { s=2; next }    # first line of the header paragraph
  s==2 && /^$/                 { s=4; next }    # paragraph ended
  s==2 && !/^<!--/             { next }
  s==4 && /^$/                 { next }
  s!=3                         { s=3 }          # first line of the region
  { print }' "$TMP/block-current.md" > "$TMP/region-current.md"

: > "$TMP/region-base.md"
if [ -f "$STAMP_FILE" ]; then
  if grep -q '^rules_commit=' "$STAMP_FILE"; then        # stamped before the move
    BASE_REPO=https://github.com/SELISEdigitalplatforms/blocks-skills.git
    BASE_COMMIT=$(sed -n 's/^rules_commit=//p' "$STAMP_FILE")
  else
    BASE_REPO=$(sed -n 's/^repo=//p' "$STAMP_FILE");  BASE_COMMIT=$(sed -n 's/^commit=//p' "$STAMP_FILE")
  fi
  rm -rf "$TMP/stamped-rules"
  git clone --quiet --filter=blob:none --no-checkout "$BASE_REPO" "$TMP/stamped-rules" \
    && git -C "$TMP/stamped-rules" show "$BASE_COMMIT:AGENTS.md" > "$TMP/stamped-AGENTS.md" \
    && awk '/blocks-skills:distributable:start/{f=1;next} /blocks-skills:distributable:end/{f=0} f' \
         "$TMP/stamped-AGENTS.md" > "$TMP/region-base.md"
fi

if cmp -s "$TMP/region-current.md" "$TMP/region-new.md"; then
  echo "BLOCK: unchanged"; cp "$TMP/region-new.md" "$TMP/region-final.md"
elif [ ! -s "$TMP/region-base.md" ]; then
  echo "BLOCK: no base"
elif [ "$(awk 'NF { print; exit }' "$TMP/block-current.md")" != "## SELISE Blocks" ]; then
  echo "BLOCK: no base (the block does not start with the header)"
elif cmp -s "$TMP/region-current.md" "$TMP/region-base.md"; then
  echo "BLOCK: no local changes"; cp "$TMP/region-new.md" "$TMP/region-final.md"
else
  echo "BLOCK: local changes since the stamped commit:"
  { diff -u --label stamped --label current "$TMP/region-base.md" "$TMP/region-current.md" || :; } \
    | tee "$TMP/region-local.diff"
  cp "$TMP/region-current.md" "$TMP/region-merged.md"
  rc=0
  git merge-file -L current -L stamped -L new \
    "$TMP/region-merged.md" "$TMP/region-base.md" "$TMP/region-new.md" || rc=$?
  if [ "$rc" -eq 0 ]; then echo "BLOCK: merged"; cp "$TMP/region-merged.md" "$TMP/region-final.md"
  elif [ "$rc" -lt 128 ]; then echo "BLOCK: conflict ($rc hunks)"
  else echo "BLOCK: no base (git merge-file failed)"; fi
fi
```

Act on the last `BLOCK:` line:

| Result | Action |
|---|---|
| `unchanged`, `no local changes` | Nothing local to lose. Replace the block, with `$TMP/region-final.md` as the region. |
| `merged` | Replace the block, with `$TMP/region-final.md` as the region. List every local hunk from `$TMP/region-local.diff` in the [Step 8](step-8-report.md) report, so the user sees which of their additions were carried over. |
| `conflict` | **Stop. Do not write `AGENTS.md`.** Show each conflicting hunk from `$TMP/region-merged.md` (from `<<<<<<< current` to `>>>>>>> new`) and ask whether to keep it, move it below the `<!-- blocks-skills:end -->` marker, or drop it. Once every hunk has an answer, save the resolved region (no conflict markers left) as `$TMP/region-final.md` and replace the block with it. |
| `no base` | There is no stamp, or the stamped commit or its `AGENTS.md` can't be read, so local edits can't be told apart from an older upstream. Treat it as a difference that can't be merged: **list the whole current region (`$TMP/region-current.md`) and ask** before replacing it. Never replace it silently. Save the region the user settles on as `$TMP/region-final.md`, then replace the block with it. |

## Pointer files are generated, not copied

For each file in `instruction-fronts.txt` — `CLAUDE.md`, `GEMINI.md`, `QWEN.md`, `IFLOW.md`, whichever apply — write this block, **not** a copy of anything from the source repo. This repo's own `CLAUDE.md` says the file is "a pointer and nothing more" and forbids guidance that isn't in `AGENTS.md`; true here, false in a target that has its own instructions, and it would contradict whatever is already in the file.

```markdown
## SELISE Blocks

For Blocks work in this repo, read [AGENTS.md](./AGENTS.md) and follow the Blocks section there.

This block scopes Blocks rules only; it says nothing about the rest of this file. Keep Blocks
guidance in `AGENTS.md` rather than duplicating it here — a second copy will drift.
```

The same three-state table applies to each: create the file around this block, replace it between existing markers, or append it and report. It never claims authority over the target's other instructions. An empty `instruction-fronts.txt` means no pointer file is written at all.
