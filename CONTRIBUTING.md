# Contributing to GitVizz

First off, thank you for your interest in contributing to GitVizz! GitVizz is a community-driven project and contributions of all kinds are warmly welcomed — from fixing typos to shipping major features.

Please take a few minutes to read this guide before you start working.

---

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Project Structure](#project-structure)
- [Getting Started (Local Dev Setup)](#getting-started-local-dev-setup)
- [Ways to Contribute](#ways-to-contribute)
- [Branching Strategy](#branching-strategy)
- [Pull Request Guidelines](#pull-request-guidelines)
- [Commit Convention](#commit-convention)
- [Running Tests](#running-tests)
- [License Awareness](#license-awareness)

---

## Code of Conduct

This project adheres to a [Code of Conduct](./CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code. Please report unacceptable behavior to the maintainers.

---

## Project Structure

GitVizz is a **monorepo** with three distinct components. Please understand which area your contribution touches:

```
gitvizz/
├── frontend/     # Next.js 14 + TypeScript + Tailwind CSS + ShadCN UI
├── backend/      # FastAPI (Python 3.9+) + AST parsing + LLM integrations
├── gitvizz/      # Standalone Python library (Apache 2.0 — different license!)
└── docs/         # Project documentation
```

> ⚠️ **License note:** The `frontend/` and `backend/` are AGPL-3.0. The `gitvizz/` core library is Apache 2.0. If your change touches the library, please be mindful of this.

---

## Getting Started (Local Dev Setup)

### Prerequisites

- **Node.js 18+** and **pnpm**
- **Python 3.9+** and **pip**
- **Docker & Docker Compose** (recommended)

### 1. Fork & Clone

```sh
git clone https://github.com/<your-username>/GitVizz.git
cd GitVizz
```

### 2. Set up environment variables

```sh
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env.local
```

Edit both `.env` files and fill in at least one LLM API key (e.g. `OPENAI_API_KEY`) and configure the GitHub OAuth credentials for auth to work.

### 3. Start via Docker (recommended)

```sh
docker-compose up --build
```

### 4. OR start manually

**Backend:**
```sh
python3 -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r backend/requirements.txt
uvicorn backend.server:app --host 0.0.0.0 --port 8003 --reload
```

**Frontend:**
```sh
cd frontend
pnpm install
pnpm dev
```

Access the app at `http://localhost:3000`.

---

## Ways to Contribute

- 🐛 **Report Bugs** — [Open a bug report](../../issues)
- 💡 **Request Features** — [Open a feature request](../../issues)
- 📖 **Improve Docs** — Update `README.md`, `docs/`, or inline code comments
- 🌐 **Add Language Support** — Extend `gitvizz/gitvizz/custom_ast_parser.py` to support new languages (e.g., Rust, Swift, Kotlin — these are on the roadmap!)
- 🤖 **Add LLM Provider** — Extend the backend's LLM integration layer
- 🧪 **Add Tests** — Backend tests via `pytest`, frontend tests via your preferred tooling

---

## Branching Strategy

Branch from `main` and follow this naming convention:

```sh
# New features
git checkout -b feat/add-rust-language-support

# Bug fixes
git checkout -b fix/graph-search-crash-on-empty-repo

# Documentation
git checkout -b docs/update-github-app-setup-guide

# Chore / tooling
git checkout -b chore/update-dependencies
```

---

## Pull Request Guidelines

1. **Keep PRs focused** — One feature or fix per PR.
2. **Describe your change** — Fill in the PR template completely.
3. **Reference issues** — Link any related issues with `Closes #123`.
4. **Screenshots** — For any UI changes, attach before/after screenshots.
5. **Don't commit secrets** — Never commit API keys, `.env` files, or GitHub tokens.

Make sure your fork is up-to-date before pushing:

```sh
git remote add upstream https://github.com/adithya-s-k/GitVizz.git
git checkout main
git pull upstream main

git checkout feat/your-branch
git rebase main
git push --set-upstream origin feat/your-branch
```

---

## Commit Convention

GitVizz follows [Conventional Commits](https://www.conventionalcommits.org/). Every commit message must follow this format:

```
<type>: <short description>
```

| Type | When to use |
|------|-------------|
| `feat:` | A new feature |
| `fix:` | A bug fix |
| `docs:` | Documentation changes only |
| `style:` | Code style / formatting (no logic change) |
| `refactor:` | Code refactoring with no behavior change |
| `test:` | Adding or updating tests |
| `chore:` | Maintenance, dependency updates, tooling |

Examples:
```sh
git commit -m "feat: add tree-sitter support for Rust"
git commit -m "fix: handle empty repository on graph generation"
git commit -m "docs: update Docker Compose setup instructions"
```

---

## Running Tests

**Backend (Python):**
```sh
cd backend
pytest
```

**Core Library (Python):**
```sh
cd gitvizz
pytest
```

---

## License Awareness

| Component | License |
|-----------|---------|
| `frontend/` | AGPL-3.0 |
| `backend/` | AGPL-3.0 |
| `gitvizz/` (core lib) | Apache 2.0 |

By submitting a Pull Request, you agree that your contributions will be licensed under the same license as the component you are contributing to.

---

Thank you for contributing and helping make GitVizz better for everyone! ⭐
