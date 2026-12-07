# ai-config

Shared AI coding rules, workflow skills, and provider configurations for AI-assisted development.

## Rules

Before editing code, read the relevant files from `rules/`:

- `rules/go-style.md`: Go style, naming, control flow
- `rules/design-principles.md`: deep modules, entanglement, design-first, tradeoffs
- `rules/testing.md`: test conventions, table-driven, assertions
- `rules/error-handling.md`: domain errors, wrapping, HTTP mapping
- `rules/package-design.md`: package boundaries and dependency direction
- `rules/clean-architecture.md`: layer rules, DI, domain isolation
- `rules/sanitizing-text.md`: text formatting before save

## Skills

Workflow skills are in `skills/`. Use `developing-changes` as the entry point for any codebase change or feature implementation.

## Agents

Provider-agnostic agent definitions in `agents/`:
- `agents/go-implementer.md`, `agents/go-tester.md`

## Vault

Session persistence uses `$AI_MEMORY_HOME`. When unset, vault steps are skipped.

## Commands

- `./install-global-skills.sh --provider <name>`: symlink skills for the chosen provider (no default; pick copilot, codex, claude, opencode, or all)

## Hard Rules

- **Never commit directly.** Always invoke `committing-changes` skill. The skill requires explicit user approval before any `git commit` or `git push`.
