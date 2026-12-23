# URL state and client persistence

Which state belongs in the URL, and how to store state in the browser. Read this when you add filters, tabs, sorting, pagination, or anything saved in `localStorage`.

## Put shareable state in search params

Ask: would a user expect this state to survive a reload, a shared link, or the back button? If yes, it belongs in the URL.

| Belongs in the URL | Stays in component or store state |
|---|---|
| Search query, filters, sort order | Whether a menu or tooltip is open |
| Active tab on a page people link to | Text typed but not yet submitted |
| Page number or cursor | Hover and focus state |
| Selected item when it has its own view | Drag position, animation state |

State kept only in memory is lost on reload, can't be shared, and breaks the back button. State put in the URL that doesn't need to be there clutters history and links.

## Treat the URL as the source of truth

Read the value from the URL and write changes back to it. Don't also copy it into component or store state, because the two copies drift when the user presses back or edits the address bar.

**Avoid:**

```tsx
const searchParams = useSearchParams()
const [sort, setSort] = useState(searchParams.get('sort') ?? 'ending-soon')
```

**Prefer:**

```tsx
const searchParams = useSearchParams()
const router = useRouter()
const pathname = usePathname()
const sort = searchParams.get('sort') ?? 'ending-soon'

function handleSortChange(next: string) {
  const params = new URLSearchParams(searchParams)
  params.set('sort', next)
  params.delete('page') // a new sort starts at page 1
  router.replace(`${pathname}?${params}`, { scroll: false })
}
```

The example uses Next.js hooks. The same applies with other routers or with `URLSearchParams` and the History API directly. In the Next.js App Router, wrap a component that calls `useSearchParams()` in a Suspense boundary on statically rendered routes, or the build fails.

## Choose push or replace on purpose

Use `push` when the user would expect the back button to return to the previous state, such as moving to the next page of results. Use `replace` for refinements they wouldn't step back through one by one, such as each keystroke in a search box. Debounce URL updates from text input.

## Validate values read from the URL

Anyone can edit the URL. Parse each param, fall back to a default for missing or invalid values, and never pass a raw param into a query or a redirect without checking it.

```ts
const SORTS = ['ending-soon', 'newest', 'price-asc'] as const
type Sort = (typeof SORTS)[number]

function parseSort(value: string | null): Sort {
  return SORTS.includes(value as Sort) ? (value as Sort) : 'ending-soon'
}
```

Keep URLs short and readable: omit params that equal the default, and use stable names that won't change when the UI does.

## Version and minimize data in localStorage

Use `localStorage` for preferences that should outlast the session but don't need a URL, such as a dismissed banner or a density setting. Data stored there outlives your code, so plan for old and malformed values.

- Include a version in the key or the value, such as `prefs:v2`, so a new shape doesn't read an old one.
- Store only what you need, not whole API responses.
- Wrap reads and writes in `try` and `catch`. Storage can be full, disabled, or unavailable in private browsing.
- Validate parsed values before use, the same as URL params.
- Never store tokens, personal data, or anything sensitive. Any script on the page can read it.

```ts
const KEY = 'listing-view:v1'

export function readViewPreference(): 'grid' | 'list' {
  try {
    const value = localStorage.getItem(KEY)
    return value === 'list' ? 'list' : 'grid'
  } catch {
    return 'grid'
  }
}
```

Reading storage during render causes a hydration mismatch in server-rendered apps. Read it in an effect or event handler, or set it before first paint with an inline script.

Adapted from [client-localstorage-schema](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28quality%29/react-best-practices/rules/client-localstorage-schema.md).
