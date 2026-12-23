# Handoff file format

Any skill or agent session that produces a large change can write this optional file to help PR Organizer split it. The split works without it.

Save it as `$(git rev-parse --git-common-dir)/pr-organizer/handoff-<slug>.md`. Git never commits files there, and every worktree of the repo can read them. Every section is optional.

```markdown
# Handoff: <topic>

## Requirements
- DTE-REQ-003: The Text pill opens Document text; the magnifying glass opens Classification.

## Decisions
- D7: Upgrade bat-common-react to 2.9.0 in its own commit.

## Release state
| Flag | Entry points it hides | Default | Remove when |
| --- | --- | --- | --- |
| NEXT_PUBLIC_FEATURE_DOCUMENT_TEXT | Gallery search field, Text pill, Image Details tabs | Off | The gallery service ships the document-text endpoint |

## Placeholders
- src/modules/gallery/api/document-text-fixture.ts: dev-only fixture; delete when the endpoint ships.

## Verification
- Lint, typecheck, and 666 unit tests passed. Not checked: visual comparison with Figma.
```
