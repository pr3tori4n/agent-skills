# Preflight

The preflight has two outputs:

- The **preflight record**: your full inventory of strings, components, new paths, fixed sizes, tokens, and data. Build it as you work. It goes in the handoff, and the [verification checklist](verification-checklist.md) checks the finished work against it.
- The **preflight message**: the questions you need the user to answer before you write code. This is the only thing you send the user at the end of preflight.

## Process

1. Read the request, the Figma context and screenshot, repository guidance, and nearby implementations. Check existing routes, contracts, assets, and component APIs. If a missing input blocks discovery, ask for it first and continue the discovery that doesn't depend on it.
2. Fill in every section of the [preflight record](#preflight-record). If a section has nothing to list, write `None` and name the search that showed it, such as `None: no fixed widths on layout frames in node 123:456`.
3. Send the [preflight message](#preflight-message).
4. Don't write code that depends on an unanswered question. You can continue independent work.
5. Once the questions are answered, update the record with each answer, approved assumption, and placeholder, and what will replace each placeholder.

## Preflight message

The message has exactly these parts:

1. One sentence that names what you'll build and any input that's missing, such as written acceptance criteria.
2. One line per record section, with the counts that show the section was checked. For example:
   - Strings: I found 28 strings in the Figma and proposed 28 translation keys. 3 reuse existing keys.
   - Components: I found 7 components. 5 are installed `bat-common-react` exports, 1 needs a library upgrade (`Separator`, 2.9.0), and 1 exists only in shadcn/ui (`Label`).
   - New paths: 1 app route and 1 module, named in D2.
   - Fixed sizes: 4 fixed widths on layout frames, covered in D3.
   - Tokens: 2 values off-token. I'll use the nearest tokens and log them in the design confirmation table.
   - Data and behavior: no schema found, covered in D4.
   - Release state: 1 flag for UI that depends on the unbuilt endpoint, covered in D5.
3. The questions, numbered `D1`, `D2`, and so on. Put the questions that block the most work first.
4. One line saying you'll wait for answers before writing the affected code.

Write each question in this form:

> **D1. Question?** What you found, in one sentence. **Recommend:** your answer. **Alternative:** another viable answer, if one exists.

If a question depends on an earlier one, say so and give a fallback in case the earlier one goes the other way. Group related items into one question, such as all new paths, or all interactions with no stated outcome.

A finding becomes a question only when its record section below says so. Everything else in the record is settled: apply the rule for that section and record what you did.

## Preflight record

### 1. Strings

Every user-visible string goes through the application's translation function, with a key in its source locale file. This includes visible text, `aria-label`, `placeholder`, `alt`, `title`, and toast and error messages. Find the function and the locale files in nearby features. In bat-public-website, that's `useTranslation` from `react-i18next`, with keys in `src/i18n/locales/en.json`. Reuse existing keys where the text and meaning match.

| String | Figma node | Key (existing or proposed) | Interpolated values |
| --- | --- | --- | --- |

For the other locales, follow the application's documented translation workflow. In bat-public-website, that's `TRANSLATIONS_README.md`.

**Question when:** the application has no translation setup, or no documented workflow for the other locales.

### 2. Components

Add a row for every interactive, form, or status element in the design: buttons (including icon-only buttons), links, inputs, textareas, selects, checkboxes, radios, switches, labels, badges, pills, tags, tooltips, dialogs, menus, tabs, and tables. Layout and text elements such as `div`, `section`, `ul`, `p`, and headings don't need a row. Record an icon inside a control as part of that control's row, for example `Button` icon-only with Lucide `Star`.

| Figma node | Element | Resolution | Evidence |
| --- | --- | --- | --- |

Each resolution is one of these:

- **Installed export:** the `@bringatrailer-dev/bat-common-react` export and the variant or props that match the design.
- **Composition:** the installed exports combined to cover it.
- **Local UI:** a component in the application's `components/ui`.
- **Newer release:** the export exists in a newer `bat-common-react` release than the installed one. Name the version.
- **shadcn/ui, not in bat-common-react:** name the shadcn/ui component. Use the options in the [design-system skill](../../design-system/SKILL.md).
- **Custom:** state why no option above meets the design.

A raw HTML element such as `<button>`, `<label>`, `<select>`, `<input>`, or `<textarea>` is not a resolution for these elements.

To check for a newer release, compare the installed version in `package.json` with `npm view @bringatrailer-dev/bat-common-react version`. If the published version is newer, read its exports from a temporary folder. Run both commands from the application's root folder, because its `.npmrc` routes `@bringatrailer-dev` packages to the private registry:

```bash
npm pack @bringatrailer-dev/bat-common-react@latest --pack-destination <tmp>
tar -xzf <tmp>/bringatrailer-dev-bat-common-react-<version>.tgz -C <tmp> package/dist/index.d.mts
```

Read the exports, props, and variants from `<tmp>/package/dist/index.d.mts`.

For icons, give the Lucide icon name. If no Lucide icon matches, follow the asset options in the [implementation rules](implementation-rules.md).

Where a shared component's size or spacing differs from Figma, use it as shipped and add a row to the [design confirmation table](#design-confirmation-table).

**Question when:** a row resolves to a newer release (ask once about the upgrade, listing what it unlocks), shadcn/ui, or custom; a component needs a style override outside its supported props; or an icon or image needs a Figma asset download.

### 3. New paths

List every new folder under `src/app`, `src/app/api`, or `src/modules`, and every new route segment or route handler. Propose a name that follows a nearby example. List new files inside existing module folders too.

| Proposed path | Kind (app route, API route, module) | Nearby example |
| --- | --- | --- |

**Question when:** the list has a new folder, route segment, or route handler. Ask one question that lists the proposed paths, even when the names look obvious.

### 4. Fixed sizes

List every fixed width, height, minimum, or maximum that Figma sets on a layout frame or content block. Skip borders, radii, icon sizes, sizes a shared component sets itself, and spacing that maps to a token (spacing goes in section 5).

| Figma node | Figma value | Proposed treatment | Below the frame's width |
| --- | --- | --- | --- |

For each row, propose a responsive treatment from the application's patterns, such as `w-full` with a `max-w-*` limit, grid columns, `aspect-*`, or wrapping. Say what happens below the frame's width: wrap, stack, scroll, or hide.

**Question when:** the list has any rows. Ask one question: follow the Figma values exactly, or use the proposed treatment? Summarize the treatment in one sentence. If the design has no mobile frame, ask in the same question whether one exists.

### 5. Tokens

List conflicts between Figma and the application's tokens or global settings, with the Figma value, the nearest BaT token or configured value, and the visible effect. Use the nearest BaT token and add a row to the [design confirmation table](#design-confirmation-table).

| Figma node | Figma value | Nearest token | Visible effect |
| --- | --- | --- | --- |

**Question when:** no existing token comes close, so the design would need a new token or an arbitrary value.

### 6. Data and behavior

| Area | What to record |
| --- | --- |
| API contract and fixtures | The existing schema, generated types, or documented endpoint. If no schema exists, propose the minimum contract. |
| Pagination and freshness | For datasets that can be large, whether pagination is needed and whether it's server-driven. Reuse the established fetch pattern if it meets the freshness need. Ask if updates after the first fetch matter - ask what lag is acceptable and whether the workflow calls for TanStack Query polling or WebSocket push. |
| Dynamic properties | Where Figma shows one example of a value that can vary, the supported values, the source, and the fallback. For example: is a pictured flag fixed or driven by a country code, which countries are supported, and what shows for an unknown code? |
| Interactions | The outcome of each interaction in the written requirements, and any placeholder handler you propose. |

**Question when:** the contract or data source is unclear, or no schema exists (ask about the proposed contract before you create fixtures); updates after the first fetch may matter; a dynamic value's supported values, source, or fallback isn't stated; or an interaction has no stated outcome.

### 7. Release state

List each part of the UI that users would see before something it depends on has shipped, such as a backend endpoint that only a dev fixture stands in for. Each one needs a flag, so the work can merge without showing users a broken or empty feature. Name one flag per feature, following the application's env-var convention, such as `NEXT_PUBLIC_FEATURE_<NAME>`.

| Flag | Entry points it hides | Default | Remove when |
| --- | --- | --- | --- |

The flag hides the entry points, such as a search field, a tab, or a button, not the logic beneath them. It's off when unset. Register it the way the application registers env vars.

**Question when:** the list has any rows. Ask one question that names each flag, the entry points it hides, and what triggers its removal.

## Red flags

If you think one of these, stop and add the item to the record:

| Thought | What to do |
| --- | --- |
| "This label is simple enough for a plain `<label>`." | Add a component row. Raw HTML isn't a resolution. |
| "The installed package doesn't have it, so I'll build it." | Check for a newer release and shadcn/ui first. Custom work is a question. |
| "The icon button doesn't fit, so I'll use a button and an SVG." | Add the icon-only `Button` row and record what it can't match. |
| "The copy is a placeholder, so I'll translate it later." | Add the strings now. Placeholder copy still gets a key. |
| "The route or module name is obvious." | Add it to section 3. New paths are always a question. |
| "The design is desktop-only, so the pixel values are fine." | Add the sizes to section 4 and ask about mobile. |

## Design confirmation table

Record design discrepancies here, such as token conflicts and shared-component size differences. Include the table in the handoff, with one row per item and a link to the affected Figma node. Keep the status current and say who needs to confirm each open item. Record confirmed implementation decisions separately from open design questions.

| Figma node | Discrepancy | Proposed resolution | Status or owner |
| --- | --- | --- | --- |
| Frame or node link | Figma value or behavior and the relevant BaT token, setting, or capability | Recommended behavior and visible tradeoff | Open with design team, or agreed with the decision recorded |
