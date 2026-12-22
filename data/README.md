# Data files

The JSON files in this directory feed the generated catalog and appendix slides (design §9, Part X) and the coverage lint.
`tools/extract.mjs` builds them mechanically from the docs mirror and the raw `claude --help` captures of Claude Code 2.1.354.
Agents then add the Japanese descriptions in batches (see [Japanese descriptions](#japanese-descriptions)).

## Files

| File                | Rows | Source                                                                                                         | One row per                                      |
| :------------------ | ---: | :------------------------------------------------------------------------------------------------------------- | :----------------------------------------------- |
| `settings.json`     |  265 | `docs/settings-reference.md`                                                                                   | `### \`key\`` heading                            |
| `env.json`          |  455 | `docs/env-vars.md`, table under `## Variables`                                                                 | table row                                        |
| `cli-flags.json`    |   86 | `docs/cli-reference.md`, `## CLI flags` table, merged with `raw/help/root.txt`                                 | flag (64 in both, 19 docs only, 3 help only)     |
| `cli-commands.json` |   71 | `docs/cli-reference.md`, `## CLI commands` table, merged with the `Commands:` blocks of every `raw/help/*.txt` | command (24 in both, 14 docs only, 33 help only) |
| `hook-events.json`  |   35 | `docs/hooks.md`, event table under `## Hook lifecycle`                                                         | event                                            |
| `tools.json`        |   60 | `docs/tools-reference.md`, `Tool / Description` table                                                          | tool                                             |
| `commands.json`     |  131 | `docs/commands.md`, `## All commands` table; `raw/headless/safe_nousersettings_stream.redacted.json`           | slash command (125 current + 6 removed)          |

Paths in the Source column are relative to the research root in `$CCDD_RESEARCH`.

## Shared fields

Every row has these fields:

| Field     | Meaning                                                                                                                                      |
| :-------- | :------------------------------------------------------------------------------------------------------------------------------------------- |
| `name`    | The identifier, verbatim (`advisorModel`, `ANTHROPIC_API_KEY`, `--print`, `claude mcp add`, `PreToolUse`, `Bash`, `/compact`)                |
| `desc_en` | The English description from the source, with markdown links reduced to their text and bold markers removed. Code spans keep their backticks |
| `desc_ja` | One Japanese sentence written from `desc_en`                                                                                                 |
| `status`  | `ga`, `preview`, `beta`, `experimental`, `deprecated`, or `removed` (see [Status](#status))                                                  |
| `anchor`  | Public docs URL, with a fragment where the docs give one                                                                                     |

## Per-file fields

- `settings.json`
  - `category`: the enclosing `## ` heading. It matches the index table's Topic column for every key.
  - `scope`: the short label from the `* **Scope**:` bullet, such as `Any file`, `Managed`, `User or managed`, `Global config`. `scope_note` holds the rest of the bullet, if any.
  - `type`, `default`: the `* **Type**:` and `* **Default**:` bullets, links reduced. A type that ends with `one of:` lists the values from its sub-bullets.
  - `summary_en`: the key's one-line description from the Settings index table.
  - `desc_en` is the first paragraph. When the section opens with a `> [!WARNING]` callout, the callout text comes first. When the paragraph ends with `:` and introduces a list, the list items follow it, separated by `;` (`idleCompaction`, `strictPluginOnlyCustomization.hooks`, `disableDesktopLocalSessions`).
  - The removed keys `taskOutputMaxChars` and `feedbackDrafts` have no Scope, Type, or Default bullets. Their `scope` comes from the index table; `type` and `default` are empty.
  - `anchor` uses the fragment from the index table link, for example `#attribution-commit`.
- `env.json`: `desc_en` is the Purpose cell. Every `anchor` is `env-vars#variables`, because the docs give no per-variable fragment.
- `cli-flags.json`
  - `aliases`: the other spellings, from the docs cell and the help line (`--print` has `-p`).
  - `args`: the argument placeholder, such as `<model>`.
  - `example`: the docs Example cell.
  - `in_docs`, `in_help`: whether the flag is in the docs table and in `claude --help`.
  - `help_desc`: the help text, joined onto one line.
  - A help-only flag (`--brief`, `--file`, `--help`) uses its help text as `desc_en`.
  - The docs `### System prompt flags` table repeats five flags and is not read.
- `cli-commands.json`
  - Fields are the same as `cli-flags.json`.
  - `name` stops at the first argument, so `claude attach <id|name>` becomes `claude attach` with `args: "<id|name>"`.
  - Invocation forms such as `claude -p "query"` keep the whole cell as `name`.
  - `in_docs` means "in the cli-reference `## CLI commands` table", not "documented". Help-only commands such as `claude mcp add` and `claude plugin install` are covered on other docs pages (`mcp`, `plugins/cli-reference`). Do not badge them `Undocumented` on that basis.
  - `in_help` is true when the command appears in the `Commands:` block of `claude --help` or of a nested capture such as `claude mcp --help`. The parent comes from each capture's `Usage:` line. `help` entries are skipped.
- `hook-events.json`
  - `can_block` comes from the "Can block?" column of the `### Exit code 2 behavior per event` table in `hooks.md`. An event that the table does not list falls back to its summary row.
- `tools.json`
  - `anchor` uses the tool's own section (`#bash-tool-behavior`) when the row links to one or a `## <Tool> tool` heading exists. Otherwise it is the page URL.
- `commands.json`
  - `aliases`: from "Alias:", "Aliases:", "Also available as", and "`/x` and `/y` are aliases" in the row, plus the three alias-only rows (`/cost`, `/stats` → `/usage`; `/review` → `/code-review`). There are 27 aliases in total.
  - Alias-only rows are folded into their targets and are not separate rows.
  - History such as `/bug`'s "were aliases of `/feedback`" is not folded.
  - `args`: the argument part of the command cell. The docs row `/design consent`, `/design revoke` becomes two rows.
  - `kind`: `bundled-skill` (26) when the Purpose cell starts with **Skill**, `bundled-workflow` (1, `/deep-research`) when it starts with **Workflow**, otherwise `builtin` (104). The **Skill**/**Workflow** marker is removed from `desc_en`.
  - `removed`: true for `/design consent`, `/design revoke`, `/design-login`, `/pr-comments`, `/ultraplan`, and `/vim`, whose rows open with "Removed".
  - `in_init`: whether the name is in the `slash_commands` array of the safe-mode `system/init` capture. `/design consent` matches `design-consent`. 51 rows match. The init names `__remote-workflow`, `workflow-launch-exec`, and `extra-usage` have no docs row.

## Status

`status` comes only from explicit markers in the entry's own description. Code spans are removed first, so an identifier such as `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS` never matches.

| Marker                                                                                  | Status         |
| :-------------------------------------------------------------------------------------- | :------------- |
| "research preview"                                                                      | `preview`      |
| "public beta" or "(beta)"                                                               | `beta`         |
| "Experimental" opening a sentence, "(experimental)", or "is/are experimental"           | `experimental` |
| "[DEPRECATED]", "(deprecated)", "Deprecated" opening a sentence, or "is/are deprecated" | `deprecated`   |
| A description that opens with "Removed"                                                 | `removed`      |
| none of the above                                                                       | `ga`           |

"The deprecated `X`" describes another key, so it does not count.
`tools/extract.mjs` prints every non-`ga` assignment and every near miss for review.

Current non-`ga` rows:

- settings: 5 `deprecated`, 4 `removed`, 1 `experimental`.
- env: 8 `removed`, 2 `deprecated`, 1 `experimental`, 1 `preview`, 1 `beta`.
- cli-flags: 2 `deprecated`, 1 `preview`, 1 `removed`.
- cli-commands: 1 `beta`.
- tools: 2 `removed`.
- commands: 6 `removed`, 1 `deprecated`.

`CLAUDE_CODE_PROPAGATE_TRACEPARENT` is `beta` only because its row ends with "See Traces (beta)".

`status-overrides.json` adds the feature-level labels of `docs/ledger.md` §2 to rows whose own text names no status.
`DataTable.astro` applies them when it renders a table.

## Japanese descriptions

- `data/ja/<data-name>.<nn>.json` holds one batch, `{"<name>": "<desc_ja>"}`, of at most about 70 rows.
- `node tools/apply-ja.mjs --check <batch>` validates a batch. `node tools/apply-ja.mjs` validates every batch and merges it into the data files.
- The rules:
  - one sentence ending in `。`;
  - 25–70 characters, not counting backtick marks;
  - the floor drops to 8 when `desc_en` is under 80 characters, so a short source is not padded;
  - every code span appears in the row's `name`, `aliases`, `desc_en`, or `summary_en`.
- Batches apply in file-name order, so a later batch overrides an earlier one. Three corrective batches exist:
  - `settings.05.json` fixes three settings (`enableArtifact`, `idleCompaction`, `terminalProgressBarEnabled`) whose first paragraph does not say what the key does. Those rows follow `summary_en`.
  - `env.07.json` and `commands.03.json` fix three rows whose wording went beyond `desc_en`.
- 46 rows have a `desc_ja` under 25 characters, all from short sources.
- Translators shortened long sources to their main point. They added no facts.
- Rerunning `tools/extract.mjs` keeps each `desc_ja` whose `desc_en` did not change. It drops and logs any `desc_ja` whose source changed.

## Regenerate and test

```sh
CCDD_RESEARCH=<research root> node tools/extract.mjs   # fails with a message when CCDD_RESEARCH is unset
node tools/apply-ja.mjs                                # re-apply the Japanese batches if needed
node --test tools/extract.test.mjs
```

`cli-flags.json` contains the docs example UUID `550e8400-e29b-41d4-a716-446655440000` (the `--session-id` example).
