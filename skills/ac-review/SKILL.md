---
name: ac-review
description: Use when asked for a code review of a branch, PR, or set of changes, including reviews against acceptance criteria (AC), requirements, or a ticket.
---

# AC Review

Review a feature branch against a base branch and its acceptance criteria (AC).

## Inputs
- Feature branch
- Base branch
- Acceptance criteria
- Repository (Repo)

If any of these are missing from the prompt, ask for them before starting.
If the prompt is made with a single repo context, use that as the repo and don't request it. If it's from a context with multiple repos, prompt for which repos the ticket spans.

## Process
1. Fetch the latest changes and get the diff:
   ```
   git fetch origin
   git diff origin/<base>...<branch>
   ```
2. Determine what kind of codebase this is (AWS microservice, React/Next app, Playwright test suite, etc.) and use that context throughout the review.
3. Analyze what the change does and compare it against the AC.
4. Never change the current checkout; to run tests, use a separate worktree (`git worktree add ../review-<branch> origin/<branch>`), and state in the review if tests were not run.
5. Go through the tests added or changed in the diff one at a time. For each, ask what would have to break for it to fail; a test with no such answer, or one whose answer does not match its name, is low-value. Also check that the behavior it expects matches the AC; a test that expects the wrong behavior is an Incorrect test. Count them as you go. Review test files test by test, not as a block — thorough coverage in one area does not excuse a weak test in another. Report only the totals and the findings worth acting on, not a line per test.

## Review Criteria
- **Correctness**: Does the change do what the AC asks without breaking what already worked? Run every check below. Report each correctness issue under exactly one check name, at the severity the check sets.

  | Check | What it is | Severity |
  |---|---|---|
  | **Unmet AC** | A requirement or AC criterion is missing, partly delivered, or behaves differently from what the AC states. | P0 |
  | **Regression** | Behavior that worked on the base branch is broken or changed by this diff, outside what the AC asks to change. | By impact |
  | **Missed edge case** | An input, state, or condition that the AC's feature must handle but the AC does not spell out, and the code does not handle: empty or null input, maximum sizes, concurrent calls, a dependency error or timeout, an unauthenticated user. | By impact |
  | **Introduced edge case** | A new condition that did not exist before this diff, created by the change and left unhandled: a cache that can serve stale data, a new optional field that consumers can receive as null, a retry that can write twice. | P2 or P3 by impact |
  | **Incorrect test** | A test asserts behavior that contradicts the AC or the intended behavior, so it locks in a bug or would fail on a correct fix. | P1 |
  | **Missing core test** | No test exercises the main behavior an AC describes (the AC adds login and there are no login tests). | P2 |

  Set a by-impact severity from who is affected and whether they can recover:
  - **P0**: Data loss or corruption, an exploitable security issue, or a core flow broken for all users with no workaround.
  - **P1**: A main flow fails or gives wrong results for many users, or recovery needs a code fix or manual intervention.
  - **P2**: A secondary flow or a small set of users is affected, and a workaround exists or the system recovers on its own.
  - **P3**: Cosmetic or rarely hit, with no lasting effect.

  An Introduced edge case is P2 if its impact rates P2 or higher on this scale, and P3 otherwise. If it also causes data loss or an exploitable security issue, it is P0.
- **Test Coverage**: Does each test earn its place, and is behavior beyond the core covered? Missing core tests and incorrect tests are Correctness checks. Flag these patterns by name:
  - **Asserts nothing its name claims** — `it('uses 8000ms duration')` that only asserts the element rendered.
  - **Asserts a mock** — the thing under test is mocked out, so the test proves the mock renders.
  - **Change detector** — `not.toHaveClass('p-4')` pinning the value this diff removed; passes forever after merge.
  - **Redundant** — a weaker assertion the same diff has superseded elsewhere.
  - **Passes by construction** — the expected value is imported from, or rebuilt with, the code under test, so it tracks whatever the code does and stays green even when the value changes to a wrong one.
  - **Smoke test as coverage** — "it renders" standing in for a behavioural assertion.
  - **Asserts console output** — the test checks what was logged rather than what the code did.

  A pre-existing weak test that this diff makes newly fixable or newly redundant is in scope.
