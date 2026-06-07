# GitHub Actions CI/CD Pipeline — Docker Build & Push

An automated CI/CD pipeline using GitHub Actions that runs tests, builds a Docker image, tags it with the Git SHA, and pushes it to Docker Hub on every push to `main` — with zero manual steps.

## Pipeline Overview

```
Developer pushes to main
         │
         ▼
  ┌─────────────┐
  │  Job: test  │  ← Runs on every push + PR
  │  pytest     │
  └──────┬──────┘
         │ passes
         ▼
  ┌──────────────────┐
  │ Job: build-push  │  ← Only runs on main branch
  │                  │
  │ 1. Docker login  │
  │ 2. Build image   │
  │ 3. Tag: latest   │
  │ 4. Tag: sha-abc  │
  │ 5. Push to Hub   │
  └──────────────────┘
         │
         ▼
  Docker Hub: tejasops/flask-api:latest
             tejasops/flask-api:sha-a1b2c3d
```

## Key Features

| Feature | How |
|---|---|
| Triggered automatically | On every `git push` to `main` |
| Tests gate the build | `build-and-push` job has `needs: test` |
| PRs only run tests | `if: github.ref == 'refs/heads/main'` skips push on PRs |
| Dual tagging | `latest` + immutable `sha-xxxxxxx` tag per build |
| Layer caching | GitHub Actions cache reduces build time on repeat runs |
| Secrets management | Docker Hub credentials in GitHub Secrets, never in code |

## Setup

### 1. Add GitHub Secrets

Go to your repo → **Settings → Secrets and variables → Actions → New repository secret**

| Secret Name | Value |
|---|---|
| `DOCKERHUB_USERNAME` | Your Docker Hub username |
| `DOCKERHUB_TOKEN` | Docker Hub access token *(not your password)* |

> Generate a Docker Hub token at: hub.docker.com → Account Settings → Security → Access Tokens

### 2. Push to main

```bash
git add .
git commit -m "feat: add CI/CD pipeline"
git push origin main
```

### 3. Watch it run

Go to **Actions** tab in your GitHub repo. You'll see the workflow trigger in real time.

### 4. Pull the image

```bash
docker pull your-dockerhub-username/flask-api:latest
docker run -p 5000:5000 your-dockerhub-username/flask-api:latest
```

## Running Tests Locally

```bash
pip install -r requirements.txt pytest
pytest tests/ -v
```

Expected output:
```
tests/test_app.py::test_index   PASSED
tests/test_app.py::test_health  PASSED
2 passed in 0.12s
```

## Workflow File Breakdown

```yaml
on:
  push:
    branches: [main]     # Triggers on push to main
  pull_request:
    branches: [main]     # Triggers on PRs targeting main (tests only)
```

**Why two jobs?**  
Separating test and build into distinct jobs means:
- Pull requests only run tests (no unnecessary image pushes)
- A failing test blocks the build automatically
- Logs are cleanly separated in the Actions UI

**Why tag with Git SHA?**  
`latest` is mutable — it always points to the newest image. The `sha-xxxxxxx` tag is immutable — you can always roll back to an exact build. In real deployments, you deploy the SHA tag, not `latest`.

## What I Learned

- GitHub Secrets keep credentials out of code entirely — the workflow references `${{ secrets.TOKEN }}` without ever seeing the value in logs
- `needs: test` creates a job dependency — GitHub Actions won't start `build-and-push` until `test` completes successfully
- Layer caching (`cache-from: type=gha`) makes repeat builds significantly faster by reusing unchanged layers
- Tagging with Git SHA creates an audit trail — you can trace any running container back to the exact commit that built it

## Skills Demonstrated

- GitHub Actions workflow syntax (jobs, steps, conditionals, secrets)
- Docker build, tag, and push automation
- Test-gated deployment (tests must pass before image ships)
- CI/CD best practices (immutable tags, secret management, layer caching)
