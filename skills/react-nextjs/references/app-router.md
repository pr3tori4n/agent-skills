# Next.js App Router

Route files and async view states. Applies to Next.js App Router projects (an `app/` directory). Check the installed `next` version: async `params` and `searchParams` need Next.js 15 or later, and `proxy.ts` needs Next.js 16 or later.

## Keep route files thin

A `page.tsx` or `layout.tsx` fetches the route's data and composes feature components. Business logic, data mapping, and UI belong in feature code that the route imports. A route owns only what is specific to its URL: reading `params`, choosing what to render, and calling `notFound()` or `redirect()`.

## Give every async view a loading, empty, and error state

Each view that waits on data needs three states besides success. Decide where each one lives:

| State | Route level | Inside a page |
|---|---|---|
| Loading | `loading.tsx`, which wraps the page in Suspense | A `<Suspense fallback={...}>` around the slow section |
| Error | `error.tsx`, a Client Component that receives `error` and `reset` | An error boundary around the section, or the query's `error` state |
| Not found | `notFound()` in the page, rendered by `not-found.tsx` | Not applicable |
| Empty | Not applicable | The component checks for no results and renders an empty message |

- Place `loading.tsx` and `error.tsx` at the level whose UI they replace. A file in a parent segment covers all child routes that don't have their own.
- `error.tsx` doesn't catch errors in the `layout.tsx` of the same segment. Put one in the parent segment, or use `global-error.tsx` for the root layout.
- Make fallbacks the same size as the content they replace, so the page doesn't shift when data arrives.
- In a Client Component, use Suspense when the data source suspends. Use the `isPending` or `isLoading` flag from the query or transition when it doesn't. Don't add a separate loading flag in state.

## Use notFound and redirect for control flow

Call `notFound()` when the resource doesn't exist and `redirect()` when the user belongs elsewhere, such as the sign-in page. Both throw, so code after them doesn't run. Call them before rendering, not inside a `try` block that would catch them.

```tsx
export default async function ListingPage({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params
  const listing = await getListing(id)
  if (!listing) notFound()
  return <ListingView listing={listing} />
}
```

## Await params and searchParams

In Next.js 15 and later, `params` is a Promise in pages, layouts, route handlers, and `generateMetadata`, and `searchParams` is a Promise in pages and `generateMetadata`. Layouts don't receive `searchParams`. Route handlers receive `params` in their second argument and read search params from the request URL. Await them in Server Components. In Client Components, use `use(params)` or the `useParams()` and `useSearchParams()` hooks.

## Put request interception in proxy.ts

Next.js 16 renamed `middleware.ts` to `proxy.ts` and the exported `middleware` function to `proxy`. Rename both. Use it for redirects, rewrites, and setting headers based on the request. Keep it fast: it runs before every matched request. Don't fetch page data or do the authorization check for a specific resource there; do those in the page or action, which also protects against requests that skip the proxy.
