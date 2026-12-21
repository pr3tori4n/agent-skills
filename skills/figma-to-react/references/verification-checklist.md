# Verification checklist

Apply this checklist before handoff and again in code review. Check the finished work against the preflight record and the answers the user gave. Each item has a priority:

- **P0:** blocks handoff. Fix it, or get the user's approval and record it in the handoff.
- **P1:** fix it before handoff.
- **P2:** fix it, or record it in the handoff with the reason.

Report each item as passed, failed, or skipped, with the evidence: the command output, the file and line, or the reason you skipped it.

## Find the changed files

Run the searches below on the changed `.tsx` files. The searches find candidates. Read every hit and decide whether it's a miss.

```bash
FILES=$({ git diff --name-only HEAD; git ls-files --others --exclude-standard; } | grep -E '\.tsx$' | grep -v '/components/ui/')
```

## Checklist

1. **New paths were approved.** Every new folder under `src/app`, `src/app/api`, or `src/modules`, and every new route segment or route handler, matches a path the user approved in preflight record section 3. P0

   ```bash
   git ls-files --others --exclude-standard src/app src/modules | xargs -n1 dirname | sort -u
   ```

2. **Shared components replace raw elements.** No raw `<button>`, `<label>`, `<select>`, `<input>`, or `<textarea>` where a `bat-common-react` export, local UI component, or agreed shadcn/ui component covers it. Every component matches its row in preflight record section 2. P0

   ```bash
   grep -nE '<(button|label|select|input|textarea)([ >/]|$)' $FILES
   ```

3. **Strings are translated.** Every user-visible string, including `aria-label`, `placeholder`, `alt`, `title`, and toast and error messages, goes through the translation function. Each key exists in the source locale file, and the rendered view shows text, not raw keys. P1

   ```bash
   grep -nE "(aria-label|placeholder|alt|title|label|text)=\"[^\"{]*[A-Za-z]" $FILES
   grep -nE "(label|title|text|message|placeholder|description): '[A-Z]" $FILES
   grep -nE ">[[:space:]]*[A-Z][a-z]+([[:space:]][A-Za-z]+)*[[:space:]]*<|^[[:space:]]+[A-Z][a-z]+( [A-Za-z]+)*[.!?]?$" $FILES
   ```

4. **Fixed sizes follow the agreed treatment.** Layout sizes match preflight record section 4. No arbitrary pixel or rem values appear unless the handoff records an approved exception. P1

   ```bash
   grep -nE "\[[0-9.]+(px|rem)\]" $FILES
   ```

5. **Responsive behavior works.** At each of the application's breakpoints, the view wraps, stacks, scrolls, or hides as agreed in preflight record section 4, with no overflow. Use the [visual validation](visual-validation.md) steps. P1

6. **Routes have an integration test.** Each new or changed route has a test in `tests/integration/<module>/` that renders the composition `page.tsx` builds and mocks only the network and auth boundary. It covers server data reaching the rendered view and each user flow that passes through more than one layer. Unit tests in `tests/unit/<module>/` cover the utilities and single components, including their loading, empty, and error states. No case is tested at both levels. P1

   ```bash
   git ls-files --others --exclude-standard src/app tests/integration
   npm test -- tests/integration/<module>
   ```

7. **Tokens replace raw values.** No hex colors or arbitrary values where a BaT token or Tailwind utility covers the need. Token conflicts use the nearest token recorded in preflight record section 5, and each one has a row in the design confirmation table. P2

   ```bash
   grep -nE "\[#[0-9a-fA-F]{3,8}\]|#[0-9a-fA-F]{6}\b" $FILES
   ```

8. **Custom components have a recorded gap.** Each custom component or shadcn/ui addition matches a question the user answered in preflight, and the handoff names the gap it fills. P2

9. **Icons come from Lucide.** No downloaded or inline SVG icon unless the user approved it in preflight. P2

   ```bash
   grep -nE "<svg|\.svg['\"]" $FILES
   ```

10. **Placeholders are marked.** Mock data and placeholder handlers use a `__mocks__/` folder or a `.mock.` filename, and the handoff lists what replaces each one. P2
