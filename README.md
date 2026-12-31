# Veyino Forge

**Collaborative Engineering & Agent Workspace** — a multi-tenant platform where people organize projects, set constraints and review results, while AI agents execute bounded, auditable tasks inside isolated workspaces.

> 面向多组织、多团队、多项目的协作工程与 Agent 工作平台。人负责组织项目、设定边界、审核结果；Agent 在隔离的任务工作区里执行有边界、可审计的任务。

Built by [VeyinoTeam](https://veyino.org). The first real workload is a school interdisciplinary research team (AI × aerospace × anthropology).

---

## Why Forge

Most agent tools give a model a shell and hope for the best. Forge starts from the opposite end: identity, authorization, workspace isolation and evidence come first, and existing Git, IDE and agent CLIs plug into that frame.

- **Scoped by design** — an agent can never exceed the person who started it:
  `effective_permissions = member_permissions ∩ task_scope ∩ workspace_policy ∩ platform_policy`
- **Fail closed** — if the model provider, data-sharing consent or runtime health isn't in place, Forge reports the service as unavailable instead of faking it, and never sends task data to an external model on its own.
- **Evidence over claims** — runs, Git commits, reviews and quota usage leave an audit trail; humans approve every merge.

## Features

| Area | What's there |
|---|---|
| **Tenancy & identity** | Organizations → Teams → Projects → Tasks, scoped roles, invitations, Cap challenge, sessions with revocation, audit log |
| **Team Console** | Overview, projects, project detail, teams, members & invitations, account security, platform admin, task workspace |
| **Task isolation** | Rootless Podman runs with no network, read-only root FS, dropped capabilities, non-root UID, CPU/memory/time limits |
| **Workspace Git** | Per-task worktree: init, status, branch, commit, review records bound to commit hashes; hooks disabled |
| **Quotas** | Org weekly policy, member soft/hard caps, shared reserve, idempotent reservations, settlement and an "unknown result" freeze |
| **Agents** | Task-scoped agent sessions, fail-closed broker, private model gateway on a Unix socket only, pinned runtime image (OpenCode / Kilo CLI) |

## Architecture

```
Browser (Team Console)
   │  session cookie, short-lived task credential in memory only
   ▼
FastAPI control plane ── PostgreSQL 16 (SQLAlchemy + Alembic)
   │  membership · task assignment · policy · audit
   ▼
Session broker ── rootless Podman runtime (network=none)
   │                 └─ OpenCode or Kilo CLI, UID 10001
   ▼  Unix domain sockets only, no published TCP ports
Private model gateway ── approved provider (disabled until configured)
```

Subsystems: **Core** (tenancy, policy, audit) · **Identity** · **Projects** · **Agents** · **Workspace** · **Review** · **Insights**.

## Repository layout

```
backend/         FastAPI app, models, services, Alembic migrations, pytest suite
team-console/    Static Team Console (HTML/CSS/JS) and agent adapter, Node tests
agent-runtime/   Pinned runtime image: Dockerfile, socket bridge, entrypoint, smoke test
deploy/          systemd unit for the model gateway, nginx example
scripts/         Operations helpers (database backup)
docs/            Architecture, API contract, data model, RBAC, security review, stage plan
projects/        Research projects run on Forge (CampusSense, HABITAT-OS)
```

## Quick start (development)

Requirements: Python 3.11+, PostgreSQL 16, Node.js 22 (for console tests), Podman (rootless) for task runs.

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r backend/requirements.txt

cp backend/.env.example backend/.env    # fill in database URL and secrets
cd backend && alembic upgrade head && cd ..

uvicorn app.main:app --app-dir backend --reload
```

Run the tests from the repository root, so the right `.env` is loaded:

```bash
APP_ENV=test pytest
node --test team-console/tests/
```

Production deployment, migrations and the model gateway are maintainer-only; see `docs/OPERATIONS.md`.

## Status

Stage 0 is complete and Stage 1 is in production use. The agent infrastructure is built and tested, and the full agent-session path is in integration:

- ✅ Tenancy, auth, console, task isolation, workspace Git, quotas
- 🔧 Agent session create/start/stop end-to-end acceptance
- ⏸️ Real model inference — gateway stays `disabled` until an approved provider and data-sharing consent are configured

Details: [`docs/STATUS.md`](docs/STATUS.md) · [中文进展报告](docs/STATUS.zh-CN.md)

## Contributing

Student contributors work on frontend, docs, tests, mock data and API adapters by default. Authentication, authorization, migrations, mail integration, workspace broker and deployment stay with maintainers. Every task runs in its own worktree, uses synthetic data only (no student personal data, images or school records), and needs a maintainer's approval to merge. AI agents follow [`AGENTS.md`](AGENTS.md).

## License

[GPL-3.0](LICENSE) © VeyinoTeam
