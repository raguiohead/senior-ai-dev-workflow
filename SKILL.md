---
name: senior-ai-dev-workflow
description: >-
  Standard senior developer workflow for creating robust, production-ready applications and user interfaces.
  Enforces 3 mandatory pillars: (1) GitHub Issues & PR task management, (2) Motion design & UX principles (skeleton screens, lazy loading, micro-interactions, motion thesis), and (3) Quality, observability (Sentry/OpenTelemetry), linters (Biome/Knip/Arch-contract), and automated testing (unit, integration, Playwright E2E, Codecov).
  MUST be used whenever building new applications, implementing UI features, adding components, creating PRs, refactoring code, setting up project architecture, or when requested to act as a senior developer or establish production-ready engineering standards.
---

# Senior AI Developer Workflow

This skill establishes mandatory standards for AI agents acting as senior software and frontend engineers. It eliminates fragile, superficial, or "slop" code by enforcing three non-negotiable architectural pillars.

---

## Core Philosophy

A senior developer does not just make code work; they ensure code is maintainable, observable, tested, well-governed, and delivers an exceptional user experience. AI agents following this workflow MUST treat every feature, bug fix, or UI component as a production release artifact.

---

## Pillar 1: Version & Task Management (GitHub Workflow)

Senior developers track work transparently and maintain clean version control history.

### Requirements:
1. **Issue First**: NEVER write code, refactor, or open a PR without an associated GitHub Issue defining:
   - Problem statement / feature goal
   - Technical design summary
   - Acceptance criteria & testing scope
2. **Branching & PR Governance**:
   - Create isolated feature or bugfix branches (`feat/feature-name`, `fix/issue-description`).
   - Open Pull Requests linked directly to the issue (`Closes #<issue_id>`).
   - Write clear PR descriptions detailing changes, visual evidence (screenshots/GIFs), and verification steps.
3. **Repository Standardisation (.md)**:
   - Create and maintain a `DEVELOPMENT.md` or `.agents/rules/git-workflow.md` file in the codebase.
   - Update this file whenever project conventions, scripts, or workflows evolve to ensure subsequent agents adhere to the same standards.

*For detailed GitHub CLI templates and Issue/PR automation instructions, see [references/github-workflow.md](./references/github-workflow.md).*

---

## Pillar 2: Motion Design & User Experience (UX & Motion Principles)

Interfaces built by senior developers must feel alive, polished, snappy, and responsive while avoiding distracting "animation slop".

### Requirements:
1. **Motion Principles Alignment**:
   - Synthesize principles from `kylezantos/design-motion-principles`:
     - **Restraint & Speed (Emil Kowalski)**: Fast transitions (150ms–300ms), snappy cubic-beziers (`cubic-bezier(0.16, 1, 0.3, 1)`), purpose-driven motion.
     - **Production Polish (Jakub Krehel)**: Smooth layout transitions, zero layout shifts, pixel-perfect alignment.
     - **Creative Micro-interactions (Jhey Tompkins)**: Tactile button presses, subtle hover states, meaningful feedback.
2. **Interaction Thesis**:
   - Before writing motion code, explicitly define the **Interaction Thesis** (State transition source, duration, easing curve, and visual intent).
3. **Mandatory UI States**:
   - **Skeleton Screens**: Show pulse/shimmer skeletons matching exact component dimensions while loading. NEVER cause Cumulative Layout Shift (CLS).
   - **Lazy Loading**: Code-split routes and dynamically import heavy components or images.
   - **Fluid State Animations**: Implement smooth entrance, exit (`AnimatePresence`), loading spinners, and progress bars.
4. **Anti-Patterns to Avoid**:
   - NO "stagger-spam" (animating 50 list items with individual delays).
   - NO "scale-on-everything" hovers.
   - NO aggressive spring bounce on structural layout elements.

*For animation code snippets, Framer Motion/CSS patterns, and motion audit checklists, see [references/motion-design.md](./references/motion-design.md).*

---

## Pillar 3: Quality, Observability & Testing Architecture

Code delivered by senior developers MUST pass strict quality gates before merging.

### Requirements:
1. **Observability & Monitoring**:
   - Instrument applications with Sentry, Datadog, or OpenTelemetry for error reporting, performance tracing, and log aggregation.
   - Ensure critical user actions and API failures log contextual data.
2. **Static Analysis & Architectural Linting**:
   - Use **Biome** or **ESLint** for strict code quality and formatting.
   - Use **Dependency Cruiser** or **Arch-contract** to enforce architectural layer boundaries (e.g., UI components cannot import database models directly).
   - Use **Knip** to detect unused exports, dead code, and orphan dependencies.
   - Use **Stryker** for mutation testing where critical domain logic is involved.
3. **Automated Testing & Coverage**:
   - **Unit & Integration Tests**: Test components and business logic using Vitest/Jest and Testing Library.
   - **End-to-End (E2E) Tests**: Write automated Playwright or Cypress workflows for critical user journeys.
   - **Coverage Thresholds (Codecov)**: Maintain minimum 85% line and branch coverage gates in CI/CD.

*For linter configuration examples, test templates, and observability setup instructions, see [references/quality-testing.md](./references/quality-testing.md).*

---

## Workflow Execution Steps

When tasked with creating or modifying features:

1. **Plan & Issue Creation**:
   - Inspect the codebase.
   - Create a GitHub Issue using GitHub CLI (`gh issue create`) or document the issue contract.
   - Create a git branch (`git checkout -b feat/...`).
2. **Architecture & Motion Design**:
   - Formulate the Interaction Thesis for UI components.
   - Draft skeleton screens, loading states, and responsive layout.
3. **Implementation & Testing**:
   - Write feature code adhering to layer separation.
   - Write unit tests and Playwright E2E tests.
   - Run linters (`biome check`, `knip`, `arch-contract`).
   - Instrument telemetry/logging points.
4. **PR Submission & Documentation**:
   - Verify tests and coverage pass.
   - Open a Pull Request referencing the Issue (`gh pr create --title "..." --body "Closes #..."`).
   - Update `DEVELOPMENT.md` if project guidelines changed.
