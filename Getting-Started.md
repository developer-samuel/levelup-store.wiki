# Getting Started

## Requirements

- Git
- Docker
- GNU Make 
- Node.js (LTS) + pnpm
- WSL 2 (Windows users - strongly recommended)

## Installation

```bash
# Install dependencies
make install

# First-time full setup (migrations + seed + start)
make setup-build

# Subsequent starts
make dev

WSL2 Permission Fix

If you get Permission denied errors on vendor/, node_modules/, var/:

make fix-permissions
```

## Detailed Guides

- [Ecommerce Install](https://github.com/developer-samuel/levelup-store/blob/main/apps/ecommerce/docs/INSTALL.md)
- [Assistant Install](https://github.com/developer-samuel/levelup-store/blob/main/apps/assistant/docs/INSTALL.md)
- [Environment Setup](https://github.com/developer-samuel/levelup-store/blob/main/docs/SETUP.md)