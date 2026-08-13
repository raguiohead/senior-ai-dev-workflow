# Motion Design & User Experience Reference

This guide synthesizes motion design principles from `kylezantos/design-motion-principles` (based on Emil Kowalski, Jakub Krehel, and Jhey Tompkins).

## 1. The Interaction Thesis

Before implementing any animation, document the **Interaction Thesis**:
- **Trigger**: What user action or system event initiates motion?
- **Purpose**: Why is this animation here? (e.g., orientation, feedback, spatial continuity)
- **Duration & Easing**:
  - Micro-interactions (hover, active): 100ms–150ms (`ease-out`)
  - Transitions (modals, drawers): 200ms–300ms (`cubic-bezier(0.16, 1, 0.3, 1)`)
  - Page/Route transitions: 250ms–350ms (`ease-in-out`)

## 2. Mandatory UI Elements

### Skeleton Loading Screens
Never show blank screens or unformatted text shifts. Use shimmer skeletons matching target layout dimensions.

```tsx
// React Skeleton Example with Framer Motion / Tailwind
export function CardSkeleton() {
  return (
    <div className="w-full p-4 rounded-xl bg-neutral-900/50 animate-pulse border border-neutral-800">
      <div className="h-40 w-full rounded-lg bg-neutral-800 mb-4" />
      <div className="h-5 w-3/4 bg-neutral-800 rounded mb-2" />
      <div className="h-4 w-1/2 bg-neutral-800 rounded" />
    </div>
  );
}
```

### Fluid Exit & Entrance (`AnimatePresence`)
```tsx
import { motion, AnimatePresence } from 'framer-motion';

export function Modal({ isOpen, onClose, children }) {
  return (
    <AnimatePresence>
      {isOpen && (
        <motion.div
          initial={{ opacity: 0, scale: 0.95, y: 10 }}
          animate={{ opacity: 1, scale: 1, y: 0 }}
          exit={{ opacity: 0, scale: 0.95, y: 10 }}
          transition={{ duration: 0.2, ease: [0.16, 1, 0.3, 1] }}
          className="modal-container"
        >
          {children}
        </motion.div>
      )}
    </AnimatePresence>
  );
}
```

### Lazy Loading & Suspense Boundaries
- Use `React.lazy()` and `React.Suspense` for heavy route chunks or external widgets.
- Preload routes on hover over navigation links.

## 3. Motion Anti-Patterns Checklist
- ❌ **Stagger Spam**: Do not stagger 20+ list items with 50ms delays. Animate container fade-in or limit stagger to the first 4 visible items.
- ❌ **Scale-On-Everything**: Avoid scaling buttons to 1.1x or 1.2x on hover. Prefer subtle background shifts or 1.02x micro-scale.
- ❌ **Cumulative Layout Shift (CLS)**: Dynamic data loading must never push surrounding UI elements around without smooth height/layout animation (`layout` prop in Framer Motion).
