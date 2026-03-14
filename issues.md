# RepoPilot — Open Issues for Contributors

Welcome! Below are 15 development issues open for contribution.
Each issue includes a description, the files to modify, and step-by-step guidance.
Pick one that matches your skill level and follow the steps in [CONTRIBUTING.md](CONTRIBUTING.md).

---

## Complexity Legend

| Tag      | Meaning                                                                |
|----------|------------------------------------------------------------------------|
| Trivial  | < 1 hour. Small, self-contained change. Great for first contributions. |
| Medium   | 2–4 hours. Requires understanding one or two modules.                  |
| High     | 1+ days. Spans multiple files or requires architectural knowledge.     |

---

## Trivial Issues

---

### Issue #1 — Fix typo and grammar in README.md

**Complexity:** Trivial

**Description:**
The README contains minor spelling mistakes and inconsistent capitalisation in a few headings. These make the project look less polished and may confuse new users.

**Scope:**
Documentation only. No code changes required.

**Files involved:**
- `README.md`

**Steps to complete:**
1. Read through the entire README carefully.
2. Identify any typos, grammar mistakes, or inconsistent headings.
3. Fix them in a single commit.
4. Open a PR with the title: `docs(readme): fix typos and grammar`.

---

### Issue #2 — Add missing JSDoc comments to utils.js

**Complexity:** Trivial

**Description:**
The `sleep()` function in `src/utils.js` has a JSDoc comment, but the `logger` object does not. All exported items should be documented so contributors know how to use them.

**Scope:**
Single file documentation.

**Files involved:**
- `src/utils.js`

**Steps to complete:**
1. Open `src/utils.js`.
2. Add a `/** … */` JSDoc block above the `logger` object explaining its properties (`info`, `warn`, `error`, `debug`).
3. Add a short `@example` tag showing usage.
4. Run `npm test` to confirm nothing breaks.
5. Open a PR with the title: `docs(utils): add JSDoc for logger object`.

---

### Issue #3 — Improve error messages in githubClient.js

**Complexity:** Trivial

**Description:**
The `catch` blocks in `src/githubClient.js` log `err.message`, but for HTTP errors from Axios the useful information is in `err.response.status` and `err.response.data`. The current messages can be cryptic.

**Scope:**
Error message improvement in one file.

**Files involved:**
- `src/githubClient.js`

**Steps to complete:**
1. Open `src/githubClient.js`.
2. In each `catch` block, check if `err.response` exists.
3. If it does, log the HTTP status code and the GitHub API error message from `err.response.data.message`.
4. Fallback to `err.message` when no response is available (network error etc.).
5. Run `npm test` to confirm nothing breaks.
6. Open a PR with the title: `fix(githubClient): improve HTTP error messages`.

---

### Issue #4 — Add `.env.example` validation script

**Complexity:** Trivial

**Description:**
New contributors sometimes forget to set a required env variable and get a confusing runtime error. A quick script that checks `.env` against `.env.example` and warns about missing keys would save confusion.

**Scope:**
New standalone utility script.

**Files involved:**
- New file: `scripts/checkEnv.js`
- `package.json` (add a `"check-env"` script entry)

**Steps to complete:**
1. Create `scripts/checkEnv.js`.
2. Read the keys from `.env.example` (strip comments and blank lines).
3. Check each key exists in `process.env`.
4. Print a warning for each missing key.
5. Exit with code 1 if any key is missing.
6. Add `"check-env": "node scripts/checkEnv.js"` to `package.json` scripts.
7. Open a PR with the title: `feat(scripts): add env validation script`.

---

### Issue #5 — Apply multiple labels per issue in labeler

**Complexity:** Trivial

**Description:**
`src/issueManager.js` — `labelIssuesByKeywords()` — applies only the **first** matching label rule and then `break`s out of the loop. An issue titled "Bug: crash when editing docs" matches both `bug` and `documentation` rules but only gets `bug`.

**Scope:**
Single function change.

**Files involved:**
- `src/issueManager.js`

