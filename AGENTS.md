# Graduation Project Collaboration Guidelines

This file contains the sole collaboration guidelines for AI assistants working on this graduation project (the root `CLAUDE.md` only points here).

## 1. Authority Documents

Read these files before planning or making changes:

- Overview & milestones: [README.md](README.md)
- System architecture & agent workflow: [docs/01-architecture.md](docs/01-architecture.md)
- Tech stack & reused choices: [docs/02-tech-stack.md](docs/02-tech-stack.md)
- Phased plan & task status: [docs/03-roadmap.md](docs/03-roadmap.md)
- Course knowledge tree: [data/knowledge_base/course_syllabus.yaml](data/knowledge_base/course_syllabus.yaml)
- Textbook mapping & citations: [data/knowledge_base/textbooks.md](data/knowledge_base/textbooks.md)
- Weekly progress log: [LogBook/](LogBook/)

## 2. Working with the Maintainer

- **Maintainer & Academic Metadata**: Read the local gitignored [PROFILE.local.md](PROFILE.local.md) (when present on disk) for student identity, IDs, and supervisor details.
- **Project / Repo / Title**: `Agent for Database Course Preparation` · repo `db-course-prep-agent` · formal English thesis title: *Design and Implementation of an Agent for Database Course Preparation*.
- Communicate in **plain Chinese**; briefly explain unfamiliar technical terms on first use.
- **Role split**: AI executes engineering tasks, searches references, structures outlines, and writes tests independently; the maintainer makes design, scope, and academic decisions.
- After each completed step, summarize what changed, how it was verified, and any key trade-offs.
- **Always ask first** before:
  - running `git push` to any remote;
  - spending money or calling real paid LLM/Embedding APIs;
  - deleting or overwriting user data or academic drafts.

## 3. Language & BDIC Academic Integrity

- **Chinese**: conversations with the maintainer, Git commit messages, root `README.md`, and Chinese-mode lesson content/UI.
- **English**: code identifiers, comments, docstrings, `LogBook/` entries, and **all** `academic/` deliverables (BDIC mandates English for Proposal, Opening Defense slides, Midterm form, 40–50 page Thesis, and Final Defense slides).
- **Strict AIGC boundary (BDIC 2027)**: All theses undergo similarity checking (**≤ 25%** excluding own published work), AIGC detection, AI quality review, and increased pre-defense blind review.
  - AI **MAY** assist with: system code, automated tests, architecture diagrams, literature search/summaries, structural outlines, experiment scripts/tables, and review feedback.
  - AI **MUST NOT** generate final submitted English prose for the `Project Proposal` or `Thesis` body sections. The student authors and owns all final academic text and transparently discloses AI-assisted tooling where appropriate.

## 4. Git Workflow (Solo GitHub Flow + Milestone Tags)

This project adopts **Solo GitHub Flow** enhanced with milestone tags:

1. **`main` stays clean and demo-ready**: every merge must keep tests passing and the repository runnable.
2. **Short-lived task branches**: branch from `main` using `<type>/<short-slug>`:
   - `feat/` new capability (e.g., `feat/sqlite-sandbox`)
   - `fix/` bug fix (e.g., `fix/fts5-tokenizer`)
   - `exp/` evaluation benchmark or ablation run (e.g., `exp/ablation-4way`)
   - `docs/` architecture, design, or LogBook updates (e.g., `docs/architecture-init`)
   - `chore/` tooling, dependencies, or repository housekeeping
3. **Commit messages (Conventional Commits in Chinese)**: `<type>(<scope>): <简明中文说明>`
   - Allowed types: `feat`, `fix`, `docs`, `test`, `refactor`, `exp`, `chore`.
   - Keep commits small, single-purpose, and runnable.
4. **Local quality gate before merging to `main`**: once the Python/frontend tooling is initialized, run `ruff`, `pyright`, `import-linter`, and `pytest` (using `--fake` mode) before merging (`--no-ff` or squash merge).
5. **Academic milestone tags on `main`**:
   - `v0.1-proposal` — Project Proposal submitted
   - `v0.2-opening-mvp` — Opening Defense MVP demo frozen
   - `v0.5-midterm` — Midterm system checkpoint
   - `v0.9-thesis-eval` — code frozen for reproducible thesis experiments & figures
   - `v1.0-final-defense` — Final Defense delivery snapshot
6. **Safety**: ask before `git push`. Never run `git reset --hard`, `git push --force`, or rewrite shared history.

## 5. Architecture & Engineering Standards

- **Reused stack** (aligned with `AureusBot-digital-life-project`): Python `3.12+` managed by `uv`, `FastAPI` + `uvicorn`, `Pydantic v2`, `SQLite` / `SQLAlchemy`, `LiteLLM` + `httpx`, optional `Ollama`, `jieba`, `loguru`, `ruff`, `pyright`, `pytest` + `pytest-asyncio`, `import-linter`, and `React 19` + `TypeScript 5.9` + `Vite`.
- **No heavy agent frameworks**: keep the custom lightweight async Pydantic orchestrator for transparency, deterministic `--fake` testing, and clean ablation switches (no LangChain/CrewAI).
- **One-way dependency boundaries** (enforced by `import-linter`):
  - `db_prep_agent.common` imports no other project subpackage.
  - `sandbox` and `ppt` are pure engines (never import `agents`, `knowledge`, or `api`).
  - `knowledge` never imports `agents` or `api`.
  - `api` sits at the top; core packages never import `api`.
- **Typed contracts**: pass Pydantic v2 models between agents, engines, and API endpoints (`LessonPlan`, `ExampleDraft`, `VerificationReport`, `SlideDeckIR`).
- **Root-cause fixes & no silent fallbacks**: diagnose the true trigger before fixing. Expose errors clearly with context. Specifically, SQL examples that fail `VerifierAgent` after bounded retries **MUST** be marked `unverified` — never silently masked as passing.
- **Code quality**: prefer standard library and mature dependencies; write short, type-annotated functions with English docstrings explaining *why*; avoid magic numbers.
- **Windows portability**: always specify `encoding="utf-8"` for Chinese file I/O; use LF line endings for new Python files; never hard-code drive letters or absolute paths inside source code.

## 6. Testing, Secrets & Read-Only Files

- **Zero-cost deterministic tests**: automated tests MUST use `--fake` LLM/Embedding providers and mock HTTP transports; never hit real external networks or paid APIs inside `pytest`.
- **Secrets**: never read, print, or commit `.env`, API keys, tokens, or credentials. Keep only sanitized `.env.example` templates in Git.
- **Public Repo Privacy**: never commit `*.local.md`, `LogBook/`, `academic/`, `data/knowledge_base/*.docx`, real names, student IDs, or private contact information to the public repository.
- **Read-only source archives**: do NOT modify or overwrite official files under `academic/references/` or the original syllabus `.docx` in `data/knowledge_base/`.
- **Runtime outputs**: store generated SQLite databases, vector caches, and temporary `.pptx` exports under gitignored paths (`data/runtime/`, `experiments/outputs/`).

## 7. LogBook & Documentation Hygiene

- Record at least **1 weekly English-primary entry** in `LogBook/` using [LogBook/template.md](LogBook/template.md).
- Update checkboxes in [docs/03-roadmap.md](docs/03-roadmap.md) as milestones finish, and keep `docs/` synchronized whenever architecture or interfaces change.
- Avoid duplicating or appending stale status logs across multiple design docs.
