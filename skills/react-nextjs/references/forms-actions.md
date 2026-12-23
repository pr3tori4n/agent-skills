# Forms and actions

How to submit forms, show pending and error states, and keep the UI honest about what was saved. `useActionState`, `useOptimistic`, and `useFormStatus` need React 19 or later. Server actions need Next.js or another framework that supports them. In a client-only app, the same rules apply with a mutation from the project's server-state cache, such as TanStack Query's `useMutation`.

## Read pending state from the action, not a separate flag

The action or mutation already knows whether it's running. Use its pending state to disable the submit button and show progress. A separate `isSubmitting` flag in state can disagree with the real request, for example after an error.

**Avoid:**

```tsx
const [isSubmitting, setIsSubmitting] = useState(false)
```

**Prefer, with a server action:**

```tsx
const [state, formAction, isPending] = useActionState(placeBid, initialState)

<form action={formAction}>
  <input name="amount" inputMode="numeric" />
  <button type="submit" disabled={isPending}>
    {isPending ? 'Placing bid...' : 'Place bid'}
  </button>
</form>
```

**Prefer, with a mutation:**

```tsx
const mutation = useMutation({ mutationFn: placeBid })
<button type="submit" disabled={mutation.isPending}>Place bid</button>
```

A submit button in a child component can read the enclosing form's state with `useFormStatus()`, without prop drilling.

Disabling the button stops most repeat submits but not all of them. Make the server operation safe to repeat where it matters, for example with an idempotency key.

## Validate on the server and return field errors

Client validation is for fast feedback. The server must validate every field again, because anyone can call the action directly. Return errors as data keyed by field name instead of throwing, so the form can show each one next to its field and keep what the user typed.

```ts
'use server'

type BidState = { errors?: { amount?: string }; values?: { amount?: string } }

export async function placeBid(_prev: BidState, formData: FormData): Promise<BidState> {
  const amount = String(formData.get('amount') ?? '')
  const parsed = bidSchema.safeParse({ amount })
  if (!parsed.success) {
    return { errors: { amount: parsed.error.issues[0]?.message }, values: { amount } }
  }
  await saveBid(parsed.data)
  return {}
}
```

Throw only for unexpected failures, which the nearest error boundary handles. Authenticate inside the action. See "Authenticate inside every server action and route handler" in [server-data.md](server-data.md).

## Connect each error to its field

Show the error next to the field and connect them, so screen readers announce the error when the field gets focus. One value drives the error text, `aria-invalid`, and the error style. See "Keep one source of truth for each piece of UI state" in [state.md](state.md).

```tsx
const error = state.errors?.amount
const errorId = useId()

<label htmlFor="amount">Bid amount</label>
<input
  id="amount"
  name="amount"
  defaultValue={state.values?.amount}
  aria-invalid={error ? true : undefined}
  aria-describedby={error ? errorId : undefined}
/>
{error ? <p id={errorId}>{error}</p> : null}
```

After a failed submit, move focus to the first invalid field or to an error summary at the top of the form.

## Show a value as saved only after the server confirms it

Don't update the UI to say "saved" before the server responds. If the request fails, the user believes something that isn't true. On success, update from the server's response, not from what was sent, because the server may have changed it, such as rounding a price.

When the user needs to see their change right away, use `useOptimistic` for a value that is clearly pending, such as a dimmed new comment. React drops the optimistic value when the action finishes. The confirmed data replaces it only if the source data refreshes, so revalidate or refetch `comments` in the action; otherwise the new comment disappears.

```tsx
const [optimisticComments, addOptimistic] = useOptimistic(comments, (current, text: string) => [
  ...current,
  { id: crypto.randomUUID(), text, pending: true },
])

async function submitComment(formData: FormData) {
  const text = String(formData.get('text'))
  addOptimistic(text)
  await postComment(text)
}
```

With TanStack Query, do the same with the mutation's `variables` while `isPending` is true, or update the cache in `onMutate` and roll it back in `onError`.

## Report failure where the user is looking

Show a failed submit next to the form, not only in a toast that disappears. Keep the user's input. Say what failed and what they can do, such as trying again or fixing a field.

When the server reports a conflict, such as a bid that was outbid in the meantime, refetch the affected data and show the current state rather than guessing it on the client.