**Steps to complete:**
1. Open `src/issueManager.js`.
2. Find the `for…of` loop over `config.labeler.rules`.
3. Remove the `break` statement so all matching rules are evaluated.
4. Collect all matched labels into an array.
5. Filter out labels already applied to the issue.
6. Call `github.addLabels(issue.number, matchedLabels)` once with all new labels.
7. Update the `labelled` counter to count labels applied, not issues.
8. Run `npm test`.
9. Open a PR with the title: `fix(labeler): apply all matching labels instead of first only`.

---

## Medium Issues

---

### Issue #6 — Add retry logic for API failures

**Complexity:** Medium

**Description:**
The GitHub API occasionally returns `502 Bad Gateway` or `503 Service Unavailable` responses due to transient infrastructure issues. Currently RepoPilot throws immediately on the first failure. Adding exponential-backoff retry logic would make the tool much more resilient.

**Scope:**
New utility function + integration into `githubClient.js`.

**Files involved:**
- `src/utils.js` (add a `withRetry()` helper)
- `src/githubClient.js` (wrap API calls with `withRetry()`)

**Steps to complete:**
1. In `src/utils.js`, implement a `withRetry(fn, maxAttempts, baseDelayMs)` function.
2. On failure, wait `baseDelayMs * 2^attempt` milliseconds before retrying.
3. Only retry on status codes `429`, `500`, `502`, `503`, `504`.
4. After `maxAttempts` failures, re-throw the last error.
5. Export `withRetry` from `utils.js`.
6. In `src/githubClient.js`, wrap each API call with `withRetry`.
7. Add a test in `tests/automation.test.js` that mocks a failing function and verifies retries.
8. Open a PR with the title: `feat(githubClient): add exponential-backoff retry logic`.

---

### Issue #7 — Add configuration file validation

**Complexity:** Medium

**Description:**
If a user sets `STALE_DAYS=banana` or omits `GITHUB_TOKEN`, the tool fails with a confusing runtime error far from the source of the problem. `src/config.js` should validate its own output on startup and throw descriptive errors immediately.

**Scope:**
`config.js` validation function.

**Files involved:**
- `src/config.js`
- `examples/runAutomation.js` (optional: call `validateConfig()` at startup)

**Steps to complete:**
1. In `src/config.js`, write a `validateConfig(cfg)` function.
2. Check that `cfg.github.token` is a non-empty string.
3. Check that `cfg.github.owner` and `cfg.github.repo` are non-empty strings.
4. Check that `cfg.stale.staleDays` is a positive integer.
5. Check that `cfg.pr.requiredSections` is a non-empty array.
6. Throw an error with a clear message for each violation.
7. Call `validateConfig(config)` at the bottom of `config.js` so the check runs on `require`.
8. Update `examples/runAutomation.js` to catch this error with a friendly message.
9. Open a PR with the title: `feat(config): add startup config validation`.

---

### Issue #8 — Add a structured logging system

**Complexity:** Medium

**Description:**
`src/utils.js` has a simple `logger` that wraps `console.log`. It has no log levels, no timestamps, and no way to suppress verbose output. Replacing it with a lightweight structured logger (or wrapping a library like `pino`) would make the tool much more useful in production CI environments.

**Scope:**
Replace `logger` in `utils.js`, update all callers.

**Files involved:**
- `src/utils.js`
- All files that call `logger.*`

**Steps to complete:**
1. Install `pino` as a dependency: `npm install pino`.
2. In `src/utils.js`, replace the hand-rolled `logger` with a `pino` instance.
3. Configure it to read the log level from a new `LOG_LEVEL` env variable (default: `info`).
4. Add `LOG_LEVEL=info` to `.env.example`.
5. Implement `logger.debug()` (currently a no-op).
6. Ensure all existing `logger.info`, `logger.warn`, `logger.error` calls still work.
7. Update the README to document the `LOG_LEVEL` variable.
8. Open a PR with the title: `feat(utils): replace console logger with pino`.

---

### Issue #9 — Load labeler rules from an external JSON file

