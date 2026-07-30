# Security Audit Agent

A GitHub Copilot CLI custom agent that runs standard security checks
(secret scanning, container scanning, SAST, IaC review, CI/CD config review)
across a repository and produces a PR-ready checklist grouped by severity.

## Requirements

- An active [GitHub Copilot subscription](https://github.com/features/copilot/plans)
- [GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli) installed

## Setup

Copy `.github/agents/security-audit.agent.md` into the target repository
(same relative path). Copilot CLI automatically discovers agent profiles in
`.github/agents/`.

## Usage

```bash
cd your-project
copilot
```

Inside the Copilot CLI prompt:

```
/agent
```

Select **Security audit** from the list.

## What it checks

1. Secret scanning (gitleaks)
2. Container scanning (trivy)
3. SAST (semgrep)
4. Dependency review / Dependabot status
5. CI/CD workflow permission review
6. Infrastructure-as-code review (Terraform/Kubernetes, if present)

## Output

A single Markdown report ready to paste into a pull request description,
with findings grouped by severity (Critical/High/Medium/Low), owners, and
suggested next steps.
