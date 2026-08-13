# Quality, Observability & Testing Reference

This guide details the quality assurance, static analysis, observability, and testing standards required for senior AI developer output.

## 1. Observability Integration

Applications must be instrumented to capture errors and performance metrics in production.

### Sentry Error & Performance Setup (TypeScript Example):
```typescript
import * as Sentry from "@sentry/react";

Sentry.init({
  dsn: process.env.VITE_SENTRY_DSN,
  integrations: [
    Sentry.browserTracingIntegration(),
    Sentry.replayIntegration(),
  ],
  tracesSampleRate: 1.0,
  replaysSessionSampleRate: 0.1,
  replaysOnErrorSampleRate: 1.0,
});
```

### Structured Telemetry Logging:
```typescript
export function logTelemetry(event: string, payload: Record<string, unknown>) {
  console.info(JSON.stringify({ timestamp: new Date().toISOString(), event, ...payload }));
  Sentry.addBreadcrumb({ category: "user-action", message: event, data: payload });
}
```

## 2. Linters & Architectural Validators

### Biome (`biome.json`)
```json
{
  "$schema": "https://biomejs.dev/schemas/1.8.0/schema.json",
  "linter": {
    "enabled": true,
    "rules": {
      "recommended": true,
      "correctness": {
        "noUnusedVariables": "error"
      }
    }
  },
  "formatter": {
    "enabled": true,
    "indentStyle": "space",
    "indentWidth": 2
  }
}
```

### Knip (Dead Code & Unused Dependencies)
Run `npx knip` to verify zero unused exports, unused files, or orphan packages exist in the codebase.

### Arch-Contract / Dependency Cruiser (`.dependency-cruiser.js`)
Enforce architectural boundaries (e.g. UI layer cannot directly import data layer or private internals).

## 3. Testing Strategy & CI Gates

### Vitest Component / Integration Test Example:
```tsx
import { render, screen, fireEvent } from '@testing-library/react';
import { describe, it, expect, vi } from 'vitest';
import { Button } from './Button';

describe('Button Component', () => {
  it('triggers onClick handler when clicked', () => {
    const handleClick = vi.fn();
    render(<Button onClick={handleClick}>Click Me</Button>);
    fireEvent.click(screen.getByText('Click Me'));
    expect(handleClick).toHaveBeenCalledTimes(1);
  });
});
```

### Playwright End-to-End (E2E) Test Example:
```typescript
import { test, expect } from '@playwright/test';

test('user can log in successfully', async ({ page }) => {
  await page.goto('/login');
  await page.fill('input[name="email"]', 'user@example.com');
  await page.fill('input[name="password"]', 'password123');
  await page.click('button[type="submit"]');

  await expect(page).toHaveURL('/dashboard');
  await expect(page.locator('.user-avatar')).toBeVisible();
});
```

### Codecov Threshold Configuration (`codecov.yml`):
```yaml
coverage:
  status:
    project:
      default:
        target: 85%
        threshold: 1%
```
