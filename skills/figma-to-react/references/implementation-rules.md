# Implementation rules

## Layout and responsiveness

- Translate Figma Auto Layout, alignment, gaps, padding, and sizing constraints into the application's existing layout patterns. Use absolute positioning for elements that actually overlay or anchor independently of the layout.
- Size layout frames and content blocks as agreed in the fixed sizes section of the [preflight record](preflight.md#preflight-record). Use the application's responsive conventions where the design leaves a gap.

## Text

- Render every user-visible string through the application's translation function, with the keys agreed in the strings section of the [preflight record](preflight.md#preflight-record). This includes `aria-label`, `placeholder`, `alt`, `title`, and toast and error messages.

## Components and properties

- Use the component resolution agreed for each row in the components section of the [preflight record](preflight.md#preflight-record). Use the [design-system skill](../../design-system/SKILL.md) to compose components from the installed package. Map Figma properties to supported React props and preserve the intended semantics and interaction behavior.
- Check each available Code Connect mapping against the installed API. Use the mapped component where supported. If the requested variant is unavailable, check whether a supported variant or composition meets the design and behavior. Report the gap and seek guidance before building a replacement or changing the shared library.
- Keep feature-specific data and behavior in the owning application module. Use the application's token and styling guidance when matching the design.

## Load and interaction behavior

- Implement the load rules and interaction outcomes described in the written specifications or acceptance criteria. Use the applicable existing application behavior when updating a view. Figma provides visual states and layout. Use the written requirements for business rules, side effects, and state transitions.
- On load, use the supplied data or the established source for the view. If neither is available and a mock was agreed in preflight, use a temporary dataset shaped by the existing or agreed API contract. Keep the fixture separate from data access so it can be replaced once the user supplies the real dataset or source.
- Resolve unspecified interaction outcomes in preflight. Preserve existing behavior and implement any agreed temporary handler as a clearly identified placeholder. Record what will replace it in the handoff.
- Gate each entry point listed in the release state section of the [preflight record](preflight.md#7-release-state) behind its agreed flag. Gate the entry point, not the logic beneath it, so tests still exercise the logic. Add one test for each flagged entry point that shows it's absent with the flag off.

## Tests

- Write unit tests in `tests/unit/<module>/` for pure functions, such as formatters and date math, and for a single component's states and callbacks driven by its props, including its loading, empty, and error states.
- Write an integration test in `tests/integration/<module>/` for each new or changed route. Render the composition `page.tsx` builds, including its real store provider, `QueryClientProvider`, and module hooks. Mock only the network and auth boundary. Cover what only the full composition can show: server data reaching the rendered view, and each user flow that passes through more than one layer, such as a click that runs a mutation and updates the store and the view. `tests/integration/offers/offer-flows.test.tsx` is an example.

## Assets

- Import icons from `lucide-react` and match the design by meaning. If there is no suitable match, flag the gap during preflight and show the closest Lucide alternative. If an exact Figma SVG is needed, present it as an exception and ask for explicit approval before downloading or adding it, in accordance with `AGENTS.md`.
- Reuse an exact asset already available in the application or its installed library. Obtain missing static assets other than icons, such as illustrations, logos, and photography, using the Figma MCP response instructions and store them according to the application's conventions. If suitable imagery is still missing, ask whether to use a Figma SVG or bitmap when available, or an approved temporary stock placeholder. Keep data-driven imagery connected to its application data.
- Preserve the asset's proportions, intended placement, and accessibility treatment. Keep temporary Figma URLs out of runtime code and use reference screenshots for visual comparison.
