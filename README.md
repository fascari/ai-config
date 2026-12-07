# ai-config

Shared AI coding rules, workflow skills, and provider configurations for AI-assisted development. Portable across opencode, Codex CLI, Claude Code, and GitHub Copilot.

## Architecture

```
ai-config/                        ← git clone (any location)
├── rules/                        ← SSOT coding rules
├── skills/                       ← SSOT workflow skills (SKILL.md per skill)
├── agents/                       ← provider-agnostic agent definitions
├── providers/                    ← thin entrypoint templates for each provider
├── .opencode/                    ← opencode config for working ON this repo
├── AGENTS.md                     ← codex entrypoint for working ON this repo
├── CLAUDE.md                     ← claude entrypoint for working ON this repo
├── install.sh                    ← setup script
└── install-global-skills.sh      ← global skill installer

~/.ai-config/                     ← staging dir (created by install.sh)
├── rules/                  → symlink → ai-config/rules/
├── skills/                 → symlink → ai-config/skills/
├── agents/                 → symlink → ai-config/agents/
├── providers/              → symlink → ai-config/providers/
├── install.sh              → symlink → ai-config/install.sh
└── install-global-skills.sh → symlink → ai-config/install-global-skills.sh
```

`install.sh` auto-detects the repo root from its own location and symlinks `rules/`, `skills/`, `agents/`, and `providers/` into `~/.ai-config/`. Provider configs and project entrypoints reference `~/.ai-config/rules/`, a single indirection that stays valid across `git pull` without re-install.

Each provider's entrypoint is a thin index that references `~/.ai-config/rules/` and `~/.ai-config/skills/`. No rules are duplicated inline.

## Fresh Machine Setup

```bash
# 1. Clone anywhere
git clone git@github.com:user/ai-config.git ~/dev/pessoal/ai-config

# 2. Run setup (symlinks rules/skills/agents into ~/.ai-config/; choose a provider to install its skills)
~/dev/pessoal/ai-config/install.sh --provider copilot   # or opencode|codex|claude|all

# 3. Restart shell
```

## Per-Project Install

Copy the appropriate entrypoint template from `~/.ai-config/providers/` to your project root:

| Provider | Files to copy | Rules |
|----------|-------------|-------|
| Codex CLI | `providers/codex/AGENTS.md` → `AGENTS.md` | Referenced from `~/.ai-config/rules/` |
| Claude Code | none needed, `~/.claude/CLAUDE.md` already applies globally (see below) | Referenced from `~/.ai-config/rules/` |
| Opencode | `providers/codex/AGENTS.md` → `AGENTS.md` + `providers/opencode/opencode.jsonc` → `.opencode/opencode.jsonc` | Referenced via `instructions` field |
| GitHub Copilot | `providers/copilot/copilot-instructions.md` → `.github/copilot-instructions.md` + symlink `rules/` to `.github/instructions/` | Symlinked from `~/.ai-config/rules/` |

### Example: Codex CLI

```bash
cp ~/.ai-config/providers/codex/AGENTS.md /path/to/project/AGENTS.md
```

### Example: Opencode

```bash
cp ~/.ai-config/providers/codex/AGENTS.md /path/to/project/AGENTS.md
mkdir -p /path/to/project/.opencode
cp ~/.ai-config/providers/opencode/opencode.jsonc /path/to/project/.opencode/opencode.jsonc
```

Opencode agents are installed globally in `~/.config/opencode/agents/` via `install-global-skills.sh --provider opencode` and discovered automatically. No per-project duplication needed.

The Opencode template also registers the GoLand MCP server for IDE inspections. Setup and verification are in `providers/opencode/docs/goland-mcp.md`.

### Global rules for Claude Code

Claude Code auto-loads `~/.claude/CLAUDE.md` in every project on the machine.
Unlike the other providers, it needs no per-project file at all. `install.sh
--provider claude` (or `all`) bootstraps it from `providers/claude/CLAUDE.md`
the first time (never overwrites an existing one, so personal additions,
skill triggers, `@imports` and the like, survive a re-run). On a machine that
already has a `~/.claude/CLAUDE.md`, re-sync the rules list by hand after a
`git pull`:

```bash
diff ~/.ai-config/providers/claude/CLAUDE.md ~/.claude/CLAUDE.md
```

Never write a project-local `CLAUDE.md` into a shared team repo. It would
push personal AI-tooling instructions onto every other engineer and every
other AI tool touching the repo. The global file already covers every
project. A shared repo needing genuinely repo-specific context (real
toolchain facts, structural conventions that diverge from the generic rules)
should keep that in Claude Code's memory system instead, scoped to that
project.

### Example: GitHub Copilot

