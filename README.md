# ci-templates

Reusable workflows do GitHub Actions para os projetos de `moraiscruz` e dos desenvolvedores dela.
Repo público de propósito: assim repos privados de qualquer conta podem chamar os workflows.
**Nunca coloque segredos, hostnames internos ou IDs aqui.**

| Workflow | O que faz | Segredos |
|---|---|---|
| `ci-node.yml` | `npm ci` + scripts npm na ordem pedida (`lint typecheck test build`), Postgres 17 opcional | nenhum: seguro para PR de fork |
| `build-image.yml` | build da imagem `ghcr.io/<owner>/<repo>:sha-<commit>` | só `GITHUB_TOKEN` |
| `deploy-dokploy.yml` | troca a imagem do app no Dokploy, faz deploy, espera a **nova** versão responder, rollback se falhar | Tailscale + Dokploy |
| `ghcr-retention.yml` | apaga imagens antigas, mantém as 15 mais novas e toda tag `vX.Y.Z` | só `GITHUB_TOKEN` |

## Uso

```yaml
# .github/workflows/pipeline.yml
on:
  pull_request:
  push:
    branches: [main]
  workflow_dispatch:
jobs:
  ci:
    uses: moraiscruz/ci-templates/.github/workflows/ci-node.yml@main
  build:
    needs: ci
    if: github.event_name != 'pull_request'
    uses: moraiscruz/ci-templates/.github/workflows/build-image.yml@main
    permissions: { contents: read, packages: write }
  deploy:
    needs: build
    if: vars.DEPLOY_ENABLED == 'true'
    uses: moraiscruz/ci-templates/.github/workflows/deploy-dokploy.yml@main
    with:
      image: ${{ needs.build.outputs.image }}
      health-url: https://example.com/api/health
      dokploy-url: ${{ vars.DOKPLOY_URL }}
      ts-audience: ${{ vars.TS_AUDIENCE }}
    permissions: { id-token: write }
    secrets: inherit
```

Regras que o desenho garante:
- Não existe deploy sem CI verde (`needs`), e PR nunca chega ao job de deploy.
- O Dokploy recebe sempre `sha-<commit>`, nunca `latest`. Rollback = imagem anterior.
- O health check precisa devolver o commit (`APP_VERSION`, passado como build-arg). Senão,
  use `check-version: false` e aceite que o teste não distingue versão nova de velha.

Secrets do repo que faz deploy: `TS_OAUTH_CLIENT_ID`, `DOKPLOY_API_KEY`, `DOKPLOY_APPLICATION_ID`.
Variables: `DOKPLOY_URL`, `TS_AUDIENCE`, `DEPLOY_ENABLED`, `HEALTH_URL`.

Tailscale: use uma Trust credential **OIDC** (Settings → Trust credentials), issuer GitHub Actions,
subject `repo:<owner>/<repo>:ref:refs/heads/main`. Nenhum segredo do Tailscale fica no GitHub, e
só a `main` daquele repo consegue entrar na tailnet. O modo antigo (OAuth client + `TS_OAUTH_SECRET`)
continua funcionando se `ts-audience` ficar vazio.

## Estado
Ainda **sem tag `v1`**: os endpoints da API do Dokploy precisam ser validados num projeto piloto.
Até lá, use `@main` só em projeto descartável.
