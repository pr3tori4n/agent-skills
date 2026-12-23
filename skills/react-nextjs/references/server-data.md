# Server components and data

How to fetch data on the server, hand it to the client, and keep requests from waiting on each other. Next.js and React Server Components only. In a client-only React app, read only "Give server data one owner on the client" and "Start independent work together".

## Fetch initial data on the server

Fetch the data a page needs for its first render in a Server Component or route, and pass it to Client Components as props. The page renders with data, and the browser doesn't wait for JavaScript to load before it starts the request.

Keep data access in functions outside the component, such as `getListing(id)`, so the same function serves Server Components, route handlers, and server actions.

## Give server data one owner on the client

On the client, keep server data in one cache, such as TanStack Query. Seed it from the server result so the first client render reuses that data instead of fetching again. Components read from the cache. Don't copy server data into `useState` or a store by hand; a second copy goes stale when the cache refreshes.

```tsx
// page.tsx (Server Component)
export default async function ListingPage({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params
  const queryClient = new QueryClient()
  await queryClient.prefetchQuery({ queryKey: ['listing', id], queryFn: () => getListing(id) })
  return (
    <HydrationBoundary state={dehydrate(queryClient)}>
      <ListingDetails id={id} />
    </HydrationBoundary>
  )
}
```

Create a new query client per server request. A module-level client shares one user's data with the next request.

Two details make the handoff work:

- Set a default `staleTime` above zero on the browser's query client, such as 60 seconds. With the default of zero, the query refetches as soon as it mounts after hydration, which is the duplicate request this rule avoids.
- The client hook needs a `queryFn` the browser can call, such as a fetch to an API route, under the same query key. The server prefetch can use a server-only function; the client one can't.

The cache also deduplicates requests: several components that ask for the same key share one request. Don't add a second fetching layer for deduplication.

Adapted from [client-swr-dedup](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28quality%29/react-best-practices/rules/client-swr-dedup.md).

## Start independent work together

Awaiting each request before starting the next makes the total time the sum of all of them. Start independent requests together and await them as a group.

**Avoid:**

```tsx
const listing = await getListing(id)
const comments = await getComments(id)
```

**Prefer:**

```tsx
const [listing, comments] = await Promise.all([getListing(id), getComments(id)])
```

When one request depends on another, start the independent one first and chain the dependent one off its promise:

```tsx
const userPromise = getUser()
const configPromise = getConfig()
const profilePromise = userPromise.then((user) => getProfile(user.id))
const [user, config, profile] = await Promise.all([userPromise, configPromise, profilePromise])
```

Adapted from [async-parallel](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28quality%29/react-best-practices/rules/async-parallel.md), [async-dependencies](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28quality%29/react-best-practices/rules/async-dependencies.md), and [async-api-routes](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28quality%29/react-best-practices/rules/async-api-routes.md).

## Await only in the branch that needs the result

An `await` at the top of a function blocks every path, including early returns that don't use the result. Start the promise early and await it where it's used.

**Avoid:**

```tsx
const permissions = await getPermissions(userId)
if (!listing.isPublished) notFound()
if (!permissions.canEdit) redirect(`/listings/${listing.id}`)
```

**Prefer:**

```tsx
if (!listing.isPublished) notFound()
const permissions = await getPermissions(userId)
if (!permissions.canEdit) redirect(`/listings/${listing.id}`)
```

Adapted from [async-defer-await](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28quality%29/react-best-practices/rules/async-defer-await.md).

## Let sibling Server Components fetch in parallel

A Server Component that awaits before rendering its children delays every child's own fetch. Give each section its own async component so their fetches start together, and wrap slow sections in Suspense so the rest of the page streams first.

**Avoid:**

```tsx
export default async function Page() {
  const header = await getHeader()
  return (
    <>
      <Header data={header} />
      <Sidebar /> {/* starts fetching only after getHeader resolves */}
    </>
  )
}
```

**Prefer:**

```tsx
export default function Page() {
  return (
    <>
      <Header /> {/* async, fetches its own data */}
      <Suspense fallback={<SidebarSkeleton />}>
        <Sidebar />
      </Suspense>
    </>
  )
}
```

