# GitHub Actions + Coding Agent Exercise

## Goal

Build a GitHub Actions workflow that invokes a coding agent with a fixed prompt — demonstrating how to automate AI-assisted code changes in CI/CD pipelines.

**Requirements:**
1. Use a coding agent that has a CLI interface (can be invoked non-interactively)
2. Create a `.github/workflows/*.yml` file
3. The workflow runs the agent with a hardcoded prompt (not user-driven), does something useful, and exits

---

## What Was Built

### Target Task

Add JSDoc documentation to `packages/utils/src/attachment.ts` — a file with four exported functions that had no documentation, while all sibling files in the same directory had thorough JSDoc comments.

### Workflows Created

| Workflow | File | Purpose |
|----------|------|---------|
| Claude Code Action | `.github/workflows/agent-add-jsdoc.yml` | Invokes Claude via `anthropics/claude-code-action@v1` with a fixed prompt |
| Copilot Agent | `.github/workflows/copilot-add-jsdoc.yml` | Creates an issue for GitHub Copilot coding agent |
| WIF Test | `.github/workflows/anthropic-wif-test.yml` | Tests Anthropic Workload Identity Federation |

### The Fixed Prompt

```
Your task is to add JSDoc comments to every exported function in
`packages/utils/src/attachment.ts`. That file currently has four
exported functions with no documentation at all.

Style guide — follow the pattern already used in these files:
  - packages/utils/src/datetime.ts   (most complete example)
  - packages/utils/src/array.ts
  - packages/utils/src/color.ts

Rules:
1. Use /** … */ block comments placed directly above each export.
2. Always include:
   - @description  — one-sentence explanation of what the function does
   - @param        — one tag per parameter, with the TypeScript type in braces
   - @returns      — the return type in braces and what it represents
   - @example      — a realistic usage snippet
3. Do NOT touch any implementation code — only add comments.
4. Keep the copyright header at the top of the file untouched.

After editing the file:
- Run `pnpm turbo run check:types --filter=@plane/utils` to confirm
  the file still compiles with no errors.

Finally, create a pull request with the changes.
```

---

## What Worked

### 1. Repository Setup
- ✅ Forked `makeplane/plane` to `abhimanyuPatil/plane`
- ✅ Set up dual remotes (`origin` for upstream, `fork` for personal)
- ✅ Pushed workflow files to the fork
- ✅ Enabled issues on the fork (was disabled by default)

### 2. Claude GitHub App Installation
- ✅ Installed the Claude GitHub App on the fork
- ✅ App provides git authentication for pushing branches and opening PRs

### 3. Workflow Structure
- ✅ `workflow_dispatch` trigger for manual runs
- ✅ Proper permissions (`contents: write`, `pull-requests: write`, `id-token: write`)
- ✅ Node.js and pnpm setup matching the project's toolchain
- ✅ Fixed prompt embedded in the workflow YAML

### 4. GitHub Copilot Coding Agent
- ✅ Enabled Copilot coding agent in repo settings
- ✅ Workflow creates an issue with the task description
- ✅ Copilot can be assigned to pick up the task

---

## What Did Not Work

### 1. Anthropic Workload Identity Federation (WIF)

**Goal:** Authenticate to Claude API without storing a static API key, using GitHub's OIDC tokens.

**Problem:** GitHub's OIDC `sub` claim format has changed to include numeric entity IDs:
```
# New format (what GitHub issues)
repo:abhimanyuPatil@48375089/plane@1462498849:ref:refs/heads/preview

# Legacy format (what Anthropic Console expects)
repo:abhimanyuPatil/plane:ref:refs/heads/preview
```

**What we tried:**
- Setting `match_subject_prefix` to the exact new format
- Clearing structured match fields and using only Subject pattern
- Attempting to disable `use_immutable_subject` via GitHub API (locked/immutable)
- Creating new federation rules with various configurations

**Result:** The Anthropic Console's WIF implementation doesn't support GitHub's new ID-embedded subject format. Every attempt failed with `match_subject_prefix` error.

**Verdict:** Platform limitation on Anthropic's side. Would require them to update their OIDC subject matching logic.

### 2. Claude API Key Authentication

**Problem:** After falling back to `ANTHROPIC_API_KEY` secret, the workflow failed with:
```json
{
  "error": "billing_error",
  "api_error_status": 400,
  "api_error_type": "invalid_request_error"
}
```

**Cause:** The Anthropic account has no payment method or credits configured.

**Verdict:** Claude Code Action requires a funded Anthropic account. Free tier is not available for API usage.

### 3. Copilot Assignment via API

**Problem:** Cannot programmatically assign `copilot` as an issue assignee:
```json
{
  "message": "Validation Failed",
  "status": "422"
}
```

**Workaround:** Create the issue without assignee, then manually assign `@copilot` or comment `@copilot` on the issue.

---

## Final Output Achieved

### Deliverables

1. **Working workflow file** (`.github/workflows/agent-add-jsdoc.yml`) that:
   - Triggers manually via `workflow_dispatch`
   - Checks out the repo
   - Sets up the Node.js toolchain
   - Invokes `anthropics/claude-code-action@v1` with a fixed prompt
   - Would create a PR with JSDoc additions (requires funded API key)

2. **Alternative workflow** (`.github/workflows/copilot-add-jsdoc.yml`) that:
   - Creates an issue with the task description
   - Can trigger GitHub Copilot coding agent (free with Copilot subscription)

3. **WIF test workflow** (`.github/workflows/anthropic-wif-test.yml`) that:
   - Demonstrates GitHub OIDC token exchange
   - Documents the current WIF limitation

### Exercise Statement Completion

| Requirement | Status | Notes |
|-------------|--------|-------|
| Agent + CLI | ✅ | `claude-code-action` wraps Claude Code CLI |
| GitHub Actions workflow | ✅ | Three workflows created |
| Fixed prompt | ✅ | Hardcoded JSDoc task in YAML |
| Does something useful | ⚠️ | Blocked by billing; Copilot alternative works |

---

## Lessons Learned

1. **WIF is bleeding-edge**: GitHub's OIDC subject format changed, and not all providers have caught up. Fallback to API keys is often necessary.

2. **Claude Code Action requires payment**: Unlike some other AI tools, there's no free tier for Claude API access in GitHub Actions.

3. **GitHub Copilot is a viable free alternative**: For users with Copilot access (free for public repos, included with Pro/Team), the coding agent can accomplish similar tasks.

4. **Fixed prompts need to be specific**: The prompt includes style guide references, explicit rules, verification steps, and PR metadata — all hardcoded so the agent produces consistent, reviewable output.

5. **Workflow permissions matter**: The `id-token: write` permission is required for OIDC-based auth, even when falling back to API keys with the Claude GitHub App.

---

## To Complete the Exercise

**Option A — Fund the Anthropic account:**
1. Add payment method at https://console.anthropic.com/settings/billing
2. Run: `gh workflow run "AI Agent – Add JSDoc to attachment.ts" --repo abhimanyuPatil/plane --ref preview`

**Option B — Use GitHub Copilot (free):**
1. Run: `gh workflow run "Copilot Agent – Add JSDoc to attachment.ts" --repo abhimanyuPatil/plane --ref preview`
2. Go to the created issue
3. Assign `copilot` or comment `@copilot`
4. Copilot creates a PR with the changes

---

## Repository

- **Fork:** https://github.com/abhimanyuPatil/plane
- **Branch:** `preview`
- **Workflows:** `.github/workflows/agent-add-jsdoc.yml`, `.github/workflows/copilot-add-jsdoc.yml`
