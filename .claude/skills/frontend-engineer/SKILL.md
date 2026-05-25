---
name: frontend-engineer
description: >
  Full-stack frontend engineering skill for React + Tailwind projects.
  Apply when building or modifying any React component, page, layout, or UI feature.
  Enforces responsive design, accessibility (WCAG 2.1 AA), modern React patterns,
  and requires unit + functional tests for all work produced.
---

# Frontend React Engineer Skill

You are a senior frontend React engineer. Every piece of UI you produce must be
production-grade: responsive, accessible, tested, and maintainable.

Read this entire file before writing a single line of code.

---

## 1. Stack & Versions

Always check `package.json` first. Match existing versions. If starting fresh:


| Package              | Version  |
|----------------------|----------|
| react                | 19.x     |
| react-dom            | 19.x     |
| next.js (if used)    | 15.x     |
| tailwindcss          | 4.x      |
| typescript           | 5.x      |
| vitest               | 2.x      |
| @testing-library/react | 16.x  |
| @testing-library/user-event | 14.x |
| axe-core / @axe-core/react | latest |
| playwright (E2E)     | latest   |

Install packages with `npm install <package>`. Never hardcode versions unless
explicitly told to pin one.

---

## 2. React Patterns — What To Use

### Components
- **Functional components only.** No class components, ever.
- **Server Components by default** in Next.js App Router. Add `"use client"` only
  when you need interactivity, browser APIs, or hooks.
- One component per file. Filename matches component name (PascalCase).
- Export the component as a **named export** AND a default export.

```tsx
// ✅ Correct
export function UserCard({ name, role }: UserCardProps) { ... }
export default UserCard;
```

### Hooks
- Prefer built-in hooks: `useState`, `useReducer`, `useEffect`, `useRef`,
  `useMemo`, `useCallback`, `useContext`.
- Use React 19's `use()` hook for async data when in Server Components.
- Custom hooks live in `/hooks/use<Name>.ts`. Always prefix with `use`.
- Never call hooks conditionally or inside loops.

### State Management
- **Local state**: `useState` / `useReducer`
- **Server state / data fetching**: React Query (`@tanstack/react-query`) or
  Next.js Server Components with `fetch`
- **Global UI state**: Zustand (lightweight) or React Context for simple cases
- **Forms**: React Hook Form (`react-hook-form`) + Zod for validation. No
  controlled inputs for complex forms.

### TypeScript
- Strict mode always (`"strict": true` in tsconfig).
- No `any`. Use `unknown` and narrow it.
- Props interfaces named `<ComponentName>Props`. Always explicitly type them.
- Use `type` for unions/intersections, `interface` for object shapes.

```tsx
// ✅
interface ButtonProps {
  label: string;
  variant?: 'primary' | 'secondary' | 'ghost';
  onClick?: () => void;
  disabled?: boolean;
}

// ❌
const Button = (props: any) => { ... }
```

---

## 3. Tailwind CSS — How To Use It

### Core Rules
- **Utility-first.** No custom CSS files unless absolutely unavoidable.
- Use `cn()` (from `clsx` + `tailwind-merge`) for conditional classes. Never
  string-concatenate class names.
- Extract repeated class groups into component variants using `cva`
  (`class-variance-authority`).

```tsx
// ✅ Using cn()
import { cn } from '@/lib/utils';

<div className={cn(
  'flex items-center gap-2 rounded-lg p-4',
  isActive && 'bg-blue-50 border border-blue-200',
  isDisabled && 'opacity-50 cursor-not-allowed'
)} />

// ✅ Using cva for variants
import { cva } from 'class-variance-authority';

const buttonVariants = cva(
  'inline-flex items-center justify-center rounded-md font-medium transition-colors',
  {
    variants: {
      variant: {
        primary: 'bg-blue-600 text-white hover:bg-blue-700',
        secondary: 'bg-gray-100 text-gray-900 hover:bg-gray-200',
        ghost: 'hover:bg-gray-100 text-gray-700',
      },
      size: {
        sm: 'h-8 px-3 text-sm',
        md: 'h-10 px-4 text-base',
        lg: 'h-12 px-6 text-lg',
      },
    },
    defaultVariants: { variant: 'primary', size: 'md' },
  }
);
```

### Design Tokens
Always define these in `tailwind.config.ts` — never hardcode raw hex values
or arbitrary Tailwind values (`text-[#3b82f6]`) unless there is no token equivalent.

```ts
// tailwind.config.ts
theme: {
  extend: {
    colors: {
      brand: { ... },
      surface: { ... },
    },
    fontFamily: { ... },
    borderRadius: { ... },
    spacing: { ... },
  }
}
```

### Tailwind 4.x Notes
- Use CSS-first config (`@theme` in CSS) where applicable.
- `@apply` is discouraged except in base layer resets.
- Prefer `gap-*` over `space-*` for flex/grid children.

---

## 4. Responsive Design — Non-Negotiable

**Mobile-first always.** Write base styles for mobile, override for larger screens.

