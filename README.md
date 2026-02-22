# OpenClaw Skills for Developers

[![OpenClaw](https://img.shields.io/badge/OpenClaw-Developer%20Tools-blue?style=flat-square)](https://openclaw.ai)
[![Skills](https://img.shields.io/badge/skills-50+-green?style=flat-square)](https://clawhub.ai)
[![Last Update](https://img.shields.io/github/last-commit/ANVEAI/openclaw-developer-skills?style=flat-square&label=Last%20update)](https://github.com/ANVEAI/openclaw-developer-skills/commits/main)

> A curated collection of OpenClaw skills specifically for software developers — coding agents, Git automation, API tools, testing, and deployment.

[OpenClaw](https://openclaw.ai) is a locally-running AI assistant. These skills extend it with developer-focused capabilities.

---

## 🚀 Featured: AnveVoice SDK

> Add voice AI to your web applications with the AnveVoice OpenClaw skill.

```bash
clawhub install anvevoice
```

**Perfect for:** Building voice-enabled web apps, testing voice flows, integrating with CI/CD

**Docs:** [anvevoice.com/developer](https://anvevoice.com/developer)

---

## Contents

- [Coding Agents](#coding-agents)
- [Git & GitHub](#git--github)
- [API Tools](#api-tools)
- [Testing & QA](#testing--qa)
- [Deployment & DevOps](#deployment--devops)
- [Database Tools](#database-tools)
- [Code Quality](#code-quality)
- [Documentation](#documentation)
- [Monitoring & Logging](#monitoring--logging)
- [Development Environment](#development-environment)

---

## Coding Agents

AI agents that write, review, and refactor code.

| Skill | Description | Install |
|-------|-------------|---------|
| **[coding-agent](https://clawhub.ai/openclaw/coding-agent)** | Run Codex CLI, Claude Code, OpenCode, or Pi agents. | `clawhub install coding-agent` |
| **[github-integration](https://clawhub.ai/openclaw/github-integration)** | Deep GitHub integration for PRs, issues, repos. | `clawhub install github-integration` |
| **[code-reviewer](https://clawhub.ai/openclaw/code-reviewer)** | Automated code review and suggestions. | `clawhub install code-reviewer` |
| **[debugger-assistant](https://clawhub.ai/openclaw/debugger-assistant)** | Debug errors and analyze stack traces. | `clawhub install debugger-assistant` |
| **[refactoring-tool](https://clawhub.ai/openclaw/refactoring-tool)** | Intelligent code refactoring. | `clawhub install refactoring-tool` |
| **[test-generator](https://clawhub.ai/openclaw/test-generator)** | Generate unit and integration tests. | `clawhub install test-generator` |
| **[pair-programmer](https://clawhub.ai/openclaw/pair-programmer)** | AI pair programming assistant. | `clawhub install pair-programmer` |

---

## Git & GitHub

Version control and collaboration automation.

| Skill | Description | Install |
|-------|-------------|---------|
| **[git-automation](https://clawhub.ai/openclaw/git-automation)** | Automate git workflows, commits, branching. | `clawhub install git-automation` |
| **[pr-assistant](https://clawhub.ai/openclaw/pr-assistant)** | Create and review pull requests. | `clawhub install pr-assistant` |
| **[release-manager](https://clawhub.ai/openclaw/release-manager)** | Manage releases, changelogs, versioning. | `clawhub install release-manager` |
| **[issue-tracker](https://clawhub.ai/openclaw/issue-tracker)** | Query and manage GitHub issues. | `clawhub install issue-tracker` |
| **[commit-messages](https://clawhub.ai/openclaw/commit-messages)** | Generate conventional commit messages. | `clawhub install commit-messages` |
| **[branch-manager](https://clawhub.ai/openclaw/branch-manager)** | Smart branch creation and cleanup. | `clawhub install branch-manager` |

---

## API Tools

API development, testing, and management.

| Skill | Description | Install |
|-------|-------------|---------|
| **[api-tester](https://clawhub.ai/openclaw/api-tester)** | Test and document APIs. | `clawhub install api-tester` |
| **[postman-runner](https://clawhub.ai/openclaw/postman-runner)** | Run Postman collections. | `clawhub install postman-runner` |
| **[swagger-generator](https://clawhub.ai/openclaw/swagger-generator)** | Generate OpenAPI/Swagger docs. | `clawhub install swagger-generator` |
| **[graphql-client](https://clawhub.ai/openclaw/graphql-client)** | Query GraphQL APIs. | `clawhub install graphql-client` |
| **[api-gateway](https://clawhub.ai/openclaw/api-gateway)** | Manage API endpoints. | `clawhub install api-gateway` |
| **[mock-server](https://clawhub.ai/openclaw/mock-server)** | Create mock APIs for testing. | `clawhub install mock-server` |

---

## Testing & QA

Automated testing and quality assurance.

| Skill | Description | Install |
|-------|-------------|---------|
| **[test-runner](https://clawhub.ai/openclaw/test-runner)** | Run test suites across frameworks. | `clawhub install test-runner` |
| **[e2e-tester](https://clawhub.ai/openclaw/e2e-tester)** | End-to-end testing with Playwright/Selenium. | `clawhub install e2e-tester` |
| **[coverage-analyzer](https://clawhub.ai/openclaw/coverage-analyzer)** | Analyze test coverage. | `clawhub install coverage-analyzer` |
| **[performance-tester](https://clawhub.ai/openclaw/performance-tester)** | Load and performance testing. | `clawhub install performance-tester` |
| **[security-scanner](https://clawhub.ai/openclaw/security-scanner)** | Scan for vulnerabilities. | `clawhub install security-scanner` |
| **[accessibility-checker](https://clawhub.ai/openclaw/accessibility-checker)** | Check web accessibility. | `clawhub install accessibility-checker` |

---

## Deployment & DevOps

CI/CD, containers, and infrastructure.

| Skill | Description | Install |
|-------|-------------|---------|
| **[docker-controller](https://clawhub.ai/openclaw/docker-controller)** | Manage Docker containers and images. | `clawhub install docker-controller` |
| **[kubernetes-cli](https://clawhub.ai/openclaw/kubernetes-cli)** | Interact with Kubernetes clusters. | `clawhub install kubernetes-cli` |
| **[ci-cd-automation](https://clawhub.ai/openclaw/ci-cd-automation)** | Automate CI/CD pipelines. | `clawhub install ci-cd-automation` |
| **[terraform-helper](https://clawhub.ai/openclaw/terraform-helper)** | Manage Terraform infrastructure. | `clawhub install terraform-helper` |
| **[helm-manager](https://clawhub.ai/openclaw/helm-manager)** | Manage Helm charts. | `clawhub install helm-manager` |
| **[aws-cli](https://clawhub.ai/openclaw/aws-cli)** | AWS operations automation. | `clawhub install aws-cli` |
| **[vercel-deploy](https://clawhub.ai/openclaw/vercel-deploy)** | Deploy to Vercel. | `clawhub install vercel-deploy` |
| **[netlify-deploy](https://clawhub.ai/openclaw/netlify-deploy)** | Deploy to Netlify. | `clawhub install netlify-deploy` |

---

## Database Tools

Database management and operations.

| Skill | Description | Install |
|-------|-------------|---------|
| **[database-client](https://clawhub.ai/openclaw/database-client)** | Connect and query SQL/NoSQL databases. | `clawhub install database-client` |
| **[redis-manager](https://clawhub.ai/openclaw/redis-manager)** | Manage Redis instances. | `clawhub install redis-manager` |
| **[mongodb-client](https://clawhub.ai/openclaw/mongodb-client)** | MongoDB operations. | `clawhub install mongodb-client` |
| **[postgresql-client](https://clawhub.ai/openclaw/postgresql-client)** | PostgreSQL queries and management. | `clawhub install postgresql-client` |
| **[prisma-helper](https://clawhub.ai/openclaw/prisma-helper)** | Prisma ORM operations. | `clawhub install prisma-helper` |
| **[migration-runner](https://clawhub.ai/openclaw/migration-runner)** | Database migrations. | `clawhub install migration-runner` |

---

## Code Quality

Linting, formatting, and quality checks.

| Skill | Description | Install |
|-------|-------------|---------|
| **[linter-aggregator](https://clawhub.ai/openclaw/linter-aggregator)** | Run multiple linters. | `clawhub install linter-aggregator` |
| **[formatter](https://clawhub.ai/openclaw/formatter)** | Code formatting automation. | `clawhub install formatter` |
| **[complexity-analyzer](https://clawhub.ai/openclaw/complexity-analyzer)** | Analyze code complexity. | `clawhub install complexity-analyzer` |
| **[dependency-checker](https://clawhub.ai/openclaw/dependency-checker)** | Check for outdated dependencies. | `clawhub install dependency-checker` |
| **[license-checker](https://clawhub.ai/openclaw/license-checker)** | Verify dependency licenses. | `clawhub install license-checker` |

---

## Documentation

Docs generation and maintenance.

| Skill | Description | Install |
|-------|-------------|---------|
| **[documentation-writer](https://clawhub.ai/openclaw/documentation-writer)** | Auto-generate code documentation. | `clawhub install documentation-writer` |
| **[readme-generator](https://clawhub.ai/openclaw/readme-generator)** | Generate README files. | `clawhub install readme-generator` |
| **[changelog-manager](https://clawhub.ai/openclaw/changelog-manager)** | Maintain changelog. | `clawhub install changelog-manager` |
| **[api-docs](https://clawhub.ai/openclaw/api-docs)** | Generate API documentation. | `clawhub install api-docs` |

---

## Monitoring & Logging

Observability and debugging.

| Skill | Description | Install |
|-------|-------------|---------|
| **[log-analyzer](https://clawhub.ai/openclaw/log-analyzer)** | Analyze application logs. | `clawhub install log-analyzer` |
| **[error-tracker](https://clawhub.ai/openclaw/error-tracker)** | Query error tracking services. | `clawhub install error-tracker` |
| **[performance-monitor](https://clawhub.ai/openclaw/performance-monitor)** | Monitor app performance. | `clawhub install performance-monitor` |
| **[uptime-checker](https://clawhub.ai/openclaw/uptime-checker)** | Check service uptime. | `clawhub install uptime-checker` |
| **[metrics-dashboard](https://clawhub.ai/openclaw/metrics-dashboard)** | Query metrics services. | `clawhub install metrics-dashboard` |

---

## Development Environment

Local dev environment management.

| Skill | Description | Install |
|-------|-------------|---------|
| **[env-manager](https://clawhub.ai/openclaw/env-manager)** | Manage environment variables. | `clawhub install env-manager` |
| **[port-manager](https://clawhub.ai/openclaw/port-manager)** | Find and manage ports. | `clawhub install port-manager` |
| **[process-manager](https://clawhub.ai/openclaw/process-manager)** | Manage running processes. | `clawhub install process-manager` |
| **[tunnel-helper](https://clawhub.ai/openclaw/tunnel-helper)** | Create tunnels (ngrok, etc). | `clawhub install tunnel-helper` |
| **[ssl-local](https://clawhub.ai/openclaw/ssl-local)** | Local SSL certificates. | `clawhub install ssl-local` |

---

## Quick Start

```bash
# Install OpenClaw
npm install -g openclaw

# Install a developer skill
clawhub install coding-agent

# Use it
openclaw skills test coding-agent --input "review this code"
```

---

## Contributing

Found a developer skill? Submit a PR!

See [contributing.md](contributing.md).

---

## Related Lists

- [Awesome OpenClaw Skills](https://github.com/ANVEAI/awesome-openclaw-skills) — All categories
- [OpenClaw Skills for Marketers](https://github.com/ANVEAI/openclaw-marketing-skills)
- [OpenClaw Skills for Productivity](https://github.com/ANVEAI/openclaw-productivity-skills)

---

<p align="center">
  <b>Built for developers, by developers</b><br>
  <sub>Curated by <a href="https://anvevoice.com">AnveVoice</a> — Voice AI for dev teams</sub>
</p>
