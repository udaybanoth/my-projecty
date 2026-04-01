# Using Agents in Pull Requests

This guide explains how to use GitHub Copilot agents and other AI agents within the pull request workflow. Agents can help automate reviews, generate summaries, assist with coding tasks, and improve collaboration.

---

## Table of Contents

1. [Overview of Available Agents](#overview-of-available-agents)
2. [How to Invoke Agents](#how-to-invoke-agents)
3. [Use Cases for Each Agent Type](#use-cases-for-each-agent-type)
4. [Examples](#examples)
5. [Best Practices](#best-practices)

---

## Overview of Available Agents

The following agents are available within GitHub's pull request workflow:

| Agent | Trigger | Description |
|-------|---------|-------------|
| **GitHub Copilot** | `@github-copilot` | AI coding assistant that can review code, suggest fixes, explain changes, and generate summaries. |
| **Copilot Reviewer** | Assigned as a reviewer | Performs automated code review, flags potential issues, and suggests improvements. |
| **Custom Workflow Agents** | GitHub Actions triggers | Automated bots defined in `.github/workflows/` that run on PR events (e.g., linting, testing, labeling). |
| **GitHub Actions Bots** | Workflow automation | Built-in bots such as `github-actions[bot]` that post comments based on CI results. |

---

## How to Invoke Agents

### Mentioning Copilot in a PR Comment

To get Copilot's help in a PR comment or review thread, **mention** it using the `@` syntax:

```
@github-copilot Can you explain what this function does?
```

```
@github-copilot Please suggest a fix for this bug.
```

### Requesting a Copilot Code Review

1. Open the pull request.
2. In the **Reviewers** section on the right sidebar, click the gear icon.
3. Search for and select **Copilot** as a reviewer.
4. Copilot will analyze the diff and leave review comments automatically.

### Triggering Workflow Agents via GitHub Actions

Workflow agents are triggered automatically by events defined in `.github/workflows/`. Common triggers include:

```yaml
on:
  pull_request:
    types: [opened, synchronize, reopened]
```

You can also trigger a workflow manually via the **Actions** tab or by adding a specific label to a PR.

### Using Slash Commands (where supported)

Some integrations support slash commands directly in PR comments:

```
/copilot review
/copilot summarize
/copilot fix
```

> **Note:** Slash command availability depends on your GitHub plan and enabled features.

---

## Use Cases for Each Agent Type

### GitHub Copilot

- **Code explanation** — Ask Copilot to explain a complex diff or unfamiliar code block.
- **Bug investigation** — Ask Copilot to identify potential issues in the changed lines.
- **Refactoring suggestions** — Request improvements for readability or performance.
- **Writing PR descriptions** — Copilot can draft a summary of the changes made.
- **Answering questions** — Use it as a knowledgeable assistant in comment threads.

### Copilot Reviewer (Automated Code Review)

- **Consistency checks** — Ensures code follows patterns already present in the repository.
- **Security hints** — Flags potentially unsafe code patterns.
- **Best practice enforcement** — Highlights deviations from common best practices.
- **Test coverage reminders** — Points out missing tests for new logic.

### Custom Workflow Agents (GitHub Actions)

- **Linting and formatting** — Automatically check code style (e.g., ESLint, Prettier, Flake8).
- **Automated testing** — Run unit and integration tests on every commit pushed to the PR.
- **Security scanning** — Run tools like CodeQL, Snyk, or Dependabot on the PR diff.
- **Auto-labeling** — Apply labels to PRs based on changed files or commit messages.
- **Deployment previews** — Spin up a preview environment for every PR automatically.

### GitHub Actions Bots

- **Status reporting** — Post pass/fail results for CI checks directly in the PR timeline.
- **Auto-merge** — Automatically merge PRs that pass all required checks.
- **Stale PR management** — Comment on or close PRs that have been inactive for too long.

---

## Examples

### Example 1 — Ask Copilot to Summarize a PR

Post the following comment on a pull request:

```
@github-copilot Please provide a summary of the changes in this PR.
```

Copilot will respond with a human-readable description of what was changed, why it matters, and any potential risks.

---

### Example 2 — Ask Copilot to Review a Specific File

In a review comment on a specific line or file, write:

```
@github-copilot Can you review this file for potential null pointer issues?
```

---

### Example 3 — Automated Linting Workflow

Create `.github/workflows/lint.yml` to run a linter on every PR:

```yaml
name: Lint

on:
  pull_request:
    branches: [main]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
      - run: npm run lint
```

The `github-actions[bot]` will automatically post the results as a check on the PR.

---

### Example 4 — Auto-label PRs by Changed Files

```yaml
name: Auto Label

on:
  pull_request:
    types: [opened, synchronize]

jobs:
  label:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/labeler@v5
        with:
          repo-token: ${{ secrets.GITHUB_TOKEN }}
```

Define your labeling rules in `.github/labeler.yml`:

```yaml
documentation:
  - docs/**
  - '**/*.md'

backend:
  - src/api/**
  - src/server/**
```

---

### Example 5 — Using Copilot in a PR Description

When opening a pull request, you can paste a prompt like:

> **What does this PR do?**
> @github-copilot Summarize the changes in this pull request for me.

Copilot will help you fill in the description before you submit.

---

## Best Practices

### 1. Use Agents Early and Often
Invoke Copilot or automated checks as soon as a PR is opened — not just before merging. Catching issues early reduces the cost of fixing them.

### 2. Be Specific in Agent Prompts
Instead of asking a vague question, give the agent context:

✅ `@github-copilot Is there a risk of SQL injection in the `getUserById` function?`

❌ `@github-copilot Look at this.`

### 3. Don't Rely Solely on Agents
Agents are tools to assist human reviewers, not replace them. Always have at least one human review before merging important changes.

### 4. Review Agent Suggestions Critically
AI agents can be wrong. Treat their suggestions as a starting point, verify recommendations before applying them, and use your own judgment.

### 5. Standardize Workflow Agents Across the Team
Define workflow agents in `.github/workflows/` and commit them to the repository. This ensures every contributor uses the same checks automatically.

### 6. Keep Prompts in PR Templates
Add common agent invocations to your PR template (`.github/pull_request_template.md`) so contributors remember to use them:

```markdown
## Summary
<!-- @github-copilot Summarize the changes in this PR -->

## Testing
<!-- Describe how you tested this change -->

## Checklist
- [ ] Tests pass
- [ ] Documentation updated
```

### 7. Monitor Agent Feedback Over Time
Review the comments and suggestions made by agents across multiple PRs. Use patterns in their feedback to improve your team's coding guidelines.

---

## Further Reading

- [GitHub Copilot documentation](https://docs.github.com/en/copilot)
- [GitHub Actions documentation](https://docs.github.com/en/actions)
- [Reviewing pull requests with Copilot](https://docs.github.com/en/copilot/using-github-copilot/code-review/using-copilot-code-review)
- [Creating a pull request template](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/creating-a-pull-request-template-for-your-repository)
