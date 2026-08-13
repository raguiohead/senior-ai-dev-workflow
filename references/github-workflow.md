# GitHub Task & Version Management Reference

This guide details the mandatory GitHub workflow for senior AI developer agents.

## 1. GitHub Issue Guidelines

Before any code is modified or created, an Issue must exist.

### Issue Command Example (`gh` CLI):
```bash
gh issue create \
  --title "feat(auth): implement OAuth2 Google Login with session persistence" \
  --body "## Context
User needs to sign in via Google OAuth2.

## Acceptance Criteria
- [ ] Google OAuth button in Login modal
- [ ] JWT session token saved securely
- [ ] Sentry error logging on authentication failure
- [ ] Playwright E2E test covering login flow" \
  --label "enhancement,ui"
```

## 2. Branching & PR Governance

### Branch Naming Convention:
- `feat/<short-description>`: New features
- `fix/<issue-id>-<short-description>`: Bug fixes
- `refactor/<short-description>`: Code cleanup and architectural refactoring

### Opening a Pull Request:
```bash
gh pr create \
  --title "feat(auth): implement Google OAuth2 sign-in" \
  --body "## Summary
Implements Google OAuth2 sign-in with session token persistence.

Closes #42

## Verification
- Unit tests added in \`src/auth/__tests__/google.test.ts\`
- Playwright E2E test in \`e2e/auth.spec.ts\`
- Biome & Knip checks passed clean"
```

## 3. Project Guidelines File (`DEVELOPMENT.md`)

Every repository MUST contain a `DEVELOPMENT.md` file (or `.agents/rules/git-workflow.md`) maintained by agents.

### Recommended `DEVELOPMENT.md` Template:
```markdown
# Project Development & AI Agent Guidelines

## Workflow Rules for AI Agents
1. Every change must be linked to a GitHub Issue and submitted via PR.
2. Run \`npm run lint\` (Biome) and \`npm run test\` before creating a PR.
3. Include Skeleton components for all data-fetching UI elements.
4. Maintain test coverage above 85%.

## Commands
- \`npm run dev\`: Start local development server
- \`npm run test\`: Run Vitest unit & integration tests
- \`npm run test:e2e\`: Run Playwright end-to-end tests
- \`npm run lint\`: Run Biome linter & formatting check
- \`npm run knip\`: Detect dead code & unused dependencies
```
