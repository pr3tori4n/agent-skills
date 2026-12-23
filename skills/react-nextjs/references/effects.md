# Effects

When to use `useEffect` and the common ways it goes wrong. Read this before you write or review any effect.

An effect synchronizes a component with something outside React: a subscription, a timer, a browser API, a third-party widget, or a network connection. If no external system is involved, you probably don't need an effect. Each misuse below has the same cost: an extra render, a stale value shown for a frame, or logic that runs at the wrong time.

## Don't derive state in an effect

Calculate the value during render instead. See "Derive values during render" in [state.md](state.md).

## Don't reset state in an effect when a prop changes

Give the component a `key` so React mounts a fresh instance with fresh state.

**Avoid:**

```tsx
function CommentBox({ listingId }: { listingId: string }) {
  const [draft, setDraft] = useState('')
  useEffect(() => {
    setDraft('')
  }, [listingId])
}
```

**Prefer:**

```tsx
<CommentBox key={listingId} listingId={listingId} />
```

To adjust only part of the state, compare against the previous prop value during render and set state there. React re-renders immediately without showing the stale frame.

## Don't fetch data in an effect

Effect fetching starts only after the first render, shows an empty state first, and needs its own race handling and caching. Fetch on the server where you can, and use the project's server-state cache, such as TanStack Query, on the client. See [server-data.md](server-data.md).

If the project has no server-state cache, an effect fetch is the accepted fallback. Guard it against races as shown in "Guard async work against races" below, and handle loading and error states. Suggest adding a cache library to the user rather than adding one yourself.

## Don't chain effects

An effect that sets state that triggers another effect renders once per link in the chain, and the order is hard to follow. Compute what you can during render, and do the rest in the event handler that started the change.

**Avoid:**

```tsx
useEffect(() => {
  if (card.gold) setGoldCount((c) => c + 1)
}, [card])
useEffect(() => {
  if (goldCount > 3) setRound((r) => r + 1)
}, [goldCount])
```

**Prefer:**

```tsx
function handlePlaceCard(next: Card) {
  setCard(next)
  if (next.gold) {
    const nextGold = goldCount + 1
    setGoldCount(nextGold)
    if (nextGold > 3) setRound((r) => r + 1)
  }
}
```

## Don't notify a parent from an effect

Calling `onChange` in an effect runs after render, so the parent updates one render late. Call it in the same event handler that changes the state, or lift the state to the parent.

**Avoid:**

```tsx
useEffect(() => {
  onChange(isOn)
}, [isOn, onChange])
```

**Prefer:**

```tsx
function handleToggle() {
  const next = !isOn
  setIsOn(next)
  onChange(next)
}
```

## Put user actions in event handlers

If code runs because the user did something, such as submitting, clicking, or dragging, run it in that handler. Modeling the action as a state flag plus an effect re-runs the effect when unrelated dependencies change and can repeat the action.

**Avoid:**

```tsx
const [submitted, setSubmitted] = useState(false)
useEffect(() => {
  if (submitted) post('/api/register')
}, [submitted])
```

**Prefer:**

```tsx
function handleSubmit() {
  post('/api/register')
}
```

Adapted from [rerender-move-effect-to-event](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28quality%29/react-best-practices/rules/rerender-move-effect-to-event.md).

## Clean up everything an effect starts

Every subscription, listener, timer, observer, and connection an effect creates needs a cleanup that undoes it. Without one, each re-run adds another, and they keep running after unmount.

```tsx
useEffect(() => {
  const id = setInterval(refresh, 30_000)
  return () => clearInterval(id)
}, [refresh])
```

## Watch for stale closures

A function created during a render sees that render's props and state. A timer, listener, or promise callback that runs later still sees those old values. The fixes depend on what the callback needs:

- To update state from its previous value, use a functional update: `setCount((c) => c + 1)`. See "Use functional updates" in [state.md](state.md).
- To read the latest props or state in an effect callback, use `useEffectEvent` or the ref pattern. See "Read the latest props without re-running the effect" below.
- Don't silence the lint rule for exhaustive dependencies. A missing dependency is usually a stale closure waiting to happen.

