# Composition

How to split components and shape their props. Read this when you create a component, add a prop to one, or review a component API.

## Give each component one job

Split a component when its parts serve different purposes or change for different reasons. Export one component per file and name the file after it. A component rendered in its own layer, such as a dialog, drawer, or popover, gets its own file even when only one parent renders it. Keep a subcomponent in its parent's file only when nothing else renders it and it isn't tested on its own. The parts of a compound component, described below, are one unit and can share a file.

Splitting a file to separate responsibilities is not premature abstraction. Premature abstraction is adding configuration or shared helpers before a second use case exists.

## Don't add boolean props to switch behavior

Each boolean prop doubles the states a component can be in, and most combinations are never tested. Compose the variation instead: let the caller pass the parts it needs.

**Avoid:**

```tsx
<Composer isThread isEditing={false} showAttachments showFormatting={false} />
```

**Prefer:**

```tsx
<Composer.Frame>
  <Composer.Input />
  <Composer.Attachments />
  <Composer.Submit />
</Composer.Frame>
```

Adapted from [architecture-avoid-boolean-props](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28architecture%29/react-composition-patterns/rules/architecture-avoid-boolean-props.md).

## Build complex components as compound components

A compound component is a set of parts that share state through a context the root provides, such as `Tabs`, `Tabs.List`, and `Tabs.Panel`. Callers compose the parts they need instead of configuring one large component through props.

Context is the right tool here because its scope is one component instance. When the shared state changes often, such as text typed into an input, put a scoped store in the context instead of the state itself, and let each part subscribe to the slice it renders. See "Scope a store with a provider" in [state.md](state.md).

**Prefer:**

```tsx
const TabsContext = createContext<TabsContextValue | null>(null)

function Tabs({ defaultValue, children }: { defaultValue: string; children: ReactNode }) {
  const [value, setValue] = useState(defaultValue)
  const context = useMemo(() => ({ value, setValue }), [value])
  return <TabsContext value={context}>{children}</TabsContext>
}

function TabsTrigger({ value, children }: { value: string; children: ReactNode }) {
  const tabs = use(TabsContext)
  if (!tabs) throw new Error('TabsTrigger must be inside Tabs')
  return (
    <button role="tab" aria-selected={tabs.value === value} onClick={() => tabs.setValue(value)}>
      {children}
    </button>
  )
}
```

Adapted from [architecture-compound-components](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28architecture%29/react-composition-patterns/rules/architecture-compound-components.md).

## Create explicit variant components

When a component has distinct modes, export one component per mode that composes the shared parts. Each variant states what it renders, and callers can't ask for an impossible combination.

**Avoid:**

```tsx
<MessageComposer mode={isEditing ? 'edit' : 'reply'} channelId={id} messageId={editId} />
```

**Prefer:**

```tsx
<EditMessageComposer messageId={editId} />
<ReplyComposer channelId={id} />
```

Adapted from [patterns-explicit-variants](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28architecture%29/react-composition-patterns/rules/patterns-explicit-variants.md).

## Prefer children over render props

`children` is easier to read and lets the caller use any JSX. Use a render prop only when the child needs data the parent computes, such as a row index in a virtualized list.

**Avoid:**

```tsx
<Card renderHeader={() => <h2>Bids</h2>} renderFooter={() => <BidButton />} />
```

**Prefer:**

```tsx
<Card>
  <Card.Header>
    <h2>Bids</h2>
  </Card.Header>
  <Card.Footer>
    <BidButton />
  </Card.Footer>
</Card>
```

Adapted from [patterns-children-over-render-props](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28architecture%29/react-composition-patterns/rules/patterns-children-over-render-props.md).

## Use React 19 ref and context APIs

React 19 and later only. A function component receives `ref` as a normal prop, so `forwardRef` is no longer needed. Read context with `use(Context)`, which, unlike `useContext`, can be called inside a condition.

**Avoid:**

```tsx
const Input = forwardRef<HTMLInputElement, InputProps>((props, ref) => <input ref={ref} {...props} />)
```

**Prefer:**

```tsx
function Input({ ref, ...props }: ComponentProps<'input'>) {
  return <input ref={ref} {...props} />
}
```

Adapted from [react19-no-forwardref](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28architecture%29/react-composition-patterns/rules/react19-no-forwardref.md).

## Type props from the element they wrap

A component that renders a native element should accept that element's props. Use `ComponentProps<'button'>` and spread the rest onto the element, so callers get `disabled`, `aria-*`, and `data-*` without new props.

```tsx
type IconButtonProps = ComponentProps<'button'> & { label: string }

function IconButton({ label, children, ...props }: IconButtonProps) {
  return (
    <button type="button" aria-label={label} {...props}>
      {children}
    </button>
  )
}
```

## Model modes with a discriminated union

When props only make sense together, describe each valid combination as one member of a union. TypeScript then rejects the combinations that can't work, which a set of optional booleans can't do.

**Avoid:**

```tsx
type PriceProps = { amount?: number; isReserveNotMet?: boolean; isSold?: boolean; soldAmount?: number }
```

**Prefer:**

```tsx
type PriceProps =
  | { status: 'live'; amount: number }
  | { status: 'reserve-not-met'; amount: number }
  | { status: 'sold'; soldAmount: number }
```

## Name callbacks onX and handlers handleX

Name a callback prop for the event it reports, such as `onSelect` or `onClose`. Inside the component, name the function that handles an event `handleX`. The caller then reads what happened, and the component reads what it does about it.

```tsx
function BidForm({ onSubmit }: { onSubmit: (amount: number) => void }) {
  function handleSubmit(event: FormEvent<HTMLFormElement>) {
    event.preventDefault()
    onSubmit(Number(new FormData(event.currentTarget).get('amount')))
  }
  return <form onSubmit={handleSubmit}>...</form>
}
```