- **Scope**: Does the change stick to the stated ask, without bundling unrelated changes?
- **Simplicity**: Is the solution more complex than it needs to be, or over-engineered? Is there an approach that meets the ask with less complexity, less code, or less ambiguity?
- **Conventions & Best Practices**: Does the new code follow the project's existing coding patterns? Does it follow industry best practices for this type of codebase?
- **Compatibility**: Does the change break existing consumers (API or event shapes, database keys or schemas) without a migration or rollout plan?
- **Performance**: Does the change add unnecessary work or cost? Only flag issues with a real impact, not micro-optimizations.
  - AWS: DynamoDB scans where a query or index would work, missing pagination, N+1 calls to downstream services, sequential awaits that could run in parallel, heavy initialization inside the Lambda handler instead of outside it, large dependencies that slow cold starts.
  - React/Next: unnecessary re-renders (unstable props, missing memoization where it measurably matters), data-fetching waterfalls, client components that could be server components, large libraries added to the client bundle, missing `next/image` or lazy loading for heavy assets.
- **Security**: Does the change introduce a vulnerability or weaken existing protections?
  - AWS: IAM permissions broader than needed (wildcard actions or resources), secrets hardcoded or in plain environment variables instead of Secrets Manager or Parameter Store, unvalidated input reaching queries or downstream calls, sensitive data (PII, tokens) written to logs, public S3 or API exposure without authorization.
  - React/Next: secrets exposed through `NEXT_PUBLIC_` variables or client components, `dangerouslySetInnerHTML` with untrusted content, server actions or API routes missing authentication and authorization checks, user input used in redirects or URLs without validation.

## Output
- **Score**: Is the code as written ready to merge? Ready or Not Ready.
  - Not Ready if any AC is Not Met or there are any P0 or P1 issues.
- **AC Coverage**: List each criterion as Met or Not Met, with a one-line reason. Mark it Met when the required behavior works, even if the implementation has quality problems. Record quality problems in delivered code (edge cases, weak tests, style) under Issues with their own severity, not here. Every Not Met criterion also appears under Issues as a P0 Unmet AC.
- **Issues**: A bulleted list sorted by severity, P0 first; within a severity, list Correctness issues first, in the order of the Correctness table. Start each issue with its severity and tag in the form `**P1** · Correctness: Regression —`, write it as a short paragraph, and end with the file and line reference.
  - Tags: a correctness issue takes `Correctness:` and its check name. A test-quality issue takes `Test Coverage:` and its pattern name, or `Test Coverage` alone if no pattern fits. Any other issue takes its Review Criteria category (`Security`, `Scope`, `Performance`).
  - Each issue should describe 1) The Problem - what is wrong? For an Unmet AC, name the criterion. 2) The Impact - What users are affected, in what flow. Is the issue recoverable? For a by-impact severity, the affected users and recoverability must support the severity given. For a test finding, name the regression that could slip through or the valid change that could break the test. 3) The Recommended Fix - What code or architectural change would solve this problem? For non-trivial changes, point out a potential follow up action plan, such as a newly scoped ticket as a prerequisite, companion or next in line.
  - Example: **P1** · Correctness: Regression — `formatPrice` now returns an empty string for a zero amount, where the base branch returned `$0.00`. Every free item on the product listing page shows a blank price for all users until a fix ships. Restore the zero case with an explicit `amount === 0` branch and add a test for it. `src/utils/formatPrice.ts:42`
  - Example: **P3** · Test Coverage: Asserts nothing its name claims — The keyboard opening test bypasses keyboard activation. It dispatches `contextmenu` directly and would pass even if pressing the Menu key did nothing. Exercise the documented keyboard interaction in a browser. `ContextMenu.test.tsx:169`

  Severity levels:
  - **P0**: Must fix before merge. Critical impact issue that cannot hit production. An exploitable security issue, data loss or corruption, or an Unmet AC.
  - **P1**: Should fix before merge. A high impact issue. An Incorrect test, over-broad permissions, PII in logs, or breaking a documented project rule. Unnecessary complexity that requires a re-write.
  - **P2**: Should fix, can be a follow-up. Issue of moderate impact, not business critical. A Missing core test, weak or low-value tests, unnecessary complexity that can be iterated on, unrelated changes in the branch. An issue that pre-dates this branch - even if it under other circumstances would be rated higher severity.
  - **P3**: Nitpick. Style, naming, small improvements. Missing tests for non-core functionality (e.g., login is tested but not expired tokens or lockout).

  A correctness issue takes the severity its check sets. For any other issue that fits more than one level, use the highest.

  Where applicable, include a code block showing the suggested fix.

  If there are no issues, say so explicitly. Do not invent issues to fill this section.
- **Test Summary**: One line — tests added, tests changed, how many are low-value, and how many are incorrect, e.g. `14 added, 3 changed, 4 low-value, 1 incorrect`. Incorrect tests go under Issues as `Correctness: Incorrect test`. If the low-value count is above zero, those tests go under Issues with their pattern named, each with a recommendation to fix it — naming the assertion it should make instead — or to delete it outright. Do not list the sound ones anywhere.
