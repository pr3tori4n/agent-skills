---
name: design-system
description: Use when implementing or modifying UI in a BaT React application that uses @bringatrailer-dev/bat-common-react, including screens, forms, dialogs, and existing components.
---

# BaT React design system

## Source of truth

Implement UI against the version of `@bringatrailer-dev/bat-common-react` installed in the current application. Use its public exports, types, and styles. Check `package.json` and the lockfile to confirm the expected version. Look for usage examples in the current application.

Use a local `bat-common-react` clone only when changing shared components. Its location depends on the developer's setup. Follow the library's `AGENTS.md` for that work.

## Component selection

1. Identify the behavior and accessibility requirements, then check `@bringatrailer-dev/bat-common-react/component-manifest.json` for the components the installed version exports. Fall back to discovering components in the distribution if you can't find a manifest file.
2. Confirm supported props, variants, and defaults. Working in this application, read the package's bundled type declarations at `node_modules/@bringatrailer-dev/bat-common-react/dist/index.d.mts`, and read usage from existing call sites in the application. Working in a `bat-common-react` clone, read the `source` and `stories` files the manifest names for that component.
3. Review existing usage in the current application and any examples shipped with the installed package.
4. Prefer composing existing components when no single component covers the layout. Preserve the intended behavior and accessibility.
5. Import shared components from `@bringatrailer-dev/bat-common-react`. If a component or variant is still missing, follow the steps below before creating a replacement.

## Styling

- Use supported component variants for appearance and shared BaT tokens and Tailwind utilities for styling and layout.
- Look up tokens in the installed stylesheet imported by `src/styles/globals.css` and utilities in the preset used by `tailwind.config.js`. Choose the token by design role. Treat design annotations as reference material.
- A `className` passed to a shared component merges last and silently wins over the component's own classes. Do not override styling that belongs to the component's internals, such as border, background, padding, gap, radius, shadow, text color, or text size, without asking first and explaining why its supported props and tokens cannot express the need.
- Never restate a component's default classes. Read the component's own defaults before adding a utility, and leave it out when the default already matches.
- Follow the current application's `AGENTS.md` for new tokens, style overrides, and app-only layout exceptions.

## Missing components or variants

1. Identify the missing functionality and confirm the installed package lacks it. Use the component manifest, if available.
2. Check whether existing components can be composed to provide it.
3. Check for a matching component in the application's local UI library and in shadcn/ui. Report the gap, the closest supported option, and any matching shadcn/ui component.
   State what the installed component supports and how it differs from the design. Name any matching shadcn/ui component and what it covers before proposing custom work.
4. Ask how to proceed before building a replacement or changing the shared library. Where applicable, offer to add the shadcn/ui component to `bat-common-react`, add it directly to the application, or build a custom component when composition and shadcn/ui cannot meet the need. Recommend shared ownership for a reusable primitive and application ownership for feature-specific behavior.
   For minor visual differences, recommend using the shared component as shipped. For material gaps, compare viable options such as using it as shipped, changing the shared library, seeking approval for a scoped override, or building an app-only component.
