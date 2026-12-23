---
name: react-nextjs
description: Use when writing, reviewing, or refactoring React components and hooks or Next.js App Router code. For choosing or styling a project's component library use the design-system skill, and for building from a Figma design use figma-to-react.
---

# React and Next.js

Rules for React components, hooks, and Next.js code. Topics run from the most React-specific to general web platform concerns. Each section lists the rules to apply every time and links to a reference file with reasons and examples.

## Project rules come first

When this skill conflicts with the project's `AGENTS.md` or `CLAUDE.md`, follow the project file. Say which rule you followed and why.

Before you apply a rule, read `package.json` and skip what doesn't apply:

- No `next` dependency: skip Next.js App Router and the server action parts of Forms and actions. In Server components and data, apply only the client cache and parallel request rules.
- Next.js with a `pages/` directory and no `app/` directory: skip Next.js App Router. In Server components and data, apply only the client cache and parallel request rules.
- React below 19.2: use the ref pattern instead of `useEffectEvent`, and conditional rendering instead of `<Activity>`.
- React below 19: render `<Context.Provider value>` instead of `<Context value>`, use `forwardRef` and `useContext` instead of ref as a prop and `use()`, don't pass async functions to `startTransition`, and skip `useActionState`, `useOptimistic`, and `useFormStatus`.
- Next.js below 15: `params` and `searchParams` are plain objects, not Promises.
- Examples use TanStack Query and Zustand. When the project uses other libraries, apply the rule with those libraries. Don't add a dependency to follow an example.

## Composition

- Give each component one job. Export one component per file and name the file after it. The parts of a compound component can share a file.
- Don't add boolean props to switch behavior. Compose instead: compound components, explicit variant components, or `children`.
- Prefer `children` over `renderX` props.
- In React 19, pass `ref` as a normal prop instead of using `forwardRef`, and read context with `use()`.
- Extend native element props with `ComponentProps<'button'>`. Model modes with a discriminated union, not several booleans.

Details: [references/composition.md](references/composition.md)

## State

- Keep state in the component that uses it. When a few nearby components share it, lift it to their closest common parent. Use a store with selectors when the components are far apart or updates are frequent. If the project has no store library, propose one instead of adding it.
- Use context only for values that rarely change, such as auth, theme, or a compound component's internals.
- Derive values during render. Don't copy props or other state into state.
- Keep one source of truth for each piece of UI state. One flag drives both the ARIA attributes and the styling.
- Use functional updates when the next state depends on the previous one. Pass a function to `useState` for an expensive initial value.

Details: [references/state.md](references/state.md)

## Effects

- Use an effect only to synchronize with something outside React: a subscription, a browser API, a third-party widget. Clean it up.
- Don't use an effect to derive state, to reset state when a prop changes (use `key`), to fetch data, to notify a parent, or to chain state updates. Handle user actions in event handlers.
- Fetch through the project's server-state cache. If the project has none, an effect fetch with a race guard is the fallback; suggest a cache library rather than adding one.
- Guard async work in effects against races with an `AbortController` or an ignore flag.
- To read the latest props in an effect without re-running it, use `useEffectEvent`. Don't wrap the callback in `useCallback` to stabilize it.
- Subscribe to external stores with `useSyncExternalStore`.

Details: [references/effects.md](references/effects.md)

## Rendering and memoization

- Don't memoize cheap work. A simple expression with a primitive result needs no `useMemo`.
- Memoize when reading the code shows real cost: a loop or sort over a large collection, a large subtree that re-renders with unchanged props, or a value passed to a memoized child. For an effect that re-runs too often, depend on primitives or use `useEffectEvent` before reaching for `useMemo`.
- Move expensive work into a `memo()` child so early returns, such as a loading state, skip it. Hoist object, array, and function defaults to module constants when they feed a hook's dependencies or a memoized child.
- When the project enables React Compiler, skip manual memoization.
- Keep fast-changing state low in the tree. Subscribe to store slices, not whole stores.
- Mark non-urgent updates with `startTransition`. Use a ternary, not `&&`, when the left side can be `0` or `NaN`.

Details: [references/rendering-and-memo.md](references/rendering-and-memo.md)

## Bundle size

- Load heavy components that aren't needed for the first paint on demand: `React.lazy` with Suspense, or `next/dynamic` in Next.js.
- Import a library used only after a user action inside the handler, and start the download on hover or focus.
- Load third-party scripts after the page is interactive.
- Import from large third-party barrels, such as icon libraries, by direct path, or use `optimizePackageImports` in Next.js.

Details: [references/bundle.md](references/bundle.md)

## Hydration

- The server render and the first client render must produce the same output.
- Don't read the clock, locale, random values, `window`, or browser storage during render on code that also renders on the server.
- Remove a mismatch rather than suppress it. Use `suppressHydrationWarning` only for one unavoidable text node, such as a timestamp.

Details: [references/hydration.md](references/hydration.md)

## Server components and data

- Fetch initial data on the server and pass serializable props. Don't fetch it again on the client.
- Give server data one owner on the client, such as the query cache. Don't keep extra copies in component state.
- Start independent requests together with `Promise.all`. Move each `await` into the branch that needs it.
- Keep server-only code out of the client bundle with `import 'server-only'`. Pass Server Components to Client Components as `children`.
- Authenticate and authorize inside every server action and route handler.
- Never put per-user data in a cache shared across requests.

Details: [references/server-data.md](references/server-data.md)

## Next.js App Router

- Keep route files thin. They compose feature components.
- Give every async view a loading, empty, and error state. Use `loading.tsx`, `error.tsx`, and `not-found.tsx` at the route level, and Suspense for parts of a page.
- Call `notFound()` and `redirect()` before rendering, outside `try` blocks.

Details: [references/app-router.md](references/app-router.md)

## Forms and actions

- Read pending state from the form action or mutation, and disable the submit button while it's pending.
- Validate where the data is written: in the server action when the Next.js server writes it, or in the backend API when a separate service does. Follow the project's conventions. Return field errors and show them next to their fields with `aria-invalid` and `aria-describedby`.
- Show a value as saved only after the server confirms it. Use `useOptimistic` for a visible pending value.

Details: [references/forms-actions.md](references/forms-actions.md)

## Web platform

### Observers and browser APIs

- Observe the element whose size or content actually changes. Disconnect observers in cleanup.
- Create observers and read browser APIs only in the browser, in effects or event handlers.
- Give a scrollable region a keyboard tab stop.

Details: [references/web/observers.md](references/web/observers.md)

### URL state

- Put filters, tabs, sort, and pagination in search params when a user would share, bookmark, or reload them. Keep the rest in component or store state.

Details: [references/web/url-state.md](references/web/url-state.md)

### i18n and formatting

- Don't hardcode user-facing copy in a project that has an i18n library. Handle plurals through the library.
- Format numbers, currency, and dates with `Intl` and an explicit locale and time zone, so the server and client agree.

Details: [references/web/i18n.md](references/web/i18n.md)

### Accessibility

- Give icon-only controls an accessible name. Return focus to the trigger when a dialog closes. Announce async results in a live region.

Details: [references/web/accessibility.md](references/web/accessibility.md)

## Sources

Some rules are adapted from Vercel's react-best-practices and react-composition-patterns skills (MIT), via [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills).
