# Argus · 智御

[简体中文](README.md) | **English**

> **Hundred eyes. One verdict.**  
> Evidence, not model-generated claims, is the basis for a security finding.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python 3.12](https://img.shields.io/badge/Python-3.12-blue)](https://www.python.org/)
[![Status: v0.1-dev](https://img.shields.io/badge/status-v0.1--dev-orange)]()

## Overview

Argus is an early-stage research project for AI-assisted vulnerability verification in authorized security testing, including legitimate vulnerability disclosure and bug bounty programs. Its architecture separates model-generated hypotheses from evidence collection and the final assessment. A model's output alone is never considered proof of a vulnerability.

The project aims to provide reproducible evidence, auditable decisions, isolated execution, and interchangeable model and sandbox backends. It is intended for researchers and engineering teams evaluating systems they own or have explicit permission to test.

## Development status

Argus is currently **v0.1-dev (pre-alpha)**. The repository contains the design, development configuration, and project scaffolding. Several architecture documents, application entry points, and the CI workflow are still placeholders. The planned end-to-end pipeline and command-line interface are not yet ready for use, and this repository should not be treated as a production-ready security platform.

## Design principles

| Principle | Meaning |
| --- | --- |
| Evidence over claims | Assessments must be grounded in structured execution evidence, not model-generated assertions. |
| Boundaries as contracts | Components communicate through explicit, typed interfaces. |
| Locality of change | Changes to a capability should remain within its architectural boundary whenever possible. |
| Zero trust in execution | Untrusted material belongs in a dedicated, constrained execution environment. |
| Observability by default | Decisions and cross-component operations should be traceable through structured logs and telemetry. |

## Planned architecture

The intended system is divided into four layers with a strict dependency direction:

| Layer | Responsibility | Planned technologies |
| --- | --- | --- |
| Web console | User interface and task progress | React 18, TypeScript, Vite, Ant Design |
| API | Request validation, task lifecycle, and event streaming | FastAPI, Pydantic v2, SSE |
| Worker | Coordination, model interfaces, evidence assessment, and reporting | Celery, Redis |
| Execution | Isolated processing of untrusted artifacts | Docker |

PostgreSQL is planned for task, verdict, and audit records. Redis serves as the intended task broker and event distribution layer. Model provider interfaces are designed to support alternative providers without coupling them to the assessment layer.

The target assessment contract is that a decision must be traceable to specific fields in structured evidence. This design is intended to make the system easier to review, maintain, and evaluate independently of a particular model provider.

## Repository structure

| Path | Purpose |
| --- | --- |
| [`backend/app/`](backend/app/) | API application and configuration |
| [`backend/worker/`](backend/worker/) | Planned worker components and architectural boundaries |
| [`frontend/`](frontend/) | Planned web console |
| [`docs/`](docs/) | Architecture and design documentation |
| [`tests/`](tests/) | Test scaffolding |
| [`pyproject.toml`](pyproject.toml) | Python package, dependencies, and quality-tool configuration |
| [`uv.lock`](uv.lock) | Dependency lockfile |
| [`Makefile`](Makefile) | Development task definitions |
| [`docker-compose.yml`](docker-compose.yml) | Local development environment configuration |

The Python package currently targets Python 3.12. Its configuration includes Ruff, strict mypy, pytest, coverage, Bandit, and pip-audit. The existence of these configurations does not establish that every planned component or automated check is implemented.

## Security model

Argus is designed around isolated handling of untrusted material, least privilege, resource limits, evidence integrity, and protection of credentials. These are architectural objectives, not audited guarantees of the current development build.

The supplied Compose configuration is intended for local development, not production deployment; its own comments identify authentication, TLS, secret management, and Docker access as areas requiring further work. Do not expose this development configuration to untrusted networks or use it to process unauthorized targets.

## Documentation and contribution

- [Chinese README](README.md): original project overview and design details.
- [Contribution guidelines](CONTRIBUTING.md): contribution expectations and development practices.
- [Security policy](SECURITY.md): responsible disclosure of vulnerabilities in Argus itself.
- [Architecture](docs/ARCHITECTURE.md), [threat model](docs/THREAT_MODEL.md), and [upgrade paths](docs/UPGRADE_PATHS.md): planned documents currently under development.

Before contributing, review the project's existing contracts and preserve the separation between evidence and claims.

## Responsible use

Use Argus only for authorized security assessments, research on systems you own, or programs whose scope explicitly permits the activity. Users are responsible for obtaining and respecting authorization. Never include sensitive findings, credentials, or personal information in public reports or issues.

If you discover a security issue in Argus itself, follow [SECURITY.md](SECURITY.md) instead of opening a public issue.

## License

Licensed under the [MIT License](LICENSE). Copyright © 2026 L·K.
