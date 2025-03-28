# 🧪 Testing Strategy

NeuroSync uses layered testing across all systems.

## 🧬 Python Backend

- `pytest` for unit + integration tests
- `black`, `ruff`, and `mypy` for lint + type safety

## ⚛️ React Frontend

- `jest` + `react-testing-library`
- CI enforced with GitHub Actions

## 🔁 End-to-End Flow Testing

- Emotion input → UI state → AI suggestion
- Simulated sessions w/ mock emotional inputs

## ✅ Test Automation

See `.github/workflows/test.yml` for details.
