
# Contributing to AgriMind NEPAL AI

Thank you for your interest in contributing to AgriMind NEPAL AI.

AgriMind is an open-source precision-agriculture prototype focused on making useful agricultural technology more accessible, especially for Nepal.

## Project Status

AgriMind is under active development. It is not yet a production-ready commercial farm-monitoring or autonomous-control system.

Please distinguish implemented functionality from planned features when submitting documentation, code, or demonstrations.

## Getting Started

### Requirements

- Git
- Node.js and npm
- PostgreSQL for database-backed development
- Android + Termux can be used for mobile development

### Clone the repository

```bash
git clone https://github.com/nirajmallik143-hub/AgriMind-NEPAL-AI-v4.0.git
cd AgriMind-NEPAL-AI-v4.0
```

### Install dependencies

```bash
npm ci
```

### Run available checks

```bash
npm test
npm run build
```

Check the repository's `package.json` for the currently supported scripts. Report any failing checks honestly; do not describe a failing test as passing.

## Areas Where We Need Help

- English and Nepali translation completion
- PostgreSQL setup and migration documentation
- Farm membership and session-security tests
- Sensor enrollment and telemetry validation
- Kalimati market-data adapter reliability
- Mobile responsiveness and accessibility
- Documentation and developer onboarding

## Contribution Workflow

1. Check existing issues before starting work.
2. Create a focused branch from the current development base.
3. Make a small, clearly scoped change.
4. Run relevant tests and checks.
5. Review your changes before submitting a pull request.

Suggested branch naming:

```text
feature/short-description
fix/short-description
docs/short-description
test/short-description
```

## Code and Security Guidelines

- Never commit API keys, passwords, tokens, or private credentials.
- Keep secrets in environment variables.
- Do not expose database credentials in frontend code.
- Validate and authorize farm-specific data access on the server.
- Use parameterized database queries.
- Do not weaken authentication or session protections to make tests pass.
- Avoid introducing unnecessary paid services or dependencies.
- Do not claim that simulated or illustrative data represents live farm measurements.

## Pull Request Checklist

Before opening a pull request, confirm:

- [ ] The change has a clear purpose.
- [ ] Existing functionality is preserved where possible.
- [ ] Relevant tests have been run.
- [ ] Documentation has been updated.
- [ ] No secrets or personal credentials are included.
- [ ] Limitations and unverified behavior are disclosed.
- [ ] The change is focused and easy to review.

## Reporting Bugs

When reporting a bug, include:

- A clear description of the problem
- Steps to reproduce it
- Expected behavior
- Actual behavior
- Relevant error messages
- Device, operating system, and runtime details when relevant

Never include passwords, API keys, or private user data in an issue.

## Project Maintainer

**Niraj Mallik**  
Independent Developer — Mallik Group for Humanity

- GitHub: https://github.com/nirajmallik143-hub
- Organization: https://github.com/Mallikgroup-for-Humanity
- Portfolio: https://nirajmallik143-hub.github.io/mallik-portfolio-2026/
- Website: https://mallik-group-humanity.vercel.app

## License

By contributing, you agree that your contributions will be distributed under the project's MIT License.

Copyright © 2026 Nirajmallik@-hub.

