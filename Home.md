# LevelUp Store

A production-ready e-commerce monorepo with two apps:
- **Ecommerce** - Symfony 7.4, Vanilla TypeScript, SCSS
- **Assistant** - FastAPI, React, TypeScript, RAG (ChromaDB)

> Both apps are deployed to Kubernetes (k3s on Oracle Cloud) via ArgoCD.

## Repository Structure

| Path              | Description                          |
|-------------------|--------------------------------------|
| `apps/ecommerce/` | Symfony e-commerce app               |
| `apps/assistant/` | FastAPI AI assistant                 |
| `docker/`         | Shared Docker Compose services       |
| `infrastructure/` | Helm, Terraform, Ansible, Kubernetes |
| `jenkins/`        | Jenkins pipelines                    |
| `docs/`           | Shared documentation                 |
| `make/`           | Makefile command modules             | 

## Navigation

- [Getting Started](https://github.com/developer-samuel/levelup-store/wiki/Getting%E2%80%90Started)
- [Architecture](https://github.com/developer-samuel/levelup-store/wiki/Architecture)
- [Development](https://github.com/developer-samuel/levelup-store/wiki/Development)
- [Infrastructure](https://github.com/developer-samuel/levelup-store/wiki/Infrastructure)
- [Security](https://github.com/developer-samuel/levelup-store/wiki/Security)
- [Contributing](https://github.com/developer-samuel/levelup-store/wiki/Contributing)