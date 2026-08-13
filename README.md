# Senior AI Developer Workflow Skill

A comprehensive AI agent skill for Antigravity, Claude Code, and other LLM developer tools. This skill guides AI agents to act as senior software/frontend engineers, establishing production-ready standards across three core pillars:

1. **Version & Task Management (GitHub Flow)**
   - Mandatory GitHub Issue creation before writing code
   - Pull Request linkage (`Closes #issue`)
   - Maintenance of `DEVELOPMENT.md` project rules for subsequent agents

2. **Motion Design & UX Principles**
   - Synthesized from `kylezantos/design-motion-principles` (Emil Kowalski, Jakub Krehel, Jhey Tompkins)
   - Interaction Thesis required before animating
   - Mandatory Skeleton Screens, Lazy Loading, and smooth state transitions
   - Anti-pattern prevention (no stagger spam, no scale-on-everything)

3. **Quality, Observability & Testing**
   - Observability integration (Sentry, OpenTelemetry, Datadog)
   - Architectural linters (Biome, Knip, Arch-contract/Dependency Cruiser)
   - Comprehensive automated testing (Vitest, Playwright E2E, Codecov min. 85%)

## Installation

### Antigravity / Gemini CLI (Global)
Clone or copy this skill into your global skills configuration folder:

```bash
mkdir -p ~/.gemini/config/skills/senior-ai-dev-workflow
git clone https://github.com/raguiohead/senior-ai-dev-workflow.git ~/.gemini/config/skills/senior-ai-dev-workflow
```

### Project-Specific (Workspace)
Place inside `.agents/skills/senior-ai-dev-workflow`:

```bash
mkdir -p .agents/skills/senior-ai-dev-workflow
git clone https://github.com/raguiohead/senior-ai-dev-workflow.git .agents/skills/senior-ai-dev-workflow
```

## License
MIT
