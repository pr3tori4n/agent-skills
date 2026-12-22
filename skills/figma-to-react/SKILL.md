---
name: figma-to-react
description: Use when implementing or updating React UI in a BaT React application that uses @bringatrailer-dev/bat-common-react from a Figma URL, frame, node, or design reference.
---

# Figma-to-React implementation

## Expected inputs

- A Figma URL or node that identifies the view or component.
- The component library used by the current application, as identified through the design-system skill.
- Written specifications or acceptance criteria for what happens on initial load and when the user interacts with the UI. Use any supplied dataset or existing application data source referenced by those requirements.

Use the supplied inputs to validate assumptions with the user before implementing. Agree on any temporary data or behavior placeholders during preflight.

## Process

1. Read the current application's `AGENTS.md` and load the applicable Figma design-to-code guidance. Use Figma MCP to retrieve the target node's design context and screenshot.
2. Analyze the frame hierarchy, layout, responsive variants, interaction states, and assets. If the response is incomplete or truncated, use `get_metadata` to find the relevant child node IDs, then call `get_design_context` for those nodes. Keep the parent screenshot as the reference for the overall layout. Read the written specifications and identify the required load behavior and outcome of each user interaction.
3. Use the [design-system skill](../design-system/SKILL.md) to identify existing components and tokens.
4. Consult Figma Code Connect mappings when available. Continue with design-system discovery if there is no mapping.
5. Confirm the corresponding React APIs and supported variants in the current application's installed package. If a required capability is missing, check whether a newer `bat-common-react` release has it, as described in the preflight, then follow the design-system skill's steps for missing components or variants.
6. Compare the design's global assumptions against the application's Tailwind configuration and global stylesheet: font family, color tokens, breakpoints, and base spacing. Report any mismatch and name the file that sets it before building against it. Do not absorb a global mismatch into local overrides.
7. Run the [preflight](references/preflight.md): fill in every section of the preflight record, then send the preflight message. Don't write code that depends on an unanswered question.
8. Implement the agreed UI and behavior using existing components, tokens, and assets. Follow the [implementation rules](references/implementation-rules.md). For a multi-section view, compare the first complete section in the browser with Figma before implementing the remaining sections.
9. Check the implementation against the application's architecture and styling conventions. Run the relevant code checks.
10. Run the application and open the actual route or view with representative data and state.
11. Capture a browser screenshot and compare it with Figma using the [visual validation checklist](references/visual-validation.md).
12. Correct material discrepancies and recheck the affected view and states.
13. Run the [verification checklist](references/verification-checklist.md). Fix P0 and P1 misses, then rerun the affected items.
14. Report what is implemented, the checklist results, which placeholders remain, and any verification blockers. Include the preflight record and the design confirmation table in the handoff, updated to match what you built. Carry forward any outstanding data or interaction decisions. Also write the handoff to `$(git rev-parse --git-common-dir)/pr-organizer/handoff-<slug>.md` in the [pr-organizer handoff format](../pr-organizer/references/handoff-format.md), and tell the user they can run the pr-organizer skill to split the changes into a stack of pull requests.
