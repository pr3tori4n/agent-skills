# State

Where state lives and how it changes. Read this when you add state, share it between components, or see state copied from props.

## Choose where state lives

Pick the narrowest place that works:

| Need | Use | Avoid |
|---|---|---|
| One component reads it, such as whether its menu is open | `useState` in that component | A store or a provider |
| A few nearby components share it | Lift it to their closest common parent and pass it down as props | A store for state two siblings share |
| Components far apart share it, it updates often, or passing it down gets deep | A store with selectors. If the project has no store library, propose one rather than adding it | Context, which re-renders every consumer on each change |
| An app-wide value that rarely changes, such as auth, theme, or feature flags | A context provider at the root | Putting frequently changing values in it |
| Data from the server | The project's server-state cache. See [server-data.md](server-data.md) | Copying it into component state or a store by hand |
| Values a user would share or bookmark, such as filters | Search params. See [web/url-state.md](web/url-state.md) | A store the URL doesn't reflect |

## Derive values during render

If a value can be calculated from props or state, calculate it while rendering. Storing it in state means keeping two copies in sync, and an effect that syncs them renders twice and can show a stale value for one frame.

**Avoid:**

```tsx
const [fullName, setFullName] = useState('')
useEffect(() => {
  setFullName(`${first} ${last}`)
}, [first, last])
```

**Prefer:**

```tsx
const fullName = `${first} ${last}`
```

Adapted from [rerender-derived-state-no-effect](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28quality%29/react-best-practices/rules/rerender-derived-state-no-effect.md).

## Subscribe to the derived value, not the raw one

When a component only needs a yes-or-no answer from a value that changes often, subscribe to the answer. The component then renders when the answer changes, not on every change of the input.

**Avoid:**

```tsx
const width = useWindowWidth() // updates on every resize event
const isMobile = width < 768
```

**Prefer:**

```tsx
const isMobile = useMediaQuery('(max-width: 767px)')
```

The same applies to stores: select `state.items.length > 0`, not `state.items`, when that's all the component shows.

Adapted from [rerender-derived-state](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28quality%29/react-best-practices/rules/rerender-derived-state.md).

## Keep one source of truth for each piece of UI state

When one condition controls several outputs, such as an ARIA attribute, a style, and a message, let a single value drive all of them. Two flags that should agree will drift, and the server and client can disagree about which one wins.

**Avoid:**

```tsx
<Field className={error ? 'border-destructive' : ''}>
  <Input aria-invalid={touched && !valid} />
  {showError && <FieldError>{error}</FieldError>}
</Field>
```

**Prefer:**

```tsx
const invalid = Boolean(error)

<Field data-invalid={invalid || undefined}>
  <Input aria-invalid={invalid || undefined} aria-describedby={invalid ? errorId : undefined} />
  {invalid && <FieldError id={errorId}>{error}</FieldError>}
</Field>
```

Style the error state from the attribute, for example with a `data-[invalid]:` variant, so the style can't disagree with what assistive technology hears.

## Share state through a store with selectors

When several components share state, put it in a store and have each component select only the slice it renders. A component re-renders when its slice changes, not when anything in the store changes.

**Avoid:**

```tsx
const { filters, results, setFilter } = useSearchStore() // re-renders on any change
```

**Prefer:**

```tsx
const status = useSearchStore((state) => state.filters.status)
const setFilter = useSearchStore((state) => state.setFilter)
```

Read a value without subscribing when you only need it inside an event handler: `useSearchStore.getState().filters`.

## Scope a store with a provider

A module-level store is shared by every request on the server. When a store holds per-user or per-page data, or when a compound component needs fast-changing shared state, create the store inside a provider. The provider passes the store instance through context. The instance never changes, so the context never triggers renders. Parts subscribe to slices with selectors.

**Prefer:**

```tsx
const ComposerStoreContext = createContext<StoreApi<ComposerState> | null>(null)

function ComposerProvider({ initial, children }: { initial: ComposerState; children: ReactNode }) {
  const [store] = useState(() => createStore<ComposerState>()(() => initial))
  return <ComposerStoreContext value={store}>{children}</ComposerStoreContext>
}

function useComposer<T>(selector: (state: ComposerState) => T): T {
  const store = use(ComposerStoreContext)
  if (!store) throw new Error('useComposer must be inside ComposerProvider')
  return useStore(store, selector)
}
```

This gives the composition benefits of a provider, where the parts don't know how state is stored and siblings outside the main UI can reach it, without re-rendering every part on each keystroke.

Adapted from [state-decouple-implementation](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28architecture%29/react-composition-patterns/rules/state-decouple-implementation.md), [state-context-interface](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28architecture%29/react-composition-patterns/rules/state-context-interface.md), and [state-lift-state](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28architecture%29/react-composition-patterns/rules/state-lift-state.md). The originals put the state itself in context; this version puts a store in context so frequent updates stay cheap.

## Keep context values stable

When context is the right tool, memoize the value you pass. An inline object is new on every render, so every consumer re-renders whenever the provider's parent does.

**Avoid:**

```tsx
<AuthContext value={{ user, signOut }}>{children}</AuthContext>
```

**Prefer:**

```tsx
const value = useMemo(() => ({ user, signOut }), [user, signOut])
<AuthContext value={value}>{children}</AuthContext>
```

## Use functional updates when the next state depends on the previous

`setItems(items.concat(next))` reads `items` from the render that created the callback, which may be stale. The functional form always receives the current value, and the callback no longer needs `items` as a dependency.

**Avoid:**

```tsx
const addItem = useCallback((item: Item) => setItems([...items, item]), [items])
```

**Prefer:**

```tsx
const addItem = useCallback((item: Item) => setItems((current) => [...current, item]), [])
```

Setting state to a value that doesn't depend on the previous one, such as `setOpen(false)`, doesn't need the functional form.

Adapted from [rerender-functional-setstate](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28quality%29/react-best-practices/rules/rerender-functional-setstate.md).

## Initialize expensive state lazily

`useState(buildSearchIndex(items))` calls `buildSearchIndex` on every render and throws the result away after the first. Pass a function so React calls it once.

**Avoid:**

```tsx
const [index] = useState(buildSearchIndex(items))
```

**Prefer:**

```tsx
const [index] = useState(() => buildSearchIndex(items))
```

Adapted from [rerender-lazy-state-init](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28quality%29/react-best-practices/rules/rerender-lazy-state-init.md).
