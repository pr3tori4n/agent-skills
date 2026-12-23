# Bundle size

How to keep JavaScript that isn't needed for the first paint out of the initial bundle. Applies to any React app. Each rule shows the plain React form and, where Next.js has its own API, the Next.js form.

## Load heavy components on demand

A large component that isn't needed for the first paint, such as a chart, an editor, or a map, still adds to the page's JavaScript when it's imported normally. Load it separately so it ships in its own chunk, and give it a fallback the same size as the content.

**Plain React:**

```tsx
const SalesChart = lazy(() => import('./SalesChart'))

{showChart ? (
  <Suspense fallback={<ChartSkeleton />}>
    <SalesChart data={sales} />
  </Suspense>
) : null}
```

`lazy` needs a default export. For a named export, map it: `lazy(() => import('./SalesChart').then((m) => ({ default: m.SalesChart })))`.

**Next.js:**

```tsx
const ImageEditor = dynamic(() => import('./ImageEditor'), {
  loading: () => <EditorSkeleton />,
})
```

Add `ssr: false` only when the component can't render on the server, and only inside a Client Component.

A chunk can fail to load, for example after a deploy or on a bad connection. Put an error boundary around lazy content that matters.

Adapted from [bundle-dynamic-imports](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28quality%29/react-best-practices/rules/bundle-dynamic-imports.md).

## Load modules only when their feature is used

When a feature runs only after a user action, such as exporting a CSV or opening an upload dialog, import its library inside the handler. Users who never use the feature never download it.

```tsx
async function handleExport() {
  const { exportToCsv } = await import('./export-csv')
  exportToCsv(rows)
}
```

Adapted from [bundle-conditional](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28quality%29/react-best-practices/rules/bundle-conditional.md).

## Preload on a signal of intent

Start the download when the user shows intent, such as hovering or focusing the control, so the click doesn't wait on the network.

```tsx
const preloadExport = () => void import('./export-csv')

<button onPointerEnter={preloadExport} onFocus={preloadExport} onClick={handleExport}>
  Export
</button>
```

Adapted from [bundle-preload](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28quality%29/react-best-practices/rules/bundle-preload.md).

## Load third-party scripts after the page is interactive

Analytics, chat widgets, and tag managers compete with your own code for the main thread. Load them after the page is interactive.

- **Next.js:** `next/script` with `strategy="afterInteractive"` or `"lazyOnload"`, or the official `@next/third-parties` component when one exists.
- **Plain React:** add the script with `async` or `defer`, or insert it from an effect after mount, or when the browser is idle.

```tsx
<Script src="https://example.com/analytics.js" strategy="lazyOnload" />
```

Adapted from [bundle-defer-third-party](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28quality%29/react-best-practices/rules/bundle-defer-third-party.md).

## Import from large third-party barrels by direct path

Some packages export thousands of modules from one entry file, such as icon libraries and utility collections. Importing one name can make the bundler process all of them, and some bundlers can't remove the unused ones. Import the specific module when the package supports it.

In Next.js, list the package in `optimizePackageImports` in `next.config` instead, so Next.js rewrites the imports for you. Several popular packages, including `lucide-react`, are optimized by default.

This applies to large third-party packages. The project's own barrel files, such as an `index.ts` that defines a module's public API, follow the project's conventions.

Adapted from [bundle-barrel-imports](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28quality%29/react-best-practices/rules/bundle-barrel-imports.md). The original advises against barrel files in general; this version limits the rule to large third-party barrels.
