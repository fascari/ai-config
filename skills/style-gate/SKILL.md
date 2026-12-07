---
name: style-gate
description: Runs deterministic quality gates (lint, format, typecheck, tests, style greps) with zero LLM tokens. Use after implementing-feature or testing-implementation writes code, or when asked to lint, format, typecheck, or run style checks before a handoff or commit.
---

# Style Gate

Deterministic quality gates that run after code changes. Zero LLM tokens, all checks are local commands with exit codes.

## When to use

- After implementing-feature writes production code
- After testing-implementation writes tests
- Before handing off to the next phase

## Gates

### 1. Lint

Run the project's linter scoped to changed paths:

```bash
# Go example
golangci-lint run ./path/to/changed/... | head -50

# TypeScript example
eslint src/changed/**/*.ts

# Python example
ruff check src/changed/
```

**Pass criteria**: exit code 0, no issues reported.

### 2. Format

Check that code is properly formatted:

```bash
# Go
gofmt -l $(git diff --name-only --diff-filter=AM HEAD | grep '\.go$')

# TypeScript
prettier --check src/changed/**/*.ts

# Python
black --check src/changed/
```

**Pass criteria**: no files listed (all formatted).

### 3. Typecheck

Run type checking if applicable:

```bash
# Go
go vet ./path/to/changed/...

# TypeScript
tsc --noEmit

# Python
mypy src/changed/
```

**Pass criteria**: exit code 0.

### 4. Style Greps (Go-specific)

Run deterministic style checks:

```bash
# File-name audit: no underscores except _test.go
git diff --name-only --diff-filter=A HEAD | grep -E '\.go$' | grep -E '_.+_' | grep -v '_test\.go$'

# Comment density check (warn if >15%)
for f in $(git diff --name-only --diff-filter=AM HEAD | grep '\.go$'); do
  awk -v f="$f" 'BEGIN{c=0;t=0} /^[[:space:]]*\/\//{c++} {t++} END{ if (t>0 && c*100/t > 15) printf "%s: %d%% comment density\n", f, c*100/t }' "$f"
done

# Modern-Go patterns scan
git diff --name-only --diff-filter=AM HEAD | grep '\.go$' | xargs grep -nE \
  'wg\.Add\(1\)|interface\{\}|errors\.As\(|sort\.Slice\(|time\.Now\(\)\.Sub\(|for [a-z]+ := 0; [a-z]+ <|context\.Background\(\) *$' 2>/dev/null
```

Also grep the diff for function or closure bodies collapsed onto one line and for struct literals with several fields on one line (include lines ending in `})`), and for `export_test.go`; each hit is a defect.

**Pass criteria**: no output from any grep.

### 4b. IDE inspections

When an IDE exposes inspections over MCP (GoLand: `lint_files` or `get_file_problems`), run them on the changed and new files and fix every warning, since the IDE flags what the CLI linters miss (unused results, redundant literals, shadowed names, unclosed resources in tests). Pass criteria: no items. If no IDE is reachable, say so instead of reporting PASS.

How to run it:

- OpenCode: call `tools.goland.lint_files({ projectPath, files, timeout })` from Code Mode. `projectPath` is the repo root, and the project must be open in GoLand. Setup is in `providers/opencode/docs/goland-mcp.md`.
- A host that does not load the server (for example a managed MCP allowlist in Claude Code): call it over JSON-RPC with curl. Send `initialize`, keep the `Mcp-Session-Id` response header, send `notifications/initialized`, then `tools/call`.
- Batch about 15 files per call and drop deleted files. Start a fresh session when the server answers 404.
- An empty result proves nothing by itself. Lint a probe file with a known warning first (an unused function), confirm the IDE reports it, then delete the probe with `rm`.

### 5. Tests (testing phase only)

Run scoped tests:

```bash
# Unit tests
go test ./path/to/package/... -count=1 -timeout=60s

# Integration tests
grep -rl '//go:build integration' path/to/domain/ | xargs -I{} dirname {} | sort -u
# Run each package found
```

**Pass criteria**: all tests pass, exit code 0.

### 6. Architectural Shape Greps (Go clean-architecture)

Run deterministic structural checks on the `internal/app` tree:

```bash
# Handler must use the concrete use case — never a handler-local interface (enables wrong-layer mocking)
grep -rnE --include='handler.go' '^[[:space:]]*(type[[:space:]]+)?(service|useCase|UseCase)[[:space:]]+interface[[:space:]]*\{' internal/app 2>/dev/null

# No hand-written test doubles — mocks come from mockery
grep -rnE --include='*_test.go' '^[[:space:]]*(type[[:space:]]+)?(fake|stub|mock)[A-Za-z0-9_]*[[:space:]]+struct[[:space:]]*\{' internal/app 2>/dev/null

# Handler tests assert whole objects vs golden testdata — no field-by-field float asserts
grep -rlnE --include='*_test.go' 'InDelta|InEpsilon' internal/app/*/handler 2>/dev/null

# Use case must be per-operation — no monolithic files directly under usecase/
for d in internal/app/*/usecase; do [ -d "$d" ] && ls "$d"/*.go 2>/dev/null; done
```

**Pass criteria**: no output from any grep.

> These are the fast subset. The full construction harness (`skills/architecture-gate/scripts/conformance.sh`) runs the complete structure/test-suite conformance check at scaffold time and per phase; run it when validating a whole domain or a fresh scaffold.

## Execution

Run gates in order. Stop at first failure:

1. Lint → if fail, fix and re-run
2. Format → if fail, format and re-run
3. Typecheck → if fail, fix and re-run
4. Style greps → if fail, fix and re-run
5. Tests (testing phase) → if fail, fix and re-run
6. Architectural shape greps → if fail, fix and re-run

## Output

Report gate results:

```markdown
## Style Gate Results
- Lint: PASS / FAIL ({issues})
- Format: PASS / FAIL ({files})
- Typecheck: PASS / FAIL ({errors})
- Style greps: PASS / FAIL ({patterns})
- IDE inspections: PASS / FAIL ({items}) / SKIPPED (no IDE)
- Tests: PASS / FAIL ({count}) / SKIPPED
- Architectural shape greps: PASS / FAIL ({patterns})
```

## Rules

- **Never skip gates**: all must pass before handoff
- **Fix before handoff**: do not pass broken code to the next phase
- **Scoped only**: run checks on changed paths, not full suite
- **Zero LLM tokens**: all checks are deterministic commands
