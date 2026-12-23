# Hydration

How to make the server render and the first client render match. Read this for any component that renders on the server and in the browser, which includes Client Components in Next.js, and whenever you see a hydration warning.

When the server HTML and the first client render differ, React logs a mismatch, may discard the server HTML for that subtree, and the user sees content change after load. The fix is to remove the difference, not to hide the warning.

## Find the source of the mismatch

These values commonly differ between server and browser:

- **The clock:** `new Date()`, `Date.now()`, and relative times such as "3 minutes ago". The server renders earlier than the browser hydrates.
- **Time zone and locale:** `toLocaleString()` and `Intl` without an explicit locale and time zone use the server's settings on the server and the user's in the browser.
- **Random values:** `Math.random()` and ID generators. Use `useId()` for element IDs.
- **Browser-only checks:** `typeof window !== 'undefined'` branches, `window.innerWidth`, `matchMedia`, and user agent checks.
- **Browser storage:** `localStorage`, `sessionStorage`, and cookies read with `document.cookie`.
- **Language detection that runs only in the browser:** an i18n library that detects the language from the browser renders the default language on the server and the detected one on the client. Decide the language on the server from the URL, a cookie, or the `Accept-Language` header, and pass it to the client.
- **Two flags for one condition:** a value derived one way on the server and another way on the client. See "Keep one source of truth for each piece of UI state" in [state.md](state.md).
- **Invalid HTML nesting:** a `<div>` inside a `<p>`, or a `<button>` inside a `<button>`. The browser repairs the HTML before React hydrates it.

## Render the same output, then update after mount on purpose

When a value can only be known in the browser, render a neutral placeholder on the server and in the first client render, then update it. Make the placeholder take the same space as the final content so the page doesn't shift.

For values from an external source, such as a media query or online status, use `useSyncExternalStore` with a server snapshot. React uses the server snapshot during hydration and switches to the browser value right after.

```tsx
function subscribe(callback: () => void) {
  const query = window.matchMedia('(max-width: 767px)')
  query.addEventListener('change', callback)
  return () => query.removeEventListener('change', callback)
}

function useIsMobile() {
  return useSyncExternalStore(
    subscribe,
    () => window.matchMedia('(max-width: 767px)').matches,
    () => false, // server snapshot: render the desktop layout first
  )
}
```

Prefer CSS media queries over JavaScript when only the layout changes. CSS needs no hydration step.

## Pass time-dependent values from the server

For dates, format on the server with an explicit locale and time zone and pass the string as a prop, or format on the client with the same explicit locale and time zone. Don't rely on the runtime default on either side. See [web/i18n.md](web/i18n.md).

For relative times that must be current, render the absolute time first and switch to the relative time after mount.

## Set values needed before first paint with an inline script

When the first paint must reflect a browser-only value, such as a stored theme, reading it in an effect causes a visible flash. Instead, render an inline script that sets the value on the DOM before React hydrates. Mark the element it changes with `suppressHydrationWarning`, because the script changes an attribute React didn't render.

```tsx
<html lang="en" suppressHydrationWarning>
  <head>
    <script
      dangerouslySetInnerHTML={{
        __html: `try{document.documentElement.dataset.theme=localStorage.getItem('theme')??'light'}catch{}`,
      }}
    />
  </head>
  <body>{children}</body>
</html>
```

Many projects already use a library for this, such as `next-themes`. Use it if it's installed. Keep the script static. Never interpolate user input into it.

Adapted from [rendering-hydration-no-flicker](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28quality%29/react-best-practices/rules/rendering-hydration-no-flicker.md).

## Use suppressHydrationWarning only as a last resort

`suppressHydrationWarning` silences the warning for one element's own attributes and text, one level deep. It doesn't fix the mismatch. Use it only when the difference is expected, small, and can't be removed, such as a single timestamp that must show the current time. Don't put it on a container to silence warnings from its children.

**Avoid:**

```tsx
<div suppressHydrationWarning>
  <PriceList prices={prices} />
</div>
```

**Acceptable, for one unavoidable text node:**

```tsx
<time dateTime={iso} suppressHydrationWarning>
  {formatTime(iso)}
</time>
```

Adapted from [rendering-hydration-suppress-warning](https://github.com/tech-leads-club/agent-skills/blob/main/packages/skills-catalog/skills/%28quality%29/react-best-practices/rules/rendering-hydration-suppress-warning.md). The original treats suppression as the fix for expected mismatches; this version makes removing the mismatch the default.