**Complexity:** Medium

**Description:**
Label rules are currently hardcoded in `src/config.js`. Users who want custom rules must edit source code. Loading rules from a JSON config file (e.g. `.repopilot.json`) would make the tool far more configurable without code changes.

**Scope:**
New JSON config loader, update `config.js` and `issueManager.js`.

**Files involved:**
- `src/config.js`
- `src/issueManager.js`
- New file: `.repopilot.example.json`

**Steps to complete:**
1. Create `.repopilot.example.json` with a `labelerRules` array in the same format as the hardcoded rules.
2. In `src/config.js`, attempt to `require` a `.repopilot.json` from the project root.
3. If the file exists, merge its `labelerRules` with (or replace) the default rules.
4. If the file does not exist, fall back to the hardcoded defaults gracefully.
5. Update `README.md` to document this config file.
6. Add a test that loads a custom rules file and verifies the right labels are applied.
7. Open a PR with the title: `feat(config): load labeler rules from .repopilot.json`.

---

### Issue #10 — Set up Jest as the test runner

**Complexity:** Medium

**Description:**
`tests/automation.test.js` uses a hand-rolled micro-harness. Switching to Jest gives access to `expect()` matchers, `--watch` mode, coverage reports, and mock utilities — and makes the project feel more professional.

**Scope:**
Test infrastructure only. Existing test logic should be migrated, not rewritten.

**Files involved:**
- `package.json`
- `tests/automation.test.js`

**Steps to complete:**
1. Install Jest: `npm install --save-dev jest`.
2. Add `"test": "jest"` to `package.json` scripts.
3. Rewrite `tests/automation.test.js` using `describe()` / `it()` / `expect()`.
4. Ensure all existing assertions are preserved.
5. Verify `npm test` passes with zero failures.
6. Add a `jest.config.js` if needed for path aliases.
7. Open a PR with the title: `test: migrate to Jest`.

---

## High Issues

---

### Issue #11 — Implement proper GitHub API pagination

**Complexity:** High

**Description:**
All `get*` functions in `src/githubClient.js` request `per_page=100` and return only the first page. Repositories with more than 100 open issues or PRs will silently have their data truncated. The GitHub API signals additional pages through a `Link` response header.

**Scope:**
Requires modifying `githubClient.js` and potentially all callers.

**Files involved:**
- `src/githubClient.js`
- `src/issueManager.js`
- `src/prManager.js`

**Steps to complete:**
1. Write a `paginate(url, params)` helper in `githubClient.js` that:
   - Makes an initial request.
   - Parses the `Link` response header for a `rel="next"` URL.
   - Follows the next URL and concatenates results until no `next` link exists.
2. Replace all direct `.get(…, { params: { per_page: 100 } })` calls with `paginate(…)`.
3. Export `paginate` if it needs to be tested.
4. Add tests for the `Link` header parser (can be a pure function).
5. Document the change in the README architecture section.
6. Open a PR with the title: `feat(githubClient): implement full API pagination`.

---

### Issue #12 — Build a CLI interface for RepoPilot

**Complexity:** High

**Description:**
RepoPilot is currently invoked by editing `examples/runAutomation.js` or running individual bot scripts. A proper CLI (using `commander` or `yargs`) would let users run specific tasks from the terminal without touching source files:

```bash
repopilot label         # run labeler only
repopilot stale         # run stale bot only
repopilot run-all       # run everything
repopilot summary       # print contributor summary
```

**Scope:**
New `bin/` folder, CLI entry point, integration with existing modules.

**Files involved:**
- New file: `bin/repopilot.js`
- `package.json` (add `"bin"` field)
- Potentially update `src/automationEngine.js`

