# Rendering and memoization

How to keep renders cheap and when to memoize. Read this when you add `useMemo`, `useCallback`, or `memo()`, when you review one, or when a component renders more than it should.

## Memoize by judgment, not by habit

If the project enables React Compiler, skip manual memoization. The compiler memoizes for you, and manual `useMemo` and `useCallback` add noise. Check for `reactCompiler` in `next.config` or `babel-plugin-react-compiler` in the build config.

Otherwise, decide by reading the code. You don't need to profile first, but you do need a reason you can point to.

**Don't memoize:**

- A simple expression with a primitive result, such as `a.isLoading || b.isLoading` or `items.length > 0`. Comparing dependencies costs about as much as the expression.
- A callback passed only to native elements such as `<button>`. They don't compare props.
- A callback or object passed to a child that isn't memoized. The child re-renders anyway.

**Memoize when you can see one of these in the code:**

- A loop, sort, filter, or transform over a collection that can be large, such as hundreds of rows or more, inside a component that re-renders for other reasons.
- A large subtree that re-renders with unchanged props because its parent renders often, such as on every keystroke or timer tick. Wrap the subtree in `memo()`.
- A value passed to a `memo()` child, where a new reference on each render would defeat the memo.
- A value listed in an effect's dependencies. First try depending on a primitive field or reading it through `useEffectEvent`. See [effects.md](effects.md).
- A value passed through context. See "Keep context values stable" in [state.md](state.md).

**Avoid:**

```tsx
const isLoading = useMemo(() => user.isLoading || notifications.isLoading, [user.isLoading, notifications.isLoading])
```

**Prefer:**

```tsx
const isLoading = user.isLoading || notifications.isLoading
```

Adapted from [rerender-simple-expression-in-memo](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28quality%29/react-best-practices/rules/rerender-simple-expression-in-memo.md).

## Move expensive work into a memoized child

`useMemo` runs before any early return, so a loading or empty state still pays for it. Move the work into a `memo()` child that renders only when needed. The early return then skips it, and the child skips re-rendering when its props are unchanged.

**Avoid:**

```tsx
function Profile({ user, loading }: Props) {
  const avatar = useMemo(() => <Avatar id={computeAvatarId(user)} />, [user])
  if (loading) return <Skeleton />
  return <div>{avatar}</div>
}
```

**Prefer:**

```tsx
const UserAvatar = memo(function UserAvatar({ user }: { user: User }) {
  return <Avatar id={computeAvatarId(user)} />
})

function Profile({ user, loading }: Props) {
  if (loading) return <Skeleton />
  return <UserAvatar user={user} />
}
```

Adapted from [rerender-memo](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28quality%29/react-best-practices/rules/rerender-memo.md).

## Hoist non-primitive defaults that feed hooks or memoized children

A default value like `onClick = () => {}` or `items = []` creates a new object on every render of the component that declares it. That doesn't stop `memo()` from skipping a render: `memo` compares the props the parent passed, and an omitted prop is omitted both times. The cost is inside the component. The new value breaks any `useMemo`, `useCallback`, or `useEffect` that lists it as a dependency, and any memoized child it's passed to. Define the default once at module level when it's used that way.

**Avoid:**

```tsx
function Gallery({ images = [] }: { images?: Image[] }) {
  const sorted = useMemo(() => images.toSorted(byDate), [images]) // recomputes every render
}
```

**Prefer:**

```tsx
const NO_IMAGES: Image[] = []
function Gallery({ images = NO_IMAGES }: { images?: Image[] }) {
  const sorted = useMemo(() => images.toSorted(byDate), [images])
}
```

Adapted from [rerender-memo-with-default-value](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28quality%29/react-best-practices/rules/rerender-memo-with-default-value.md). The original says the default defeats `memo()` itself, which is not how `memo` compares props; this version states the actual cost.

## Keep fast-changing state low in the tree

State that changes on every keystroke, pointer move, or timer tick re-renders everything below the component that owns it. Keep it in the smallest component that uses it, and pass the rest of the tree as `children`, which doesn't re-render when the owner's state changes.

```tsx
function HoverCard({ children }: { children: ReactNode }) {
  const [position, setPosition] = useState({ x: 0, y: 0 })
  return (
    <div onPointerMove={(e) => setPosition({ x: e.clientX, y: e.clientY })}>
      <Tooltip position={position} />
      {children}
    </div>
  )
}
```

## Don't subscribe to values you only read in callbacks

