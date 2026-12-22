# Claude Code Deep Dive

[日本語](README.ja.md)

A reference site on every feature of Claude Code: commands, settings, extension points, multi-agent features, platforms, enterprise operation, and experimental options.
Each fact comes from the official documentation, the changelog, or a run of the installed binary.

The site is published at <https://seijikohara.github.io/claude-code-deep-dive/>.

## Editions

| Edition  | Status                                                                                             |
| -------- | -------------------------------------------------------------------------------------------------- |
| Japanese | Complete, fact-reviewed                                                                            |
| English  | In preparation. The site already routes English as the primary language and Japanese under `/ja/`. |

## What the reference covers

- Introduction
- Practice guide: recommended ways to work, from the official docs and Anthropic's publications
- Fundamentals: the agent loop, models and effort, fast mode, Advisor, context management, sessions, checkpoints, memory
- Operation: every slash command, keyboard input, keybindings, status line, output styles, display
- Settings and safety: settings files, keys, environment variables, built-in tools, permissions, permission modes, auto mode, sandboxing, diagnostics
- Extensions: hooks, skills, MCP, plugins and marketplaces, mods, channels, artifacts
- Parallel work: subagents, agent view, agent teams, cross-session messaging, dynamic workflows, worktrees, scheduled tasks
- Automation: headless mode, the Agent SDK, CI/CD, code review, Claude Ship
- Platforms: Desktop, web and cloud sessions, Remote Control, IDEs, Chrome, Slack, Claude Tag, Projects
- Enterprise: installation, authentication, managed settings, cloud providers, gateways, monitoring and costs
- Summary: status board, timeline, recent releases, renames and removals, docs-versus-binary conflicts
- Complete appendices: every settings key, environment variable, CLI flag and subcommand, hook event, and built-in tool

## How the reference is checked

- Every section names its sources: docs pages with anchors, changelog versions, and `実機確認 2.1.354` (verified on 2.1.354) where a fact was observed on the binary.
- Features that are not generally available carry a status label: Beta, Preview, Experimental, Undocumented, Deprecated, or Removed.
- Where the docs, the changelog, and the binary disagree, the page shows both readings.
- The practice guide also cites the Claude developer docs and Anthropic's own publications (the Anthropic Engineering blog, the claude.dev blog by Anthropic's developers, and the anthropics GitHub repositories). From those publications it keeps only recommendations that the official docs support.
- An independent reviewer checked every chapter against the sources.
- `tools/lint.mjs --site dist` checks the built site: identifiers against the research corpus, private data, coverage of the appendix tables, a source line per section, and internal links.

## Development

Built with [Astro](https://astro.build/) and [Starlight](https://starlight.astro.build/).

Requirements: Node.js 26 (see `.nvmrc`) and pnpm 12 (see `packageManager` in `package.json`).

```sh
pnpm install
pnpm dev          # local site at http://localhost:4321/claude-code-deep-dive/
pnpm build        # static site in dist/
pnpm check        # format, lint, type check, and unit tests
```

Site checks:

```sh
pnpm build && pnpm lint:site    # privacy, appendix coverage, sources, internal links
CCDD_RESEARCH=/path/to/research node tools/lint.mjs --site dist   # also checks identifiers
```

The identifier check (`--only=ids`) and data extraction (`tools/extract.mjs`) need a local research corpus (`CCDD_RESEARCH`) that mirrors the official docs. The corpus is not committed.

## Repository layout

| Path                             | Contents                                                                                                                                                                 |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `src/content/docs/`              | Starlight pages: the English home at the root, and the Japanese edition under `ja/`: one directory per part, an overview page (`index.mdx`) and one MDX file per chapter |
| `src/components/DataTable.astro` | Renders the generated tables (appendix, command catalog) from `data/`                                                                                                    |
| `src/version.mjs`                | The Claude Code release the reference covers; pages and the site config read it from here                                                                                |
| `src/styles/site.css`            | Site theme on top of Starlight                                                                                                                                           |
| `data/`                          | Appendix tables (names, Japanese summaries, statuses, docs anchors)                                                                                                      |
| `tools/`                         | Site lint, and the data extraction and translation tools                                                                                                                 |
| `docs/`                          | Authoring and review guides, the shared fact ledger, and the original design and plan                                                                                    |

## Deployment

`.github/workflows/deploy.yml` builds the site with Astro and deploys it to GitHub Pages.
Deployment stays off until the repository variable `DEPLOY_PAGES` is set to `true`.

## License

The repository uses two licenses:

- Source code (components, scripts, configuration): [MIT License](LICENSE)
- Written content (reference pages, appendix data, documents): [CC BY 4.0](LICENSE-content). The content summarizes, translates, and quotes parts of Anthropic's public Claude Code documentation; that material remains subject to Anthropic's terms.

## Disclaimer

This is an unofficial reference. It is not affiliated with or endorsed by Anthropic.