**Steps to complete:**
1. Install `commander`: `npm install commander`.
2. Create `bin/repopilot.js` with a shebang line (`#!/usr/bin/env node`).
3. Define commands: `label`, `stale`, `welcome`, `pr-check`, `summary`, `run-all`.
4. Each command should call the appropriate function from `issueManager` or `prManager`.
5. Add `"bin": { "repopilot": "./bin/repopilot.js" }` to `package.json`.
6. Make `bin/repopilot.js` executable: `chmod +x bin/repopilot.js`.
7. Update `README.md` with CLI usage examples.
8. Open a PR with the title: `feat(cli): add CLI interface with commander`.

---

### Issue #13 — Convert project to TypeScript

**Complexity:** High

**Description:**
RepoPilot is written in plain JavaScript. Converting to TypeScript would catch a whole class of bugs at compile time, improve editor autocomplete, and make the codebase more welcoming to contributors who expect typed projects. All existing functionality must be preserved.

**Scope:**
Full codebase migration.

**Files involved:**
- All `.js` files in `src/`, `automation/`, `examples/`, `tests/`
- `package.json`
- New: `tsconfig.json`

**Steps to complete:**
1. Install TypeScript and type definitions: `npm install --save-dev typescript @types/node`.
2. Run `npx tsc --init` and configure `tsconfig.json` for a Node.js project.
3. Rename all `.js` files to `.ts`.
4. Add explicit types to function parameters and return values.
5. Define interfaces for GitHub API response shapes (Issue, PullRequest, Contributor, etc.).
6. Fix all TypeScript compiler errors (`npx tsc --noEmit`).
7. Update `package.json` scripts to compile before running.
8. Update `README.md` with the new build step.
9. Open a PR with the title: `feat: convert project to TypeScript`.

---

### Issue #14 — Add GitHub GraphQL API support

**Complexity:** High

**Description:**
RepoPilot uses the GitHub REST API exclusively. The GitHub GraphQL API can fetch much more data in a single request (e.g., an issue's labels, comments, and author in one query), which would reduce the number of HTTP calls and the risk of hitting rate limits. A GraphQL client should be added alongside the existing REST client.

**Scope:**
New module; does not replace `githubClient.js` but augments it.

**Files involved:**
- New file: `src/githubGraphQLClient.js`
- `src/issueManager.js` (update `generateContributorSummary` to use GraphQL)
- `package.json`

**Steps to complete:**
1. Install `@octokit/graphql`: `npm install @octokit/graphql`.
2. Create `src/githubGraphQLClient.js` with a pre-configured GraphQL client.
3. Implement a `getRepositoryStats()` function that fetches issue count, PR count, and star count in a single query.
4. Implement a `getContributorsGraphQL()` function as an alternative to the REST version.
5. Update `generateContributorSummary` in `issueManager.js` to use the GraphQL version.
6. Document the new module in `project_explanation.txt` and `README.md`.
7. Open a PR with the title: `feat(graphql): add GitHub GraphQL API client`.

---

### Issue #15 — Add parallel task execution with rate-limit awareness

**Complexity:** High

**Description:**
`src/automationEngine.js` runs tasks sequentially. For large repositories this is slow. Tasks could run concurrently using `Promise.allSettled()`, but doing so naively risks hitting GitHub's API rate limit (5,000 requests per hour for authenticated users). The solution requires fetching the rate-limit status before execution and throttling accordingly.

**Scope:**
`automationEngine.js`, `githubClient.js`, new rate-limit utility.

**Files involved:**
- `src/automationEngine.js`
- `src/githubClient.js` (add `getRateLimit()`)
- `src/utils.js` (add throttling helper)

**Steps to complete:**
1. Add a `getRateLimit()` function to `githubClient.js` that calls `GET /rate_limit`.
2. In `automationEngine.js`, fetch the rate limit at the start of `runAll()`.
3. If remaining requests are below a configurable threshold (e.g. 100), run tasks sequentially and warn.
4. Otherwise, run tasks concurrently using `Promise.allSettled()`.
5. Handle per-task rejections gracefully — a failing task should not cancel others.
6. Print a rate-limit status line in the final report.
7. Add `RATE_LIMIT_THRESHOLD=100` to `.env.example`.
8. Open a PR with the title: `feat(engine): parallel task execution with rate-limit awareness`.
