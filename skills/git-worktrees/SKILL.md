---
name: git-worktrees
description: Manage git worktree lifecycle with branch naming conventions. Use when creating, listing, switching, or cleaning up worktrees for epic/initiative work. Also handles post-create environment setup like copying .env files and running dependency installs so the worktree is ready for development immediately.
allowed-tools: Bash(git:*), Bash(ls:*), Bash(rm:*), Bash(cp:*), Bash(find:*), Bash(cat:*), Bash(grep:*), Bash(mkdir:*), Bash(go:*), Bash(npm:*), Bash(pnpm:*), Bash(yarn:*), Read, Glob
---

# Git Worktrees — Worktree Lifecycle Manager

Manage git worktrees using the `{EPIC-ID}({INITIATIVE-ID})` branch naming convention. All worktrees live in `.worktrees/` at the repo root.

The goal is to create worktrees that are **ready to develop in immediately** — not just a checked-out branch, but a working environment with env files, dependencies, and config in place.

## Sub-Commands

Parse the user's input to determine which sub-command to run. The argument format is:
- `worktree-create <EPIC-ID> <INITIATIVE-ID>` — create a new worktree
- `worktree-list` — list all worktrees
- `worktree-cleanup` — prune merged/stale worktrees
- `worktree-switch <EPIC-ID>` — switch into a worktree

---

## worktree-create

Create a new worktree for an epic within an initiative, then set up the development environment.

**Arguments:**
- `EPIC_ID` — The epic/task ID (e.g., `CTO-413`, `BZF-3297`)
- `INITIATIVE_ID` — The parent initiative ID (e.g., `BZF-3175`, `T2-166`)

**Steps:**

1. Validate arguments are provided:
   ```bash
   # Both EPIC_ID and INITIATIVE_ID are required
   ```

2. Derive the branch name and worktree path:
   ```
   BRANCH="${EPIC_ID}(${INITIATIVE_ID})"
   WORKTREE_PATH=".worktrees/${EPIC_ID}(${INITIATIVE_ID})"
   ```

3. Check if worktree already exists:
   ```bash
   git worktree list | grep "${WORKTREE_PATH}"
   ```
   If it exists, inform the user and offer to switch to it instead.

4. Fetch latest from remote and determine base branch:
   ```bash
   git fetch origin
   ```
   Detect the default branch rather than hardcoding — some repos use `master`, others use `main`:
   ```bash
   BASE_BRANCH=$(git symbolic-ref refs/remotes/origin/HEAD 2>/dev/null | sed 's@^refs/remotes/@@')
   # Falls back to origin/master if HEAD ref is not set
   if [ -z "$BASE_BRANCH" ]; then BASE_BRANCH="origin/master"; fi
   ```

5. Ensure `.worktrees/` is in `.gitignore` (worktree directories should never be committed):
   ```bash
   if ! grep -q "^\.worktrees" .gitignore 2>/dev/null; then
     echo ".worktrees" >> .gitignore
   fi
   ```

6. Create the worktree:
   ```bash
   git worktree add -b "${BRANCH}" "${WORKTREE_PATH}" "${BASE_BRANCH}"
   ```

7. Confirm creation:
   ```bash
   echo "Created worktree:"
   echo "  Path:   ${WORKTREE_PATH}"
   echo "  Branch: ${BRANCH}"
   echo "  Base:   ${BASE_BRANCH}"
   ```

8. Show the worktree status:
   ```bash
   git -C "${WORKTREE_PATH}" log --oneline -1
   ```

9. **Set up the development environment** (see Environment Setup below).

---

## Environment Setup

After creating a worktree, git only checks out tracked files. Untracked files like `.env`, dependency caches, and local config won't be there. This step makes the worktree development-ready.

### Step 1: Check for `.worktreeinclude`

Some repos (like the platform monorepo) have a `.worktreeinclude` file that lists glob patterns for files that should be copied to new worktrees. If it exists, use it:

```bash
if [ -f ".worktreeinclude" ]; then
  cat .worktreeinclude
  # Copy each matched file from the main worktree to the new worktree
fi
```

Read the patterns and copy matching files. Typical patterns include:
- `**/.env` — environment variables
- `**/.env.*` — environment variants (.env.dev, .env.local, etc.)
- `**/.envrc` — direnv configuration
- `starfleet.env`, `docker.env` — service-specific env files

### Step 2: Copy untracked env files

Even without `.worktreeinclude`, check for common env files in the repo root and copy them:

```bash
# Find .env files in the main worktree root
for f in .env .env.* .envrc docker.env starfleet.env; do
  if [ -f "$f" ] && ! git ls-files --error-unmatch "$f" 2>/dev/null; then
    cp "$f" "${WORKTREE_PATH}/$f"
    echo "  Copied: $f"
  fi
done
```

Also check subdirectories for .env files that are gitignored:
```bash
find . -maxdepth 3 -name ".env" -not -path "./.worktrees/*" -not -path "./.git/*" | while read envfile; do
  target="${WORKTREE_PATH}/${envfile}"
  mkdir -p "$(dirname "$target")"
  cp "$envfile" "$target"
  echo "  Copied: $envfile"
done
```

### Step 3: Install dependencies

Detect the project type and suggest or run dependency installs:

