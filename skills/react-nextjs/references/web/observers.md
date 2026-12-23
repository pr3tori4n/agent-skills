# Observers and browser APIs

How to use `ResizeObserver`, `MutationObserver`, `IntersectionObserver`, and event listeners without missing changes or leaking work. Read this when code reacts to an element's size, content, visibility, or scroll position.

These rules apply in any framework. React examples use an effect for setup and cleanup.

## Observe the element that actually changes

An observer reports changes only for the elements it watches. Pick the target by asking what changes, not which element is convenient.

- **Is this container scrollable?** Compare `scrollHeight` with `clientHeight`. The container's own size can stay fixed while its content grows, so observing only the container misses it. Observe the container and its content element, or the children, with `ResizeObserver`. Add a `MutationObserver` with `childList: true` when children are added or removed.
- **Did this element's size change?** `ResizeObserver` on that element. It fires on any size change, from CSS, content, or the viewport.
- **Did content or attributes change?** `MutationObserver`, with only the options you need: `childList`, `attributes`, `characterData`, and `subtree`. `subtree: true` on a large tree is expensive.
- **Is this element on screen?** `IntersectionObserver`. Don't calculate positions in a scroll listener.

**Avoid:**

```tsx
useEffect(() => {
  const el = containerRef.current!
  const observer = new ResizeObserver(() => setScrollable(el.scrollHeight > el.clientHeight))
  observer.observe(el) // misses content that grows inside a fixed-height container
  return () => observer.disconnect()
}, [])
```

**Prefer:**

```tsx
useEffect(() => {
  const container = containerRef.current
  const content = contentRef.current
  if (!container || !content) return
  const update = () => setScrollable(container.scrollHeight > container.clientHeight)
  const observer = new ResizeObserver(update)
  observer.observe(container)
  observer.observe(content)
  update()
  return () => observer.disconnect()
}, [])
```

Run the check once after you start observing. `MutationObserver` doesn't report the initial state, and you shouldn't depend on when `ResizeObserver` first fires.

## Disconnect in cleanup

Every observer and listener needs a matching `disconnect()` or `removeEventListener()` when the component unmounts or the target changes. Remove listeners with the same function reference you added; an inline arrow creates a new function that `removeEventListener` can't match.

## Touch the DOM only in the browser

Observers, `window`, `document`, and `matchMedia` don't exist during server rendering. Create them in effects or event handlers, never during render or at module level in code that also runs on the server. For a value read during render, see the hydration guidance in [SKILL.md](../../SKILL.md).

## Batch reads and writes in observer callbacks

Reading layout, such as `getBoundingClientRect` or `scrollHeight`, right after writing styles forces the browser to recalculate layout. In a callback that both reads and writes, do all reads first, then all writes. To change several styles, toggle a class instead of setting properties one by one.

A `ResizeObserver` callback that changes the size of the element it observes can loop. Change something else, or guard against setting the same value.

## Share one global listener across components

When many components need the same window or document event, such as `resize` or `keydown`, each adding its own listener multiplies the work. Keep one listener at module level and let components subscribe to it, for example through `useSyncExternalStore`.

```tsx
const listeners = new Set<() => void>()
function onResize() {
  listeners.forEach((listener) => listener())
}

function subscribe(listener: () => void) {
  if (listeners.size === 0) window.addEventListener('resize', onResize, { passive: true })
  listeners.add(listener)
  return () => {
    listeners.delete(listener)
    if (listeners.size === 0) window.removeEventListener('resize', onResize)
  }
}

export function useViewportWidth() {
  return useSyncExternalStore(subscribe, () => window.innerWidth, () => 0)
}
```

Adapted from [client-event-listeners](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28quality%29/react-best-practices/rules/client-event-listeners.md).

## Mark scroll and touch listeners passive

A `touchstart`, `touchmove`, or `wheel` listener that isn't passive makes the browser wait for it before scrolling, in case it calls `preventDefault()`. Pass `{ passive: true }` unless the listener must prevent scrolling.

```ts
element.addEventListener('touchmove', handleTouchMove, { passive: true })
```

Adapted from [client-passive-event-listeners](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28quality%29/react-best-practices/rules/client-passive-event-listeners.md).

## Give a scrollable region a keyboard tab stop

A keyboard user can only scroll a region with the arrow keys if it can take focus. When a region scrolls and contains no focusable elements, give it `tabIndex={0}`, a role, and an accessible name. Add the tab stop only while it actually scrolls, which is why the scroll check above has to be reliable.

```tsx
<div
  ref={containerRef}
  className="overflow-y-auto"
  tabIndex={scrollable ? 0 : undefined}
  role={scrollable ? 'region' : undefined}
  aria-label={scrollable ? 'Bid history' : undefined}
>
  <div ref={contentRef}>{rows}</div>
</div>
```
