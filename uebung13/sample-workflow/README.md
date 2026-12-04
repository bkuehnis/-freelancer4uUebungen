# Freelancer4u · SE2 Feature Delivery

Build Freelancer4u one Markdown feature request at a time with GitHub Copilot in VS Code. The [course material](doc/) provides the source requirements. The [feature requests](feature-requests/) define what to implement. Start with [FR-01](feature-requests/fr-01.md), work through FR-13 in order, or use the [request template](feature-requests/template.md) for a new feature.

## Workflow files

- [Architecture and workflow](workflow/feature-delivery-proposal.md) explains the delivery stages and responsibilities.
- [Local GitHub walkthrough](workflow/local-github-example.md) shows Windows setup, labeled issues, branch publishing, a pull request, and a minimal Git hook demo.
- [Delivery overview](workflow/feature-delivery-overview.png) shows the path from Markdown request to verified pull request.
- [Agents and skills by stage](workflow/feature-delivery-agents-and-skills.png) shows who does what at each step.

## Run a feature with Copilot

1. Open the repository root in VS Code. Sign in to GitHub Copilot, and make sure Git and GitHub CLI (`gh`) are available in the integrated terminal. Run `gh auth status` to check GitHub access. Follow the [local walkthrough](workflow/local-github-example.md) if you still need to install or authenticate `gh`.
2. In Copilot Chat, choose the **Copilot** session target and select [**Feature Coordinator**](.github/agents/feature-coordinator.agent.md).
3. Send this prompt to start the first feature. It asks for a verified PR and leaves the merge decision with you.

   > Deliver `feature-requests/fr-01.md` through a verified pull request. Use `grill-me` for any clarification. Publish the labeled GitHub issues before implementation, then return the issue URLs, PR URL, and verification results.

4. Answer any clarification questions. The coordinator records the agreed scope and checks in the request. The Issue Planner drafts issues with a Definition of Done, and the coordinator publishes or reuses them. The Feature Implementer works on one branch for the request.
5. The Feature Test Agent verifies the exact staged changes. The coordinator commits and pushes only after the required checks pass, then opens or updates the PR. If a required check fails or is blocked, resolve it and rerun verification before publishing. Source Control in VS Code lets you inspect the branch and diffs while Copilot works.
6. Review the PR and the required checks. When you want Copilot to merge it, say “Merge the FR-01 pull request when GitHub's required checks and reviews pass.” Start FR-02 after confirming FR-01 has merged.

To publish issues without starting implementation, ask: “Use `github-issues` to publish or reuse the labeled issues for `feature-requests/fr-01.md`. Use `grill-me` to resolve any gaps first, then return the issue URLs.”

## Copilot configuration

The [agents](.github/agents/) coordinate, plan issues, implement, and test. The [skills](.github/skills/) cover [feature delivery](.github/skills/feature-delivery/SKILL.md), [clarification](.github/skills/grill-me/SKILL.md), [issue publishing](.github/skills/github-issues/SKILL.md), and [GitHub integration](.github/skills/github-cycle/SKILL.md).