## Guard async work against races

When an effect starts async work and its dependencies change before the work finishes, the older result can arrive last and overwrite the newer one. Abort the request in cleanup, or ignore results from a stale run.

**Prefer:**

```tsx
useEffect(() => {
  const controller = new AbortController()
  loadPreview(url, { signal: controller.signal })
    .then(setPreview)
    .catch((error) => {
      if (error.name !== 'AbortError') setError(error)
    })
  return () => controller.abort()
}, [url])
```

When the API can't be aborted, set `let ignore = false` in the effect, check it before setting state, and set it to `true` in cleanup.

## Expect effects to run twice in development

In development, Strict Mode mounts, unmounts, and mounts again to check that cleanup works. An effect that breaks under this, such as one that sends an analytics event twice or opens two connections, is missing cleanup. Fix the cleanup. Don't add a ref flag to skip the second run.

## Depend on primitives, not objects

An effect that depends on an object re-runs whenever the object is recreated, even if the field it uses didn't change. Depend on the field. If the effect only cares whether a threshold is crossed, compute the boolean first and depend on that.

**Avoid:**

```tsx
useEffect(() => {
  track(user.id)
}, [user])
```

**Prefer:**

```tsx
useEffect(() => {
  track(user.id)
}, [user.id])
```

Adapted from [rerender-dependencies](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28quality%29/react-best-practices/rules/rerender-dependencies.md).

## Read the latest props without re-running the effect

Sometimes an effect needs the current value of a callback or prop but shouldn't re-run when it changes, such as a listener that calls an `onEvent` prop. Wrapping the callback in `useCallback` doesn't solve this: when the callback's own dependencies change, the effect still re-runs.

In React 19.2 and later, wrap the callback with `useEffectEvent`. The returned function always calls the latest version and doesn't belong in the dependency list.

**Avoid:**

```tsx
useEffect(() => {
  const timeout = setTimeout(() => onSearch(query), 300)
  return () => clearTimeout(timeout)
}, [query, onSearch]) // re-runs whenever the parent passes a new onSearch
```

**Prefer:**

```tsx
const onSearchEvent = useEffectEvent(onSearch)

useEffect(() => {
  const timeout = setTimeout(() => onSearchEvent(query), 300)
  return () => clearTimeout(timeout)
}, [query])
```

Below React 19.2, keep the latest callback in a ref:

```tsx
const onSearchRef = useRef(onSearch)
useLayoutEffect(() => {
  onSearchRef.current = onSearch
})

useEffect(() => {
  const timeout = setTimeout(() => onSearchRef.current(query), 300)
  return () => clearTimeout(timeout)
}, [query])
```

On React 18, `useLayoutEffect` logs a warning during server rendering. In a server-rendered app, update the ref in `useEffect` instead.

Call an effect event only from inside effects. Don't pass it to children or call it during render.

Adapted from [advanced-use-latest](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28quality%29/react-best-practices/rules/advanced-use-latest.md) and [advanced-event-handler-refs](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28quality%29/react-best-practices/rules/advanced-event-handler-refs.md).

## Subscribe to external stores with useSyncExternalStore

For data that lives outside React and notifies on change, such as `navigator.onLine`, a media query, or a third-party store, use `useSyncExternalStore` instead of copying the value into state from an effect. It avoids tearing during concurrent renders and accepts a separate server snapshot for hydration. See [hydration.md](hydration.md).

```tsx
function subscribe(callback: () => void) {
  window.addEventListener('online', callback)
  window.addEventListener('offline', callback)
  return () => {
    window.removeEventListener('online', callback)
    window.removeEventListener('offline', callback)
  }
}

function useOnline() {
  return useSyncExternalStore(subscribe, () => navigator.onLine, () => true)
}
```

Define `subscribe` outside the component. A new function on every render makes React resubscribe each time.
