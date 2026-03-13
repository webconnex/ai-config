---
name: service-test
description: Auto-detect service type and run tests with linting and coverage. Use when running tests for Go or Node services, either for a specific service or all changed services. Also use when the user asks to lint, type-check, or run coverage on any backend or frontend service.
allowed-tools: Bash(go:*), Bash(golangci-lint:*), Bash(npm:*), Bash(npx:*), Bash(pnpm:*), Bash(yarn:*), Bash(git:*), Bash(make:*), Bash(prettier:*), Bash(./node_modules/.bin/*), Read, Glob
---

# Service Test — Universal Test Runner

Auto-detect service type (Go vs Node/TypeScript) and run tests with linting and coverage reporting.

## Sub-Commands

- `service-test` — test all changed services (auto-detect from git diff)
- `service-test <path>` — test a specific service/directory
- `service-test --all` — test everything (use with caution in monorepo)
- `service-test --lint-only` — only run linters, skip tests
- `service-test --coverage` — run with coverage and show diff against base

---

## Execution Order

Follow this order strictly for every service. The reason is fail-fast: linting is
cheap, tests are expensive. If linting fails, the user gets fast feedback without
waiting for a full test suite.

1. **Lint** (linters + type checks)
2. **Build** (compilation check)
3. **Tests** (unit/integration)
4. **Coverage** (if requested)

Do not rearrange these steps. Even if a previous step fails, continue through the
remaining steps so the user sees the full picture in one run.

---

## Auto-Detection

Determine the service type from directory contents:

```bash
# Check for Go — look for go.mod in the service dir or parent dirs
if [ -f "<path>/go.mod" ] || [ -f "<path>/main.go" ] || ls <path>/*.go 2>/dev/null; then
  TYPE="go"
# Also check if this is a subdirectory of a Go module (monorepo pattern)
elif find <path> -maxdepth 2 -name "*.go" -print -quit | grep -q .; then
  TYPE="go"
# Check for Node/TypeScript
elif [ -f "<path>/package.json" ]; then
  TYPE="node"
else
  echo "Cannot detect service type in <path>"
fi
```

For Go services in a monorepo, find the module root (the nearest parent with `go.mod`):
```bash
# Walk up from service path to find go.mod
MODULE_ROOT=$(cd "<path>" && while [ ! -f go.mod ] && [ "$(pwd)" != "/" ]; do cd ..; done && pwd)
```

For Node projects, detect the test runner:
```bash
if grep -q "vitest" "<path>/package.json"; then
  RUNNER="vitest"
elif grep -q "jest" "<path>/package.json"; then
  RUNNER="jest"
fi
```

---

## Changed Services Detection

Find which services have uncommitted or recent changes. The key insight is to only
count **source code changes** — documentation, config artifacts, and generated files
in a service directory don't warrant running the test suite.

```bash
# Get changed files (staged + unstaged + untracked)
CHANGED_FILES=$(git diff --name-only HEAD 2>/dev/null; git diff --name-only --cached; git ls-files --others --exclude-standard)

# Filter to only source code files (ignore docs, configs, generated files)
# This prevents running tests when only a README or Postman collection changed
CODE_FILES=$(echo "${CHANGED_FILES}" | grep -E '\.(go|ts|tsx|js|jsx|css|scss|html|sql|proto|graphql)$')

# Extract unique service paths from code changes only
BACKEND_SERVICES=$(echo "${CODE_FILES}" | grep "^backend/apps/" | cut -d/ -f1-3 | sort -u)
FRONTEND_APPS=$(echo "${CODE_FILES}" | grep "^frontend/apps/" | cut -d/ -f1-3 | sort -u)
SHARED_CHANGES=$(echo "${CODE_FILES}" | grep "^backend/shared/" | head -1)

# If shared code changed, test all backend services that import it
if [ -n "${SHARED_CHANGES}" ]; then
  echo "WARNING: Shared code changed — consider testing all backend services"
fi
```

If no source code files changed, report that clearly and stop — don't run tests on
services where only docs or config artifacts were modified.

---

## Go Service Testing

### Lint First (Fail Fast)

```bash
cd "<module_root>"

# Run golangci-lint if available (scoped to service path)
if command -v golangci-lint &>/dev/null; then
  golangci-lint run ./apps/<service>/...
else
  # Fall back to go vet
  go vet ./apps/<service>/...
fi
```

### Build Check

```bash
# Ensure the service builds — run this before tests so build errors
# are caught without waiting for the test runner
go build ./apps/<service>/...
```

### Run Tests

```bash
# Standard test run
go test ./apps/<service>/... -v -count=1

# With coverage
go test ./apps/<service>/... -v -count=1 -coverprofile=coverage.out
go tool cover -func=coverage.out | tail -1
```

### Coverage Diff

```bash
# Get coverage on base branch
git stash
go test ./apps/<service>/... -coverprofile=coverage.base.out 2>/dev/null
BASE_COV=$(go tool cover -func=coverage.base.out | tail -1 | awk '{print $3}')
git stash pop

# Get current coverage
go test ./apps/<service>/... -coverprofile=coverage.out
CURR_COV=$(go tool cover -func=coverage.out | tail -1 | awk '{print $3}')

echo "Coverage: ${BASE_COV} → ${CURR_COV}"
```

---

## Node/TypeScript Testing

### Lint First

Run all available linting tools. Different projects use different combinations,
so check for each one and run whatever is available.

```bash
cd "<app_path>"

# 1. ESLint — check for lint script or eslint config
if grep -q '"lint"' package.json; then
  npm run lint
fi

# 2. Prettier — check for prettier config or prettier in devDependencies
#    Prettier catches formatting issues ESLint might miss
if [ -f ".prettierrc" ] || [ -f ".prettierrc.json" ] || [ -f "prettier.config.js" ] || \
   grep -q '"prettier"' package.json; then
  # Use local prettier binary if available
  if [ -f "node_modules/.bin/prettier" ]; then
    ./node_modules/.bin/prettier --check "src/**/*.{ts,tsx,js,jsx}"
  elif command -v prettier &>/dev/null; then
    prettier --check "src/**/*.{ts,tsx,js,jsx}"
  fi
fi

# 3. TypeScript type check
if [ -f "tsconfig.json" ]; then
  npx tsc --noEmit
fi
```

### Run Tests

```bash
# Detect package manager
if [ -f "pnpm-lock.yaml" ]; then
  PM="pnpm"
elif [ -f "yarn.lock" ]; then
  PM="yarn"
else
  PM="npm"
fi

# Run tests
if [ "${RUNNER}" = "vitest" ]; then
  ${PM} run test -- --run
elif [ "${RUNNER}" = "jest" ]; then
  ${PM} run test -- --ci --passWithNoTests
fi

# With coverage
if [ "${RUNNER}" = "vitest" ]; then
  ${PM} run test -- --run --coverage
elif [ "${RUNNER}" = "jest" ]; then
  ${PM} run test -- --ci --coverage --passWithNoTests
fi
```

---

## Output Format

Present results in a clear summary:

```
## Test Results

### backend/apps/api (Go)
| Step      | Status | Duration |
|-----------|--------|----------|
| Lint      | PASS   | 2.3s     |
| Build     | PASS   | 1.1s     |
| Tests     | PASS   | 4.7s     |
| Coverage  | 78.3%  | (+1.2%)  |

### frontend/apps/cp (TypeScript/Jest)
| Step      | Status | Duration |
|-----------|--------|----------|
| Prettier  | PASS   | 1.2s     |
| TypeCheck | PASS   | 8.2s     |
| Lint      | PASS   | 3.1s     |
| Tests     | FAIL   | 6.5s     |
| Coverage  | 65.1%  | (-0.3%)  |

#### Failures
- `src/components/Form.test.tsx` — Form > should validate email
  Expected: true
  Received: false
```

---

## Workflow Integration

This skill is designed to work with:
- **Pre-commit hook** — runs automatically on changed files before commit
- **CI/CD comparison** — mirrors what `.github/workflows/template.tests.yml` does locally
- **/deploy-status** — compare local test results with CI results

## Error Handling

- If `golangci-lint` is not installed, fall back to `go vet` and note the limitation
- If a service has no tests, report it as a warning (not a failure)
- If the test runner is not recognized, check `package.json` scripts for a `test` script
- Always show the full error output for failed tests so the user can debug
- If a build error comes from a shared dependency (not the service itself), note that clearly