A hook like `useSearchParams()` re-renders the component whenever its value changes. If you only read the value when the user clicks, read it in the handler instead.

**Avoid:**

```tsx
const searchParams = useSearchParams()
const handleShare = () => share(listingId, searchParams.get('ref'))
```

**Prefer:**

```tsx
const handleShare = () => share(listingId, new URLSearchParams(window.location.search).get('ref'))
```

For stores, read with `getState()` inside the handler instead of selecting the value.

Adapted from [rerender-defer-reads](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28quality%29/react-best-practices/rules/rerender-defer-reads.md).

## Keep values that don't affect output in refs

A value that changes often but doesn't change what renders, such as the last pointer position, a timer ID, or an "is dragging" flag read in handlers, belongs in a ref. Setting a ref doesn't render. For a high-frequency, purely visual update where rendering through state is measurably janky, such as an element following the pointer with `transform`, you can write to the DOM node through a ref. Keep ordinary visual state in state.

```tsx
const dragStartRef = useRef<{ x: number; y: number } | null>(null)

function handlePointerDown(event: PointerEvent<HTMLDivElement>) {
  dragStartRef.current = { x: event.clientX, y: event.clientY }
}
```

Adapted from [rerender-use-ref-transient-values](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28quality%29/react-best-practices/rules/rerender-use-ref-transient-values.md).

## Mark non-urgent updates as transitions

Wrap updates that can wait, such as filtering a large list after a keystroke, in `startTransition`. React keeps the input responsive and renders the expensive update when it can. Use `useTransition` when you need a pending flag instead of tracking loading in state by hand.

**Avoid:**

```tsx
const [isLoading, setIsLoading] = useState(false)
async function handleSearch(value: string) {
  setIsLoading(true)
  setResults(await fetchResults(value))
  setIsLoading(false)
}
```

**Prefer (React 19 and later, which accepts async transitions):**

```tsx
const [isPending, startTransition] = useTransition()
function handleSearch(value: string) {
  startTransition(async () => {
    const data = await fetchResults(value)
    startTransition(() => setResults(data))
  })
}
```

The inner `startTransition` is needed because state set after an `await` is no longer inside the outer transition.

Async transitions don't guarantee order. This pattern suits one-shot actions, such as a save. For search as you type, where an older response can arrive last, put the term in a query cache key, or ignore stale responses as in "Guard async work against races" in [effects.md](effects.md).

Adapted from [rerender-transitions](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28quality%29/react-best-practices/rules/rerender-transitions.md) and [rendering-usetransition-loading](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28quality%29/react-best-practices/rules/rendering-usetransition-loading.md).

## Use Activity to hide without unmounting

React 19.2 and later. For an expensive panel that toggles often, such as a tab or a drawer, `<Activity mode="hidden">` hides it and keeps its state and DOM, instead of unmounting and rebuilding it. Hidden content renders at low priority and its effects are cleaned up until it's visible again.

```tsx
<Activity mode={isOpen ? 'visible' : 'hidden'}>
  <FilterPanel />
</Activity>
```

Adapted from [rendering-activity](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28quality%29/react-best-practices/rules/rendering-activity.md).

## Use a ternary when the condition can be a number

`{count && <Badge />}` renders `0` when `count` is `0`. Use a ternary or a boolean.

**Avoid:**

```tsx
{bids.length && <BidList bids={bids} />}
```

**Prefer:**

```tsx
{bids.length > 0 ? <BidList bids={bids} /> : null}
```

Adapted from [rendering-conditional-render](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28quality%29/react-best-practices/rules/rendering-conditional-render.md).

## Skip off-screen work in long lists

For a long list of fixed-height rows, `content-visibility: auto` with `contain-intrinsic-size` lets the browser skip layout and paint for rows off screen. For very long lists, or rows that are expensive to render in React, use a virtualization library instead.

```css
.listing-row {
  content-visibility: auto;
  contain-intrinsic-size: auto 96px;
}
```

Adapted from [rendering-content-visibility](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28quality%29/react-best-practices/rules/rendering-content-visibility.md).

## Hoist static JSX out of components

JSX that never changes, such as an icon or an empty state, can be a module-level constant. React reuses the same element and skips comparing it.

```tsx
const EMPTY_STATE = <p className="text-muted-foreground">No results.</p>

function Results({ items }: { items: Item[] }) {
  return items.length > 0 ? <ResultList items={items} /> : EMPTY_STATE
}
```

Adapted from [rendering-hoist-jsx](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28quality%29/react-best-practices/rules/rendering-hoist-jsx.md).
