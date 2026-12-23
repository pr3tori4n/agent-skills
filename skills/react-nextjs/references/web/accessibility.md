# Accessibility patterns

A few patterns that components often get wrong. This is not a full accessibility reference; follow WCAG and the project's own accessibility guidance for the rest. Read this when you build controls, dialogs, or views that update without a page load.

## Use the native element first

A `<button>`, `<a href>`, `<input>`, or `<select>` comes with keyboard support, focus, and the right role. Add ARIA only when no native element fits. A `<div onClick>` needs a role, `tabIndex`, and key handlers to match a button, and usually still misses something.

Use `<a>` for navigation and `<button>` for actions. A button that navigates, or a link that submits, confuses both keyboard and screen reader users.

## Name every control

Every interactive element needs an accessible name. Visible text usually provides it. Icon-only controls need `aria-label`, and decorative icons inside a labeled control need `aria-hidden="true"` so they aren't read twice.

```tsx
<button type="button" aria-label="Close">
  <XIcon aria-hidden="true" />
</button>
```

Associate every form field with a `<label>` through `htmlFor` and `id`, or by wrapping the field. A placeholder isn't a label: it disappears when the user types.

## Return focus when a layer closes

When a dialog, drawer, or menu closes, move focus back to the element that opened it. Otherwise focus drops to the top of the page and keyboard users lose their place. Most dialog primitives, such as Radix and the native `<dialog>` element with `showModal()`, do this already; keep that behavior when you wrap them.

When you build one yourself:

- Move focus into the layer when it opens, to the first useful control or the heading.
- Keep focus inside a modal while it's open, and close it on Escape.
- Return focus to the trigger on close. If the trigger was removed, such as a deleted row, move focus to a sensible nearby element.

## Announce updates that happen without a page load

Screen readers announce focus changes and page loads, but not content that changes silently, such as search results updating, a bid being accepted, or a save failing. Put a status message in a live region.

```tsx
<p role="status" aria-live="polite">
  {isPending ? '' : `${results.length} results`}
</p>
```

- Render the live region before the message changes. A region added together with its text is often not announced.
- Use `role="status"` (polite) for most updates and `role="alert"` (assertive) only for errors that need attention now.
- Keep messages short, and don't announce every keystroke.

## Make scrollable regions reachable by keyboard

A scrollable area with no focusable content inside can't be scrolled with the keyboard. Give it `tabIndex={0}`, a role, and an accessible name while it scrolls. See "Give a scrollable region a keyboard tab stop" in [observers.md](observers.md).

## Keep focus visible

Don't remove the focus outline without a replacement. Use `:focus-visible` styles so keyboard users see focus and mouse users don't get outlines on click.

## Expose state through attributes

Tell assistive technology about state with attributes, not only with visual styles: `aria-expanded` on disclosure triggers, `aria-selected` on tabs, `aria-pressed` on toggle buttons, `aria-invalid` and `aria-describedby` on fields with errors, and `aria-current="page"` on the active nav link. Derive each attribute from the same value that drives the visual style, so they can't disagree.