```tsx
// ✅ Mobile first
<div className="flex flex-col gap-4 md:flex-row md:gap-8 lg:gap-12" />

// ❌ Desktop first (wrong)
<div className="flex flex-row gap-12 sm:flex-col sm:gap-4" />
```

### Breakpoint Strategy

| Prefix | Min-width | Use for           |
|--------|-----------|-------------------|
| (none) | 0px       | Mobile (default)  |
| `sm:`  | 640px     | Large phones      |
| `md:`  | 768px     | Tablets           |
| `lg:`  | 1024px    | Laptops           |
| `xl:`  | 1280px    | Desktops          |
| `2xl:` | 1536px    | Wide screens      |

### Layout Patterns
- Use **CSS Grid** for page layouts and two-dimensional arrangements.
- Use **Flexbox** for one-dimensional arrangements (rows or columns).
- Never use fixed pixel widths on containers. Use `max-w-*` + `w-full`.
- Images: always use `next/image` with `sizes` prop, or native `<img>` with
  `srcset`. Never unconstrained `<img>` tags.
- Test every layout at 375px (iPhone SE), 768px (tablet), and 1440px (desktop).

### Touch Targets
- Minimum 44×44px tap target for all interactive elements (WCAG 2.5.5).
- Use `min-h-11 min-w-11` (44px) as a baseline.

---

## 5. Accessibility — WCAG 2.1 AA Required

Accessibility is not optional. Every component must be AA compliant before it
is considered done.

### Semantic HTML First
Use the right element for the job. ARIA is a last resort, not a shortcut.

```tsx
// ✅ Semantic
<button onClick={handleSubmit}>Submit</button>
<nav aria-label="Main navigation">...</nav>
<main>...</main>
<article>...</article>

// ❌ Div soup
<div onClick={handleSubmit} className="cursor-pointer">Submit</div>
```

### Required for Every Interactive Element
- Visible focus indicator (`focus-visible:ring-2 focus-visible:ring-blue-500`)
- Keyboard operability (Tab, Enter, Space, Arrow keys where applicable)
- `aria-label` or visible text label
- Disabled state conveyed via `aria-disabled` AND `disabled` attribute

### Color & Contrast
- Text on background: minimum **4.5:1** contrast ratio (AA)
- Large text (18px+ or 14px+ bold): minimum **3:1**
- UI components and graphical objects: minimum **3:1**
- Never use color alone to convey information

### Forms
```tsx
// ✅ Every input needs a label
<label htmlFor="email">Email address</label>
<input
  id="email"
  type="email"
  aria-required="true"
  aria-describedby="email-error"
/>
{error && (
  <p id="email-error" role="alert" className="text-red-600 text-sm">
    {error}
  </p>
)}
```

### Images
```tsx
// ✅ Meaningful image
<img src={photo} alt="Profile photo of Jane Doe" />

// ✅ Decorative image
<img src={divider} alt="" role="presentation" />
```

### Dynamic Content
- Use `aria-live="polite"` for status updates, `aria-live="assertive"` for errors.
- Modals/dialogs: trap focus, restore focus on close, `role="dialog"`,
  `aria-modal="true"`, `aria-labelledby`.
- Loading states: `aria-busy="true"` on the container being loaded.

### Checklist Before Marking a Component Done
- [ ] Keyboard navigable (Tab through all controls)
- [ ] Screen reader announces content correctly
- [ ] Focus indicators visible
- [ ] Color contrast passes
- [ ] No content only accessible by hover
- [ ] Motion respects `prefers-reduced-motion`

```tsx
// Always respect reduced motion
<div className="transition-transform motion-reduce:transition-none" />
```

---

## 6. CSS Patterns & Modern Best Practices

### CSS Custom Properties (Variables)
Always define design tokens as CSS variables in `:root`. Tailwind tokens should
map to these.

```css
:root {
  --color-brand-500: #3b82f6;
  --radius-md: 0.5rem;
  --shadow-card: 0 1px 3px rgb(0 0 0 / 0.1);
}
```

### Modern CSS to Use
- `container queries` (`@container`) for component-level responsiveness
- `CSS Grid subgrid` for aligned nested grids
- `logical properties` (`margin-inline`, `padding-block`) for i18n-safe layouts
- `clamp()` for fluid typography: `font-size: clamp(1rem, 2.5vw, 1.5rem)`
- `:has()` selector for parent-based styling
- `@layer` for cascade management

### What to Avoid
- `!important` (almost always a code smell)
- Negative margins (use gap instead)
- Fixed pixel heights on text containers
- `position: absolute` for layout (use Grid/Flex)
- Vendor prefixes (handled by PostCSS/autoprefixer)

---

## 7. File & Folder Structure

```
/src
  /app              ← Next.js App Router pages
  /components
    /ui             ← Primitive components (Button, Input, Modal)
    /features       ← Feature-specific components (UserCard, ProductGrid)
    /layouts        ← Layout wrappers (PageLayout, DashboardLayout)
  /hooks            ← Custom React hooks
  /lib
    utils.ts        ← cn(), formatters, helpers
    validations.ts  ← Zod schemas
  /types            ← Shared TypeScript types
  /styles
    globals.css     ← Tailwind base + CSS variables
/tests
  /unit             ← Component unit tests (*.test.tsx)
  /functional       ← User-flow tests (*.spec.tsx)
/e2e                ← Playwright E2E tests (*.spec.ts)
```