```bash
# Go projects
if [ -f "${WORKTREE_PATH}/go.mod" ]; then
  echo "Go project detected. Running: go mod download"
  (cd "${WORKTREE_PATH}" && go mod download)
fi

# Node projects
if [ -f "${WORKTREE_PATH}/package.json" ]; then
  if [ -f "${WORKTREE_PATH}/pnpm-lock.yaml" ]; then
    echo "Node project detected. Running: pnpm install"
    (cd "${WORKTREE_PATH}" && pnpm install)
  elif [ -f "${WORKTREE_PATH}/yarn.lock" ]; then
    echo "Node project detected. Running: yarn install"
    (cd "${WORKTREE_PATH}" && yarn install)
  else
    echo "Node project detected. Running: npm install"
    (cd "${WORKTREE_PATH}" && npm install)
  fi
fi
```

If the repo uses vendoring (`vendor/` directory exists), note that builds will work without downloading, but the module cache helps IDE tooling.

### Step 4: Summary

Print what was set up:
```
Environment setup complete:
  - Env files copied: 3
  - Dependencies installed: go mod download
  - Ready to develop in: ${WORKTREE_PATH}
```

If any step could not be completed (e.g., missing tools), provide the exact commands the user needs to run manually.

---

## worktree-list

Show all worktrees with their branch, dirty status, and last commit.

**Steps:**

1. List all git worktrees:
   ```bash
   git worktree list --porcelain
   ```

2. For each worktree in `.worktrees/`, show:
   - Path
   - Branch name
   - Last commit (subject + date)
   - Dirty status (uncommitted changes)

   ```bash
   for wt in .worktrees/*/; do
     if [ -d "$wt" ]; then
       branch=$(git -C "$wt" branch --show-current 2>/dev/null)
       last_commit=$(git -C "$wt" log --oneline -1 --format="%h %s (%cr)" 2>/dev/null)
       dirty=$(git -C "$wt" status --porcelain 2>/dev/null | head -1)
       wt_status="clean"
       if [ -n "$dirty" ]; then wt_status="DIRTY"; fi
       echo "PATH: $wt"
       echo "   Branch: $branch"
       echo "   Last:   $last_commit"
       echo "   Status: $wt_status"
       echo ""
     fi
   done
   ```

3. Also show the main worktree (repo root):
   ```bash
   echo "Main worktree: . (repo root)"
   echo "   Branch: $(git branch --show-current)"
   echo "   Last:   $(git log --oneline -1 --format='%h %s (%cr)')"
   ```

---

## worktree-cleanup

Prune merged or stale worktrees. Always confirm before removing.

**Steps:**

1. List all worktrees in `.worktrees/`:
   ```bash
   git worktree list
   ```

2. For each worktree, check if its branch has been merged into the default branch:
   ```bash
   git fetch origin
   DEFAULT_BRANCH=$(git symbolic-ref refs/remotes/origin/HEAD 2>/dev/null | sed 's@^refs/remotes/@@')
   for wt in .worktrees/*/; do
     branch=$(git -C "$wt" branch --show-current 2>/dev/null)
     merged=$(git branch --merged "${DEFAULT_BRANCH}" | grep -F "$branch")
     if [ -n "$merged" ]; then
       echo "MERGED: $wt ($branch)"
     fi
   done
   ```

3. **IMPORTANT:** Present the list of candidates to the user and ask for confirmation before removing anything.

4. For each confirmed removal:
   ```bash
   git worktree remove "${WORKTREE_PATH}"
   # If the branch is also merged, offer to delete it:
   git branch -d "${BRANCH}"
   ```

5. Run prune to clean up stale references:
   ```bash
   git worktree prune
   ```

---

## worktree-switch

Switch context into an existing worktree.

**Arguments:**
- `EPIC_ID` — The epic ID to switch to (partial match supported)

**Steps:**

1. Find matching worktree:
   ```bash
   # Try exact match first, then partial
   ls -d .worktrees/*${EPIC_ID}*/ 2>/dev/null
   ```

2. If multiple matches, show them and ask user to pick.

3. If single match found, confirm and show status:
   ```bash
   WORKTREE_PATH="<matched path>"
   echo "Switching to: ${WORKTREE_PATH}"
   git -C "${WORKTREE_PATH}" status
   git -C "${WORKTREE_PATH}" log --oneline -3
   ```

4. **Note:** Claude Code cannot truly "cd" into a worktree persistently. Instead:
   - Show the worktree path for the user to `cd` into
   - Set subsequent operations to use that worktree's path
   - For reads/edits, use the full path: `${WORKTREE_PATH}/path/to/file`

---

## Error Handling

- If `.worktrees/` doesn't exist, create it automatically
- If branch already exists locally, run `git worktree prune` first, then try adding with the existing branch: `git worktree add "${WORKTREE_PATH}" "${BRANCH}"`
- If branch already exists on remote, offer to track it instead of creating new
- If worktree path conflicts with existing directory, prune stale registrations before retrying
- Always `git fetch origin` before branch operations to avoid stale state

## Conventions

- All worktrees go in `.worktrees/` at the repo root
- `.worktrees/` should be in `.gitignore`
- Branch format: `{EPIC-ID}({INITIATIVE-ID})`
- Worktree directory: `.worktrees/{EPIC-ID}({INITIATIVE-ID})/`
- Base branch is auto-detected from `origin/HEAD` (falls back to `origin/master`)
- Use `git -C <path>` instead of `cd` for running commands in worktrees
