# CI Integration Configuration

Project-specific CI commands for the SDLC workflow's CI Validation phase (Phase 5b).

The orchestrator reads this file to determine which commands to run. If this file doesn't exist, the orchestrator attempts to auto-detect commands based on project files.

---

## Configuration

Copy this template and uncomment/modify the commands for your project:

```yaml
# CI commands — all must exit with code 0 for the gate to pass

# Test suite (required)
test: "npm test"

# Type checking (uncomment if applicable)
# typecheck: "npx tsc --noEmit"

# Linting (uncomment if applicable)
# lint: "npm run lint"

# Build (uncomment if applicable)
# build: "npm run build"

# Additional validation (uncomment if applicable)
# custom: "npm run validate"
```

---

## Auto-Detection Rules

If this file doesn't exist, the orchestrator uses these heuristics:

| File Present | Commands Run |
|-------------|-------------|
| `package.json` with `test` script | `npm test` |
| `package.json` with `typecheck` script | `npm run typecheck` |
| `package.json` with `lint` script | `npm run lint` |
| `tsconfig.json` | `npx tsc --noEmit` |
| `pytest.ini` / `setup.cfg` with pytest | `pytest -v` |
| `go.mod` | `go test ./... -v` |
| `Cargo.toml` | `cargo test` |
| `Gemfile` with rspec | `bundle exec rspec` |

---

## Failure Behavior

If any CI command fails:
1. The orchestrator spawns the Fix Agent with the CI failure as the blocking issue
2. After fixing, only CI validation re-runs (not the full expert review)
3. Maximum 3 CI fix iterations before marking BLOCKED