```bash
mkdir -p /path/to/project/.github/instructions
cp ~/.ai-config/providers/copilot/copilot-instructions.md /path/to/project/.github/copilot-instructions.md
ln -s ~/.ai-config/rules/*.md /path/to/project/.github/instructions/
```

## Global Skill Installation

Skills are symlinked globally so every project can use them without per-project setup.
You must choose a provider explicitly. The installer has no default and never
fans out to every provider on its own:

```bash
# Pick the provider(s) this machine is allowed to use:
~/.ai-config/install-global-skills.sh --provider copilot    # Copilot-only machines
~/.ai-config/install-global-skills.sh --provider opencode   # OpenCode machines
~/.ai-config/install-global-skills.sh --provider all        # deliberate opt-in: every provider
```

> **Machine profiles / compliance.** Some machines are restricted to a single
> provider. For example, an MHE-managed machine is **Copilot-only** by compliance
> (no Codex, Claude, or OpenCode may be installed), while a personal Linux machine
> may be **OpenCode-only**. Because the installer has no default, you choose the
> correct provider per machine and nothing leaks into a forbidden tool. Use
> `--provider all` only when you deliberately want every provider on that machine.

| Provider | Location | Link name |
|----------|----------|-----------|
| Codex CLI | `~/.agents/skills/` | `<skill>` |
| Codex agents | `~/.codex/agents/` | `<agent>.toml` |
| GitHub Copilot | `~/.copilot/skills/` | `<skill>` |
| Claude Code | `~/.claude/skills/` | `<skill>` |
| Opencode | `~/.config/opencode/skills/` | `<skill>` |

Opencode also discovers skills from `~/.agents/skills/` and `~/.claude/skills/`.

## Global Agent Installation

`go-implementer`/`go-tester` are symlinked globally via `install-global-skills.sh` (one canonical, provider-neutral definition in `agents/`, thin per-provider bundles under `providers/<name>/agents/` that just set runtime frontmatter and point back at the canonical contract) so every project can use them without per-project setup:

```bash
~/.ai-config/install-global-skills.sh --provider codex     # or copilot|claude|opencode|all
```

| Provider | Location | Link name |
|----------|----------|-----------|
| Codex agents | `~/.codex/agents/` | `<agent>.toml` |
| GitHub Copilot | `~/.copilot/agents/` | `<agent>.md` |
| Claude Code | `~/.claude/agents/` | `<agent>.md` |
| Opencode | `~/.config/opencode/agents/` | `<agent>.md` |

Each runtime discovers agents from its own directory automatically. No per-project duplication needed.

## Rules

| File | Applies to | Summary |
|------|-----------|---------|
| `rules/go-style.md` | `**/*.go` | Google Go Style Guide + project conventions |
| `rules/design-principles.md` | `**/*.go` | Deep modules, entanglement, design-first, tradeoffs |
| `rules/clean-architecture.md` | `internal/app/**/*.go` | Layer rules, DI, domain isolation |
| `rules/testing.md` | `**/*_test.go` | Table-driven tests, mockery, integration |
| `rules/error-handling.md` | `**/*.go` | Domain errors, wrapping, no log-and-return |
| `rules/package-design.md` | `**/*.go` | Package boundaries, dependency direction |
| `rules/sanitizing-text.md` | `**/*.md, **/*.txt` | Remove AI-sounding language before save |

## Skills

Workflow skills in `skills/{name}/SKILL.md`. Entry point: **developing-changes**.

Standard workflow: developing-changes → researching-codebase → planning-implementation → implementation in-thread → reviewing-code → sanitizing-text → committing-changes → creating-pull-request.

See [`skills/README.md`](skills/README.md) for the full catalog.

## Persistent Memory

Two skills manage session persistence across AI providers:
- **recall**: loads vault context at session start
- **checkpoint**: saves decisions and progress at session end

See [`docs/persistent-memory.md`](docs/persistent-memory.md).

## Quality Harness

Deterministic gates (zero tokens) + single LLM review (one call per cycle). Inspired by [copilot-tdd-harness](https://github.com/mrlarson2007/copilot-tdd-harness) and the 7 pillars of Harness Engineering.

- **style-gate**: lint, format, typecheck, tests, style greps (deterministic)
- **reviewing-code**: single LLM review of rules + diff
- **reviewing-pull-requests**: review of a teammate's PR against its ticket, Plan and conventions
- **cognition-lessons**: extract lessons from failures, load in future sessions

## Updating

```bash
cd ~/dev/pessoal/ai-config && git pull
```

Symlinks in `~/.ai-config/` point to the repo, so a `git pull` is enough. No re-install needed. Re-run `install-global-skills.sh` only when new skills are added.
