# ADR 0001: CSS Modules instead of Tailwind CSS

- **Status:** Accepted
- **Date:** 2026-12-18
- **Decision makers:** Angela Parga
- **Supersedes:** the choice of Tailwind CSS + shadcn/ui in the technical document (section "Tech stack and costs")

## Context

The app is built with Next.js 16 (App Router, React Server Components) and is used from both phone and computer. `create-next-app` set up Tailwind CSS by default, and the technical document proposed Tailwind + shadcn/ui.

We need a styling approach that:

1. Keeps components readable: the JSX should show structure and logic, not dozens of utility classes.
2. Allows reusing styles and keeping a consistent visual identity (colors, spacing, typography).
3. Works with React Server Components without adding JavaScript to the browser.
4. Costs 0 USD and doesn't add hard-to-maintain pieces for a team of one or two people.

I'm already proficient with CSS Modules and find that Tailwind classes create visual noise and make components harder to read.

## Options considered

| Option | Pros | Cons |
|---|---|---|
| **CSS Modules + CSS variables** (chosen) | Built into Next.js with nothing to install; locally scoped classes (no name collisions); standard CSS; zero JavaScript in the browser; clean JSX | `.module.css` files must be created and named; class names are not type-checked |
| Tailwind CSS + shadcn/ui | Very fast for prototyping; shadcn ships ready-made, accessible components | Long class lists inside the JSX (what Angela wants to avoid); shadcn depends on Tailwind |
| vanilla-extract | Styles written in TypeScript with types; zero runtime | Different syntax and an extra build step; more learning curve with no clear gain for this app |
| Panda CSS | Design tokens and types; zero runtime | Extra tool and code generator; looks similar to Tailwind in the JSX |
| Runtime CSS-in-JS (styled-components, Emotion) | Styles live next to the component | Requires client components with RSC; adds JavaScript and render cost |

## Decision

Use **CSS Modules** (`Component.module.css` next to each component) as the primary way to style the app, with these rules:

- **Design tokens as CSS variables** (`--color-*`, `--space-*`, `--radius-*`, `--font-*`) defined once in `src/app/globals.css`. Modules use `var(--...)`, never loose color or spacing values.
- **`globals.css` holds only tokens that describe a role** (`--color-surface`, `--color-foreground-muted`, `--space-4`), not a component. Values specific to one component (a button's hover color, a logo filter) are custom properties local to that component's module (for example `--hover-background` in `Button.module.css`), with their dark-mode overrides in the same file. A value is promoted to `globals.css` only when a second component needs it.
- **Units:** use `rem` for anything that should scale with the user's font size (type, spacing, element sizes, max widths, breakpoints) and `em` for values relative to the element's own font size (`letter-spacing`, icon-sized padding). Use `px` only for fine details that must not scale: borders, outlines, shadows, and the `9999px` radius used for fully rounded shapes. Don't mix both for the same kind of dimension (for example, a width in `rem` and its height in `px`).
- **`globals.css` only** for the reset, tokens, and base element styles (`body`, `a`, `h1`...). No global component classes.
- **Reuse through components**, not shared classes: a `Button` with its own `Button.module.css` is reused across the app. For variants, combine module classes based on props.
- **Complex, interactive components** (dialogs, menus, selects, tooltips) are built on **unstyled accessible primitives** (Base UI or Radix Primitives) and styled with CSS Modules. One of the two will be chosen in its own ADR when the first component that needs it appears.
- **Mobile-first design** with media queries in each module.

## Consequences

**Positive**

- Components stay readable: `className={styles.card}` instead of a list of utilities.
- There are no styling dependencies to install or update; Tailwind is removed from the project.
- Compatible with Server Components and adds no extra JavaScript to the browser, which helps on phones.
- Changing the theme (for example, dark mode) is done by changing CSS variables in a single place.

**Negative, and how they are mitigated**

- We don't get shadcn/ui's ready-made components: mitigated with unstyled primitives for accessibility and our own `src/components/ui/` folder.
- Class names are not validated by TypeScript (a misspelled `styles.crad` yields `undefined` without an error): a CSS Modules type plugin can be added later if this becomes a problem.
- More files per component: accepted in exchange for readability.

## Actions

- Remove `tailwindcss` and `@tailwindcss/turbopack` from `package.json`.
- Remove the `turbopack.rules["*.css"]` rule from `next.config.ts`.
- Remove `@import "tailwindcss"` from `globals.css` and define the initial tokens.
- Rewrite `src/app/page.tsx` with `page.module.css`.
- Update the technical document to point to this ADR.
