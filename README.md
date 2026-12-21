# ossian-stack

Ossian's personal agent skills, packaged as one plugin for Claude Code, Codex, and Cursor.

![skills](https://img.shields.io/badge/skills-73-blue)
![license](https://img.shields.io/badge/license-MIT-green)
![runtimes](https://img.shields.io/badge/runtimes-Claude%20Code%20%C2%B7%20Codex%20%C2%B7%20Cursor-8957e5)

[![Map of the plugin: one entry point, lanes per outcome, platform tiles, side doors](docs/plugin-map/map.png)](https://htmlpreview.github.io/?https://github.com/ossianhempel/ossian-stack/blob/main/docs/plugin-map/index.html)

Interactive version: [`docs/plugin-map/index.html`](docs/plugin-map/index.html)
(open the file locally, or use the link on the image). Generated — see
[`docs/plugin-map/README.md`](docs/plugin-map/README.md).

## Install

If a user gives an agent this repository URL and says “install the plugin” or
“install the skills”, detect the current harness and follow this routing. Prefer
the native plugin path whenever the harness supports one. Do not silently install
only the `skills/` directory when a native plugin path is available.

**Claude Code** — register the GitHub marketplace, then install the plugin:

```
/plugin marketplace add ossianhempel/ossian-stack
/plugin install ossian-stack@ossian-stack
```

**Codex** — register the Git marketplace, then install the named plugin:

```
codex plugin marketplace add ossianhempel/ossian-stack
codex plugin add ossian-stack@ossian-stack
```

**Cursor** — register this repository as a native Git marketplace:

```
cursor-agent plugin marketplace add https://github.com/ossianhempel/ossian-stack
```

Then open Cursor's `/plugin` Marketplace UI (or Customize → Plugins), choose
`ossian-stack`, and install it at **User** scope. The current Cursor CLI can add and
refresh the marketplace, but does not provide a non-interactive plugin-install
subcommand:

```
cursor-agent plugin marketplace update ossian-stack
```

Do not substitute `/add-plugin https://github.com/ossianhempel/ossian-stack` for the
marketplace flow: direct GitHub imports are pinned. Cursor's public Marketplace and
Team Marketplaces are separate distribution channels.

**GitHub Copilot** (CLI, app, VS Code) — register the GitHub marketplace, install
the plugin, and turn on auto-update (the default posture; Copilot re-reads the
`.claude-plugin/` manifests natively, but only first-party marketplaces
auto-update unless the marketplace is opted in this way):

```
copilot plugin marketplace add ossianhempel/ossian-stack
copilot plugin install ossian-stack@ossian-stack
```

The opt-in is `"autoUpdate": true` on the `ossian-stack` entry under
`extraKnownMarketplaces` in `~/.copilot/settings.json`. It is honored from user
settings only (repository-level `autoUpdate` is accepted and ignored).

**Per-repo declarative install.** A repository can also enable the plugin
without any install command: commit a `.github/copilot/settings.json` declaring
the marketplace and enabling the plugin —

```json
{
  "extraKnownMarketplaces": {
    "ossian-stack": {
      "source": { "source": "github", "repo": "ossianhempel/ossian-stack" }
    }
  },
  "enabledPlugins": { "ossian-stack@ossian-stack": true }
}
```

This is the only way the Copilot **cloud agent** picks up a plugin (it cannot
run install commands; it reads the repo's declarative config). Copilot CLI
honors the same file as an alternative to `copilot plugin install`.

**Antigravity** (CLI, IDE) — install the plugin natively with `agy`:

```
agy plugin install https://github.com/ossianhempel/ossian-stack
```

Antigravity clones the repository into its global plugin store (`~/.gemini/config/plugins/ossian-stack`),
registers it in `~/.gemini/config/import_manifest.json`, and enables it in `~/.gemini/config/config.json`.
Re-running the command refreshes the clone from GitHub.

For OpenCode, Gemini CLI, and Windsurf, there is no native plugin
manifest in this repository (OpenCode's npm "plugins" are JS hook modules and
cannot ship a skills tree). Install the public `skills/` tree with the shared
skills installer, targeting the current harness and global scope:

```
npx skills add https://github.com/ossianhempel/ossian-stack \
  --global --agent <current-harness> --skill '*' --yes
```

Use `npx skills update` for later skill refreshes — this tier has no auto-update,
so re-run it after pulling notable changes. Do not install `.agents/skills/`;
that directory is checkout-local maintenance content. If the shared installer
does not know the current harness, follow that harness's documented global skill
root and install only the directories under `skills/`.

For local Cursor testing, copy the repository to
`~/.cursor/plugins/local/ossian-stack`, reload Cursor, and open Customize → Plugins.
Local copies are development installs and do not update from GitHub.

Claude Code and Codex address skills as `ossian-stack:<name>` — or you can just
describe the task in plain language. Cursor exposes the same skills by their
individual names and trigger descriptions.

**Authoring machine.** Register the GitHub repo here too, rather than the local
clone — a local-directory marketplace is what disables automatic updates. The
trade is that pushing is what publishes: an unpushed edit reaches no runtime.

## Use Ossian Mode

Agents load **ossian-mode** on their own when they build a spec or a multi-step agreed
change. You can also name it to apply the working standards and select the
relevant workflow. For example: “Use ossian-mode to fix this regression; leave
the changes local.” It carries your scope and permissions
through diagnosis, implementation, and verification, loading only relevant skills.

**setup-ossian-stack** configures the installation and project. Ossian Mode
handles the current request without creating tasks automatically. Direct skill
calls remain valid, and downstream explicit-invocation and action permissions
still apply.

For a quick return to a thread, use **up-to-speed**: "Catch me up on everything
since my last message, and give me the context and your recommendation for
anything that needs my decision." It checks current state and separates your
decisions from remaining agent work.

## Main flow

For a new feature or change that starts as an idea, run these in order. Each step
leaves something on disk the next one reads; there are no tickets.

| Step | Skill | Leaves behind |
| --- | --- | --- |
| 1. Grill the plan | **grill-with-docs** | ADRs, GLOSSARY.md terms, and a spec with behavior checks and a build order |
| 2. Settle interfaces | **architect**, when the change crosses module boundaries | agreed caller usage and types |
| 3. Build | **ossian-mode** with the spec: each unit of the build order, its uncovered behavior checks written as tests first where a test can prove them | working code, proven on the real surface |
| 4. Review | **autoreview**, plus **blast-radius** when safety depends on code outside the diff | review findings, fixed |
| 5. Ship | **commit-push-pr**, then **babysit-pr** for a PR | a commit on main, or a merge-ready PR |
| 6. Look back | **retro** | proposed fixes to the repo and its instructions |

Skip a step only when its output already exists: an agreed scope skips step 1, a
change inside one module skips step 2.

## Philosophy

One repo, one install, every runtime. These skills previously lived in a private
repo that fanned them out to each runtime's skill directory by symlink — a
`sync-agent-scripts.sh` that had to be re-run on every machine after every edit.
The plugin model replaces that: the runtime owns install, update, versioning, and
removal, and `skills/` here is the single source of truth.

Skills are collected, not invented. Roughly half are vendored from other people's
repos, and `skills/sources.json` records where each one came from and which
upstream commit it is pinned to — so a borrowed skill can be traced, diffed, and
refreshed instead of quietly rotting.

## Skills at a glance

73 skills, grouped by what they are for.

| Group | Covers | Skills |
| --- | --- | --- |
| **Ship an app** | App Store Connect, Google Play, releases, store metadata, legal | `app-store-optimization` · `asc` · `gplay-cli` · `ios-marketing-capture` · `release-ios-app` · `privacy-policy` |
| **Design & frontend** | Accessibility, UI craft and motion, decks, onboarding, throwaway prototypes | `better-accessibility` · `emil-design-eng` · `grill-design` · `frontend-slides` · `onboarding-flow` · `prototype` · `visual-parity` |
| **Words** | Marketing copy, editorial audit, headlines and hooks, research, content repurposing, plain-statement and slop pass | `copywriter` · `online-writing` · `content-repurposing` · `unslop` |
| **Backend & infra** | Convex, Clerk, RevenueCat, secrets, Post Queue, infrastructure operations, explicitly invoked Actions audits | `convex-cli` · `clerk-cli` · `revenuecat-api` · `one-password` · `post-queue-cli` · `optimise-github-actions` |
| **Agent workflow** | Review, routing, large-effort planning, simplification, refactoring, debugging, verification, guardrail capture, session retrospectives, direct trunk delivery or PR creation with merge-ready follow-through, targeted post-merge cleanup, explicit repository-wide git hygiene, install and skill maintenance | `architect` · `codebase-design` · `autoreview` · `babysit-pr` · `blast-radius` · `commit-push-pr` · `learn-from-miss` · `retro` · `setup-ossian-stack` · `diagnosing-bugs` · `domain-modeling` · `performance` · `hillclimb` · `create-verification-skill` · `maintain-verification-skill` · `create-formal-verification-skill` · `maintain-formal-verification-skill` · `git-cleanup` · `grill-me` · `grill-with-docs` · `grilling` · `in-your-words` · `your-call` · `handoff` · `up-to-speed` · `ossian-mode` · `refactoring` · `resolve-pr-feedback` · `simplify-code` · `bro` · `skill-creator` · `skill-cleaner` · `writing-for-agents` |
| **Principles** | Working principles — verification, behavior-based testing, design exploration, debugging posture, domain modeling | `principle-exhaust-the-design-space` · `principle-fix-root-causes` · `principle-model-the-domain` · `principle-prove-it-works` · `principle-redesign-from-first-principles` · `principle-sequence-verifiable-units` · `principle-subtract-before-you-add` · `principle-test-behavior-not-implementation` |
| **Understand code** | Codebase walkthroughs, design rationale, explaining a change, visual sketches | `how` · `why` · `teach` · `show-me` |
| **Personal tooling** | Notes, tasks, Socratic lessons that create TopOfClass flashcards, and X/Twitter reads and authorized actions | `obsidian` · `things` · `agentic-todo-cli` · `socratic-tutor-with-cards` · `bird` |

Each skill's own `SKILL.md` frontmatter carries its full description and trigger
conditions — that is the one place a description is maintained.

## Repo layout

| Path | What |
| --- | --- |
| `skills/` | **The plugin.** One directory per skill, `SKILL.md` entry point |
| `skills/sources.json` | Upstream origin, pinned rev, and refresh command for every skill |
| `hooks/` | `hooks.json` + scripts; Claude Code, Codex, and Cursor read this format |
| `commands/` | Slash commands (currently empty) |
| `.claude-plugin/plugin.json` | Claude Code plugin manifest |
| `.claude-plugin/marketplace.json` | Marketplace manifest (this repo hosts itself) |
| `.codex-plugin/plugin.json` | Codex plugin manifest, same `skills/` tree |
| `.cursor-plugin/plugin.json` | Cursor plugin manifest, same `skills/` tree |
| `.cursor-plugin/marketplace.json` | Cursor Git marketplace catalog |
| `.gemini-plugin/plugin.json` | Antigravity plugin manifest, same `skills/` tree |
| `plugin.json` | Symlink to `.gemini-plugin/plugin.json` (Antigravity discovery) |
| `.agents/skills/` | Internal skills — loaded only in this checkout, never shipped |
| `.claude/skills` | Symlink to `.agents/skills` so Claude Code sees the same tier |
| `scripts/` | Repo-local dev tooling, not plugin surface |
| `docs/` | Repo docs — run `bun run docs:list` |
| `AGENTS.md` | Agent instructions for this repo (`CLAUDE.md` symlinks to it) |

## Working on it

```bash
bun run check            # validate + plugin:validate
bun run validate         # manifest/skill/sources/README consistency
bun run plugin:validate  # Claude's own schema check (needs `claude` on PATH)
bun run check:upstream   # which vendored skills have moved upstream
bun run docs:list        # index docs/
```

Bun is a dev-time task runner only — the plugin itself ships no code that needs it.

The edit → publish loop, and why an edit is not live until the marketplace is
refreshed, is in [`docs/plugin-workflow.md`](docs/plugin-workflow.md).

## Conventions

- Skills go in `skills/<name>/` with a `SKILL.md`. Kebab-case names, frontmatter
  `name` matching the directory.
- Every skill also ships `agents/openai.yaml` with `interface.display_name` and
  `interface.short_description` (25–64 chars) — Codex/ChatGPT UI metadata, ignored
  by the other runtimes. Preserve its `policy:`/`dependencies:` blocks on edit.
- Every skill needs a `skills/sources.json` entry; vendored ones also get a
  `README.md` carrying the refresh one-liner.
- The native manifests intentionally omit `version`; the git commit is the release
  identifier, and Cursor treats its manifest version as optional.
- Skills are self-contained: never reference a file outside the skill's own directory.
- Skills that only make sense while working *on this repo* go in `.agents/skills/`,
  not `skills/`. They ship with nothing and need no `sources.json` entry.
  `.claude/skills` symlinks there, so one copy serves Claude Code, Codex, and Cursor.
- Never edit the installed copy under `~/.claude/plugins/cache/` — it is overwritten
  on every update.

## Limitations

- **Native plugin hosts.** Claude Code, Codex, Cursor, Copilot, and Antigravity
  have native plugin manifests — Copilot reads this repo's `.claude-plugin/` manifests
  directly, and Antigravity reads `plugin.json` (symlinked to `.gemini-plugin/plugin.json`).
  Gemini CLI and Windsurf consume the shared skill directories instead —
  see [`docs/supported-agents.md`](docs/supported-agents.md).
- **Internal skills are checkout-local.** They load for any runtime that opens this
  repo and reach no one else.
- **Vendored skills are not polled.** They drift until `bun run check:upstream`
  says so and someone refreshes them.

## FAQ

**Do I need Bun to use the plugin?** No. Bun runs the repo's own checks. Installing
and using the plugin needs neither Bun nor Node.

**Where does an installed skill actually live?**
`~/.claude/plugins/cache/ossian-stack/ossian-stack/<version>/skills`. Read it, never
edit it — the next update overwrites it.

**Why is my edit not showing up?** Skills are copied into that cache, not symlinked.
Refresh the marketplace and restart the session; see `docs/plugin-workflow.md`.

## Documentation

| Doc | What |
| --- | --- |
| [`docs/plugin-workflow.md`](docs/plugin-workflow.md) | Install, edit → publish loop, version-bump rules |
| [`docs/skills-sources.md`](docs/skills-sources.md) | Upstream map, origin types, drift checking |
| [`docs/supported-agents.md`](docs/supported-agents.md) | Runtimes, skill roots, transcript support |
| [`docs/mcp-keys.md`](docs/mcp-keys.md) | MCP server keys |

## License

MIT