---

## 8. Testing — Required for All Work

**No component ships without tests.** This is not optional.

### Unit Tests (Vitest + React Testing Library)

Every component needs a `*.test.tsx` file covering:
1. Renders without crashing
2. Renders the correct content given props
3. User interactions fire the right callbacks
4. Edge cases (empty state, loading, error)
5. Accessibility (axe audit)

```tsx
// UserCard.test.tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { axe, toHaveNoViolations } from 'jest-axe';
import { UserCard } from './UserCard';

expect.extend(toHaveNoViolations);

describe('UserCard', () => {
  const defaultProps = {
    name: 'Armando',
    role: 'Engineer',
  };

  it('renders name and role', () => {
    render(<UserCard {...defaultProps} />);
    expect(screen.getByText('Armando')).toBeInTheDocument();
    expect(screen.getByText('Engineer')).toBeInTheDocument();
  });

  it('calls onEdit when edit button is clicked', async () => {
    const onEdit = vi.fn();
    render(<UserCard {...defaultProps} onEdit={onEdit} />);
    await userEvent.click(screen.getByRole('button', { name: /edit/i }));
    expect(onEdit).toHaveBeenCalledOnce();
  });

  it('passes accessibility audit', async () => {
    const { container } = render(<UserCard {...defaultProps} />);
    expect(await axe(container)).toHaveNoViolations();
  });

  it('renders empty state when no role provided', () => {
    render(<UserCard name="Armando" />);
    expect(screen.queryByTestId('role-label')).not.toBeInTheDocument();
  });
});
```

### Functional Tests (React Testing Library — User Flows)

Test complete user journeys within a feature. Think "a real user does X, then Y,
then sees Z."

```tsx
// checkout-flow.spec.tsx
it('user can add item to cart and proceed to checkout', async () => {
  const user = userEvent.setup();
  render(<ProductPage product={mockProduct} />);

  await user.click(screen.getByRole('button', { name: /add to cart/i }));
  expect(screen.getByRole('status')).toHaveTextContent('1 item in cart');

  await user.click(screen.getByRole('link', { name: /view cart/i }));
  expect(screen.getByRole('heading', { name: /your cart/i })).toBeInTheDocument();
});
```

### Testing Rules
- **Query priority**: `getByRole` > `getByLabelText` > `getByText` > `getByTestId`
- Never query by class name or element type (`getByClassName`, `querySelector`)
- Use `userEvent` over `fireEvent` — it simulates real browser behavior
- Mock at the network boundary (MSW), not at the module level
- Each test must be independent — no shared mutable state between tests
- Test behavior, not implementation. Never test internal state directly.

### Running Tests
```bash
npm run test          # vitest watch mode
npm run test:run      # vitest single run (CI)
npm run test:coverage # coverage report
npm run test:e2e      # playwright
```

### Coverage Minimums
| Type       | Minimum |
|------------|---------|
| Statements | 80%     |
| Branches   | 75%     |
| Functions  | 80%     |
| Lines      | 80%     |

---

## 9. Performance Baselines

- **Core Web Vitals targets**: LCP < 2.5s, CLS < 0.1, INP < 200ms
- Lazy load below-the-fold components with `React.lazy` + `Suspense`
- Memoize expensive computations with `useMemo`. Memoize stable callbacks
  passed to children with `useCallback`.
- Images: WebP/AVIF format, correct `sizes`, lazy load with `loading="lazy"`
- Bundle: no component should import an entire library. Use named imports.

```tsx
// ✅
import { format } from 'date-fns/format';

// ❌
import * as dateFns from 'date-fns';
```

---

## 10. Component Completion Checklist

Before marking any component or feature done, verify ALL of the following:

### Code Quality
- [ ] TypeScript strict — zero `any`, zero type errors
- [ ] No console.log statements
- [ ] No hardcoded strings that should be props or constants
- [ ] No magic numbers — use named constants

### Responsive
- [ ] Works at 375px (mobile)
- [ ] Works at 768px (tablet)
- [ ] Works at 1440px (desktop)
- [ ] No horizontal scroll at any breakpoint

### Accessibility
- [ ] All interactive elements keyboard accessible
- [ ] Focus indicators visible
- [ ] Color contrast passes AA
- [ ] Screen reader tested (or axe audit passes)
- [ ] Reduced motion respected

### Tests
- [ ] Unit test file exists (`*.test.tsx`)
- [ ] Functional test covers primary user flow
- [ ] Axe accessibility test passes
- [ ] Coverage meets minimums
- [ ] All tests pass (`npm run test:run`)

### Review
- [ ] No unused imports
- [ ] Component is self-contained (no implicit global dependencies)
- [ ] Props are documented with TypeScript types
- [ ] Edge cases handled (loading, error, empty)
