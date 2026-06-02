# gitops-cicd-blueprints

Reference CI/CD pipeline implementations across GitLab CI, GitHub Actions, Jenkins, Tekton, and ArgoCD. Each blueprint covers the full build → test → containerise → deploy workflow with GitOps delivery.

## Blueprints Included

| Tool | Use case | Location |
|------|----------|----------|
| GitLab CI | Multi-stage pipeline with Docker build + EKS deploy | `gitlab-ci/` |
| GitHub Actions | Self-hosted runners, matrix builds, ECR push | `github-actions/` |
| ArgoCD | GitOps app-of-apps pattern | `argocd/` |
| Tekton | Cloud-native pipeline with Tasks and Pipelines | `tekton/` |

## GitLab CI Pipeline

Features: branch-based environments, Docker layer caching, parallel test stages, automatic rollback on health-check failure.

```yaml
# See gitlab-ci/.gitlab-ci.yml
stages: [build, test, security-scan, push, deploy]
```

## GitHub Actions (Self-Hosted)

Features: self-hosted runner on EKS, matrix strategy for multi-arch builds, OIDC authentication to AWS (no long-lived keys).

## ArgoCD — App of Apps

Manages all application deployments declaratively. Changes to `argocd/apps/` automatically sync to the target cluster.

```
argocd/
├── apps/
│   ├── app-of-apps.yaml       # Root application
│   ├── inference-app.yaml
│   └── monitoring-app.yaml
└── projects/
    └── platform-project.yaml
```

## Tekton Pipeline

Full Kubernetes-native pipeline with reusable Tasks for git-clone, docker-build, trivy-scan, and kubectl-deploy.

## Design Principles

1. **No secrets in Git** — all credentials injected at runtime via Vault or Kubernetes Secrets
2. **Immutable images** — every commit produces a uniquely tagged image; `latest` is never used in production
3. **Progressive delivery** — canary and blue/green patterns documented in `docs/progressive-delivery.md`
4. **Fail fast** — linting and unit tests run in parallel before any build step

## License

MIT
