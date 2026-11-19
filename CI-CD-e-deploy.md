# CI/CD e deploy

Tudo passa pelo GitHub Actions. **Não existe deploy manual**: um push na `main` testa e publica sozinho. O guia operacional completo (criar a infraestrutura, configurar segredos, desligar tudo) está em [`docs/deploy.md`](https://github.com/Lexandrex/Schedio/blob/main/docs/deploy.md).

## Pipeline `CI/CD` (`.github/workflows/ci.yml`)

```
             ┌─> frontend  (npm ci, lint, build)     ─┐
versao ──────┤                                        ├─> deploy (só na main)
             └─> testes    (Postgres 16, suite       ─┘
                            inteira + metas de cobertura)
```

| Job | O que faz | Se falhar |
|---|---|---|
| `versao` | Resolve qual commit vai ao ar (o atual, ou o informado para rollback) e recusa commit fora da `main` | Nada roda |
| `frontend` | `npm ci`, `oxlint`, `vite build` | Sem deploy |
| `testes` | Sobe um Postgres em contêiner, roda as três suites e confere 75% / 25%; sobe o relatório de cobertura como artefato | Sem deploy |
| `deploy` | Build, login no Azure por OIDC, migrations, configuração do App Service, publicação e **smoke test** em `/api/health` | O App Service continua na versão anterior |

**Gatilhos:** push na `main`, pull request (sem o job `deploy`) e manual (*Run workflow*), que aceita uma `versao` para rollback.

**Para tornar o deploy manual** em vez de automático: tirar `push` do `on:` (fica só o *Run workflow*), ou exigir aprovação no Environment `producao` (*Settings → Environments → Required reviewers*).

## Segredos

Ficam no Environment `producao` do GitHub (*Settings → Environments*), nunca no repositório: `DATABASE_URL`, `JWT_SECRET`, `SMTP_*`, `CLOUDINARY_*` e os IDs do Azure. O login no Azure é por identidade federada (OIDC), sem senha guardada.

## Rollback

| Caminho | Como | Quando |
|---|---|---|
| Rápido | *Actions → CI/CD → Run workflow* com `versao` = SHA ou tag que já esteve no ar | Emergência |
| Padrão | `git revert <commit>` e push na `main` | Para ficar valendo |

Nos dois casos os testes rodam de novo sobre a versão escolhida. **Migration não volta** — por isso toda migration é aditiva e o código antigo funciona com o banco novo.

Testado em 07/11/2026: publicar → voltar para `3d2c7ba` → voltar para a atual, cerca de 5 min cada ([registro em docs/deploy.md](https://github.com/Lexandrex/Schedio/blob/main/docs/deploy.md#teste-realizado-em-07112026)).

## Pausar e retomar (`producao.yml`)

Para economizar o crédito do Azure: *Actions → Pausar ou retomar produção → Run workflow*. Pausado, o App Service para e o plano desce para o gratuito; o PostgreSQL para. Uma checagem diária mantém o banco parado enquanto o site estiver pausado (o Azure o religa sozinho após 7 dias).

## Versões

As releases ficam em [Releases](https://github.com/Lexandrex/Schedio/releases).
