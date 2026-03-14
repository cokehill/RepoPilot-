# Contributing to RepoPilot

Thank you for your interest in contributing! RepoPilot is an open-source project and every contribution — bug fixes, feature ideas, documentation, and tests — is genuinely appreciated.

---

## Table of Contents

1. [Code of Conduct](#code-of-conduct)
2. [How to Fork the Project](#how-to-fork-the-project)
3. [Setting Up Locally](#setting-up-locally)
4. [Creating Issues](#creating-issues)
5. [Submitting Pull Requests](#submitting-pull-requests)
6. [Coding Style](#coding-style)
7. [Commit Message Format](#commit-message-format)
8. [Getting Help](#getting-help)

---

## Code of Conduct

Be kind and respectful. We follow the [Contributor Covenant](https://www.contributor-covenant.org/). Harassment or exclusionary behaviour will not be tolerated.

---

## How to Fork the Project

1. Click **Fork** on the top-right of the GitHub repository page.
2. Clone your fork locally:

```bash
git clone https://github.com/YOUR-USERNAME/repo-pilot.git
cd repo-pilot
```

3. Add the upstream remote so you can pull future changes:

```bash
git remote add upstream https://github.com/original-owner/repo-pilot.git
```

---

## Setting Up Locally

```bash
# Install dependencies
npm install

# Copy the environment template and fill in your values
cp .env.example .env

# Run the test suite to confirm everything works
npm test
```

You will need a GitHub Personal Access Token with `repo` scope. See the README for instructions on generating one.

---

## Creating Issues

Before opening a new issue, please search existing issues to avoid duplicates.

When opening an issue, use one of these types:

- **Bug report** — describe what happened, what you expected, and steps to reproduce.
- **Feature request** — explain the use-case and why the feature would benefit others.
- **Documentation** — point to what is unclear or missing.

Use the labels in `issues.md` as a guide to set the right complexity and scope.

---

## Submitting Pull Requests

1. Create a new branch from `main`:

```bash
git checkout -b feat/your-feature-name
# or
git checkout -b fix/issue-42-stale-label-bug
```

2. Make your changes. Keep commits small and focused.

3. Run the tests:

```bash
npm test
```

4. Push your branch and open a Pull Request on GitHub.

5. **Every PR must include the following sections** in its description (RepoPilot checks for these!):

```markdown
## Description
<!-- What does this PR do? -->

## Testing
<!-- How did you verify your changes? -->

## Checklist
- [ ] I have read CONTRIBUTING.md
- [ ] My changes pass `npm test`
- [ ] I have updated documentation if needed
```

6. A maintainer will review and either merge, request changes, or explain why the PR cannot be accepted.

---

## Coding Style

- **No linter is enforced yet** (adding ESLint is listed in `issues.md` — feel free to contribute it!).
- Use 2-space indentation.
- Prefer `const` over `let`; avoid `var`.
- Add a JSDoc comment block (`/** … */`) above every exported function.
- Keep functions small and single-purpose.
- Avoid magic numbers — extract them into named constants or config values.
- Handle errors explicitly; never silently swallow exceptions.

---

## Commit Message Format

Use the [Conventional Commits](https://www.conventionalcommits.org/) style:

```
<type>(<scope>): <short summary>

[optional body]

[optional footer]
```

**Types:** `feat`, `fix`, `docs`, `test`, `refactor`, `chore`

**Examples:**

```
feat(labeler): support multiple labels per issue
fix(staleBot): handle repos with zero open issues
docs(readme): add GitHub Actions cron example
test(utils): add edge-case tests for daysSince
```

---

## Getting Help

- Browse existing [issues](https://github.com/your-username/repo-pilot/issues).
- Leave a comment on the issue you want to work on — a maintainer will confirm it is available.
- For general questions, open a Discussion on the GitHub Discussions tab.

We look forward to your contribution!
