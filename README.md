# ci-templates

Reusable workflows do GitHub Actions para os projetos de `moraiscruz` e dos desenvolvedores dela.
Repo público de propósito: assim repos privados de qualquer conta podem chamar os workflows.
**Nunca coloque segredos, hostnames internos ou IDs aqui.**

| Workflow | O que faz |
|---|---|
| `ci-node.yml` | `npm ci` + scripts npm na ordem pedida (`lint typecheck test build`), Postgres 17 opcional. Não recebe segredos, então é seguro para PR de fork. |
| `deploy-dokploy.yml` | build da imagem `ghcr.io/<owner>/<repo>:sha-<commit>`, deploy no Dokploy via Tailscale, health check e rollback automático para a imagem anterior. |

## Uso

```yaml
# .github/workflows/ci.yml
on:
  pull_request:
  push:
    branches: [main]
jobs:
  ci:
    uses: moraiscruz/ci-templates/.github/workflows/ci-node.yml@main
    with:
      steps: "lint typecheck test build"
  deploy:
    if: github.event_name == 'push'
    needs: ci
    uses: moraiscruz/ci-templates/.github/workflows/deploy-dokploy.yml@main
    permissions: { contents: read, packages: write }
    with:
      health-url: https://example.com/api/health
      dokploy-url: ${{ vars.DOKPLOY_URL }}
    secrets: inherit
```

Secrets do repo que faz o deploy: `TS_OAUTH_CLIENT_ID`, `TS_OAUTH_SECRET`, `DOKPLOY_API_KEY`, `DOKPLOY_APPLICATION_ID`.
Variable: `DOKPLOY_URL`.

## Estado
Ainda **sem tag `v1`**: os endpoints da API do Dokploy precisam ser validados num projeto piloto.
Até lá, use `@main` só em projeto descartável.
