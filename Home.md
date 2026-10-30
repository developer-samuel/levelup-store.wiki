# LevelUp Store

A production-ready e-commerce monorepo with two apps:
- **Ecommerce** - Symfony 7.4, Vanilla TypeScript, SCSS
- **Assistant** - FastAPI, React, TypeScript, RAG (ChromaDB)

> Both apps are deployed to Kubernetes (k3s on Oracle Cloud) via ArgoCD.

## Repository Structure

levelup-store/   
├── apps/
│   ├── ecommerce/       # Symfony e-commerce app
│   └── assistant/       # FastAPI AI assistant
├── docker/              # Shared Docker Compose services
├── infrastructure/      # Helm, Terraform, Ansible, Kubernetes
├── docs/                # Shared documentation
└── Makefile             # Dev commands

## Navigation

- [Getting Started](Getting-Started)
- [Architecture](Architecture)
- [Development](Development)
- [Infrastructure](Infrastructure)
- [Security](Security)
- [Contributing](Contributing)