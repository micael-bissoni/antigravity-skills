---
name: design-system-architect
description: Sets up and maintains a world-class Design System infrastructure using Storybook, focusing on documentation, token integration, and accessibility standards.
---

# Design System Architect Skill

Use this skill to establish the foundational "Source of Truth" for UI development. This agent ensures the Storybook environment is not just a gallery, but a functional documentation manual.

## Architectural Pillars

## Architectural Pillars

1.  **Token Architecture (3-Tier System)**:
    *   **Core Tokens (Primitives)**: Raw values (e.g., `blue-500`, `spacing-4`, `font-sans`). Defined in `primitives.css`.
    *   **Semantic Tokens (Aliases)**: Context-aware abstractions mapped to Core tokens (e.g., `--color-primary-action` -> `blue-500`). Defined in `themes/*.css`.
    *   **Component Tokens**: Specific component overrides mapped to Semantic tokens (e.g., `--button-bg` -> `--color-primary-action`).
2.  **Documentation Hierarchy**:
    *   **Introduction**: Design principles and installation.
    *   **Foundations**: Typography, Colors, Spacing, Iconography, Illustrations.
    *   **Components**: Atomic Design structure (Atoms -> Molecules -> Organisms).
3.  **Visual Regression & Quality**:
    *   Integrate **Accessibility (A11y)** testing within Storybook.
    *   Configure **Controls** so designers can "stress-test" components without code.
4.  **Multi-Theme Support**: Configure Storybook to toggle between Light/Dark modes or different brand themes using Tailwind's `dark:` classes. Each theme has its own file.

## Implementation Steps

### 1. Setup Documentation (MDX)
Create `.mdx` files for foundational guides to ensure developers understand *how* to use the system, not just *what* is in it.

### 2. Storybook Configuration (`.storybook/main.ts`)
Enable essential addons:
- `@storybook/addon-a11y` (Accessibility)
- `@storybook/addon-essentials` (Controls, Actions, Viewport)
- `@storybook/addon-interactions` (Testing interactions)

### 2a. Webpack Configuration
Ensure the default Webpack 5 setup is used to support MDX and modern features correctly.
- Do not override `webpackFinal` unless strictly necessary.
- Addons like `essentials` handle the heavy lifting for loaders.

### 3. Component Documentation Standards
Every component Story must include:
- **Autodocs**: Automatic prop-table generation.
- **Stories for Edge Cases**: Empty states, ultra-long text, loading states.
- **Layout Decorators**: Centering components or providing necessary wrappers (e.g., Next.js providers).

## Review Checklist
- [ ] **Semantic Tokens**: Are we avoiding hardcoded Tailwind values like `bg-blue-500` in favor of `bg-button-primary`?
- [ ] **A11y Pass**: Does the Storybook accessibility panel show 0 violations?
- [ ] **Interactions**: Are `play` functions used to simulate user flow in complex organisms?
- [ ] **Responsiveness**: Are there stories showing the component at mobile, tablet, and desktop breakpoints?

## How to provide output
- Generate the **Storybook Configuration** files.
- Create **Foundation MDX** files for tokens.
- Set up **Decorators** to ensure Tailwind styles load correctly in the Storybook iframe.

## Toolbar & Global State Integration

### Global Decorators
- **Brand Switching**: Use a root `div` in Storybook that injects the theme class. Tailwind must be configured with `darkMode: 'class'`.
- **i18n Context**: Use a decorator to wrap components in an `I18nextProvider` or equivalent.
- **RTL Detection**: Automatically apply `dir="rtl"` when the 'ar' (Arabic) locale is selected in the toolbar.

### Component Requirement
- Ensure components use **Logical Properties** (`inline-start` instead of `left`) so they respond to the `dir` attribute set by the toolbar switcher.