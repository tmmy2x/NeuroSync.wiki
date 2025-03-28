# 🤖 CI/CD & DevOps

We use GitHub Actions for a clean, fast developer experience.

## ⚙️ Actions Workflow

- Python: install, lint (`black`, `ruff`), test
- Node: install, lint (`eslint`), test
- Type checking: `mypy`, `tsc`
- Matrix testing for dual environments

See: `.github/workflows/test.yml`

## 🚀 Deployment

- Dockerized via `docker-compose`
- Optional frontend deployment: Vercel
- Optional backend deploy: Render, Fly.io, or self-hosted

## ✅ Lint Commands

```bash
# Backend
black backend/
ruff backend/
mypy backend/

# Frontend
cd frontend
npm run lint
npm run typecheck
