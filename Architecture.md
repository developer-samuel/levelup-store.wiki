# Architecture

## Platform

Both apps share a monorepo with isolated Docker stacks and a shared CI/CD pipeline.

→ [Platform Architecture](https://github.com/developer-samuel/levelup-store/blob/main/docs/runtime/ARCHITECTURE.md)

## Ecommerce

Follows **Hexagonal Architecture + DDD + CQRS**:

Core/Domain → Core/Application → Core/Ports ← Infrastructure / Presentation / Adapters

Key rule: `Core/` never depends on `Infrastructure/` or `Presentation/` - only through `Ports/` contracts.

→ [Ecommerce Architecture](https://github.com/developer-samuel/levelup-store/blob/main/apps/ecommerce/docs/runtime/ARCHITECTURE.md)

## Assistant

FastAPI with RAG pipeline (ChromaDB), RabbitMQ job queue, Redis pub/sub.

→ [Assistant Architecture](https://github.com/developer-samuel/levelup-store/blob/main/apps/assistant/docs/runtime/ARCHITECTURE.md)