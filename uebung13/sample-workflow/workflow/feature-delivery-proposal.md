# Feature delivery proposal

Use one Markdown request as the unit of delivery. Source handouts and assets stay in `doc/`. Text extracts and asset links live in `feature-requests/sources/`. A new request can start directly from the [Markdown template](../feature-requests/template.md). An issue, chat, PDF or DOCX can inform a request. Its agreed requirements and acceptance criteria belong in Markdown before implementation.

The course requests use `FR-01` through `FR-13` and keep their existing order. Each request gets one branch and one pull request. A request can have several independently testable issues on the same branch. Use branch names such as `feature/fr-02-companies`. Track delivery through the merged PR and linked issues. This replaces the proposed dependency on special merge-commit messages and still supports squash merges.

## Proposed workflow

![Option A overview from feature request to verified merge](feature-delivery-overview.png)

![Agents and skills mapped to the six feature delivery stages](feature-delivery-agents-and-skills.png)

[Try Option A locally in VS Code](local-github-example.md).

```mermaid
flowchart TD
  A["Source handout or new Markdown request"] --> B["Markdown feature request"]
  B --> C["Coordinator clarifies gaps with grill-me and grilling"]
  C --> D{"Requirements and acceptance criteria agreed?"}
  D -->|Open decisions| C
  D -->|Yes| E["Issue Planner drafts issues and labels"]
  E --> F["Issue Publishing skill creates or reuses GitHub issues"]
  F --> G["GitHub Cycle skill starts one feature branch"]
  G --> H["Implementer delivers issues on that branch"]
  H --> I["Independent Test Agent reviews and runs checks"]
  I -->|Fail or blocked| H
  I -->|Pass| J["GitHub Cycle skill commits, pushes and opens a PR"]
  J --> K["Required PR checks and repository merge rules"]
  K -->|Fail| H
  K -->|Pass| L["Merge, verify issue closure, then start next request"]
```

| Responsibility | Role or skill | Result |
| --- | --- | --- |
| Intake and clarification | Coordinator uses the local `grill-me` and `grilling` skills | Resolves facts from the repo and sources first. Asks the user for missing decisions and records the agreed scope and acceptance criteria in the request. In clients without the Skill tool, load `grilling/SKILL.md` directly. |
| Issue planning | Issue Planner agent | Drafts independently testable issues with request and criterion references, dependencies, labels and a Definition of Done. |
| Issue upload | Issue Publishing skill | Uses authenticated `gh` for labels and issues. Finds existing issues by stable request and ticket ID before creating any. Returns URLs. All required issues must exist before implementation begins. |
| Implementation | Implementer agent | Works on the request branch, runs focused checks and reports changes. |
| Verification | Independent Test Agent | Runs the required suite on the exact candidate files, checks the issue acceptance criteria and reports commands, exit codes and any missing verification. |
| Integration | GitHub Cycle skill | Uses native Git for branch, commit and push, and `gh` for PRs and merge status. Publishes only after verification and follows the repository's merge rules. |

Baseline issue labels are `feature`, `frontend`, `backend`, `testing`, `ci`, `documentation`, `deployment` and `blocked`. Create missing labels idempotently and preserve existing label definitions. A PR can use `Closes #N` for each completed issue and should link the Markdown request. Reserve a new ID for each request and use one designated publishing session to reduce duplicate issues.

## Where tests run

Before committing, stage only the intended changes and test the staged snapshot. This avoids passing because of an unstaged fix or local-only file. Before pushing, verify that the tested tree is the commit being published and rerun the checks if it changed. An unavailable required check stops delivery. The request or repository test contract specifies which suites, builds and acceptance checks are required as the backend and frontend come online.

Use one shared verification command locally and in CI. The Test Agent runs it and interprets the results. An optional Git `pre-commit` or `pre-push` hook can invoke the same command. Git hooks are installed per checkout and can be bypassed, so use required CI checks on the PR for server-side merge enforcement. PR CI runs after a push. The local verification step enforces the pre-commit and pre-push requirement. A session-start hook adds no enforcement. [Git hooks](https://git-scm.com/docs/githooks) · [GitHub branch protection](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)

## Three implementation options

| Option | Fit for this project | Trade-off |
| --- | --- | --- |
| **A. Local Copilot with Git, GitHub CLI and CI** | Keeps the Markdown request as the contract. The coordinator uses specialist agents and a shared verification command. Git and `gh` handle publishing. Supports local pre-commit and pre-push checks and one request branch. | Needs an authenticated local session, installed runtimes and permission to execute terminal commands. Add Git hooks only if enforcement for ordinary manual Git use is valuable. |
| **B. GitHub Spec Kit with the same delivery gates** | Uses a structured specification, plan and task breakdown. Add the grilling step at intake and connect the generated work to GitHub issues. Useful when later requests become complex enough to need separate planning artifacts. | More files and process for small requests. Keep the feature Markdown canonical and add local verification and required CI separately. [GitHub Spec Kit](https://github.com/github/spec-kit) |
| **C. GitHub Copilot cloud agent** | Assign an issue covering the whole request so one cloud task maps to one branch and PR. Easy to launch away from the workstation and inspect through GitHub. | GitHub controls cloud-agent commits and pushes, and humans review and merge its PRs. Required CI can protect the merge. This option does not provide the same repository-controlled gate before the agent's first commit or push. [Copilot cloud agent constraints](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/risks-and-mitigations) |

Start with **A**. The intake follows Matt Pocock's clarification-first approach. The project adds an independent test run and makes the verification result part of the publishing decision. No custom MCP server is needed for this option. A connected GitHub MCP can replace the issue-facing `gh` calls if the environment already provides it. [Upstream grilling workflow](https://www.aihero.dev/skills-grill-me) · [Pocock skills](https://github.com/mattpocock/skills)

## Run Option A

Open the repository in VS Code, select the Copilot session target and choose [Feature Coordinator](../.github/agents/feature-coordinator.agent.md). Use an authenticated `gh` session with access to the repository.

> Deliver feature-requests/fr-01.md through a verified pull request. Use grill-me for any clarification.

Ask for a merge if you want the Coordinator to merge after the required checks and reviews pass. The Coordinator uses the [feature delivery skill](../.github/skills/feature-delivery/SKILL.md) to delegate planning, implementation and testing.