Adapted from [server-parallel-fetching](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28quality%29/react-best-practices/rules/server-parallel-fetching.md) and [async-suspense-boundaries](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28quality%29/react-best-practices/rules/async-suspense-boundaries.md).

## Deduplicate per-request calls with React.cache

When several Server Components in one request need the same data, such as the current user, wrap the data function in `cache()`. Calls with the same arguments in one request share one result. The cache resets for each request, so it's safe for per-user data.

```ts
import { cache } from 'react'

export const getCurrentUser = cache(async () => {
  const session = await auth()
  return session ? getUser(session.userId) : null
})
```

Adapted from [server-cache-react](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28quality%29/react-best-practices/rules/server-cache-react.md).

## Never put per-user data in a cache shared across requests

A module-level cache, such as an LRU cache, lives as long as the server process and serves every user. Use one only for data that's the same for every viewer, such as a public catalog or configuration, and give entries a short time to live. Never cache data that depends on who is asking, and never cache the result of an authorization check. If a framework cache is available, such as Next.js data caching with revalidation tags or `'use cache'`, prefer it to a hand-rolled cache. The same rule applies: framework caches are also shared across requests, so keep per-user data out of them.

Adapted from [server-cache-lru](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28quality%29/react-best-practices/rules/server-cache-lru.md). The original example caches users by ID; this version limits cross-request caches to data that doesn't vary by viewer.

## Send Client Components only the data they render

Everything passed from a Server Component to a Client Component is serialized into the page. Pass the fields the client renders, not whole records. This also keeps private fields, such as emails or internal notes, out of the HTML.

**Avoid:**

```tsx
<SellerCard seller={seller} /> // full record, including private fields
```

**Prefer:**

```tsx
<SellerCard name={seller.name} avatarUrl={seller.avatarUrl} memberSince={seller.createdAt} />
```

Serialization deduplicates by reference. Passing `items` and `items.toSorted()` sends the data twice. Pass it once and sort on the client.

Adapted from [server-serialization](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28quality%29/react-best-practices/rules/server-serialization.md) and [server-dedup-props](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28quality%29/react-best-practices/rules/server-dedup-props.md).

## Keep server-only code out of the client bundle

Add `import 'server-only'` to modules that read secrets, call the database, or use server-only APIs. A Client Component that imports one, directly or through another module, then fails at build time instead of shipping the code to the browser. Use `import 'client-only'` for the reverse.

Put `'use client'` only on the components that need state, effects, or browser APIs, as low in the tree as possible. Everything a Client Component imports becomes client code.

## Pass Server Components to Client Components as children

A Client Component can't import a Server Component, but it can render one passed as `children` or another prop. Compose them in a Server Component parent.

```tsx
// page.tsx (Server Component)
<CollapsiblePanel>
  <BidHistory listingId={id} /> {/* Server Component */}
</CollapsiblePanel>
```

## Authenticate inside every server action and route handler

A server action is a public HTTP endpoint. Anyone can call it with any arguments, whether or not your UI shows the button. Check the session and the user's permission for the specific resource inside the action, and validate every argument.

**Prefer:**

```ts
'use server'

export async function deleteComment(commentId: string) {
  const user = await getCurrentUser()
  if (!user) throw new Error('Not signed in')
  const comment = await getComment(commentId)
  if (comment.authorId !== user.id) throw new Error('Not allowed')
  await removeComment(commentId)
}
```

Adapted from [server-auth-actions](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28quality%29/react-best-practices/rules/server-auth-actions.md).

## Run non-blocking work after the response

Logging, analytics, and cache warming shouldn't delay the response. In Next.js 15.1 and later, schedule them with `after()`, which runs once the response is sent.

```ts
import { after } from 'next/server'

export async function POST(request: Request) {
  const bid = await placeBid(await request.json())
  after(() => logBidPlaced(bid))
  return Response.json(bid)
}
```

Adapted from [server-after-nonblocking](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28quality%29/react-best-practices/rules/server-after-nonblocking.md).
