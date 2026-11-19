# Testes e qualidade

## Números

| Suite | Onde | Testes | Ferramenta |
|---|---|---|---|
| Unitários | `tests/unit/` | 114 | `node:test` |
| API (ponta a ponta) | `tests/api/` | 119 | `node:test` + Postgres de verdade |
| Componentes React | `client/tests/` | 172 | Vitest + jsdom + Testing Library |

| Cobertura de linhas | Meta | Atual |
|---|---|---|
| Backend | 75% | 89,62% (1927/2150) |
| Frontend | 25% | 72,58% (1957/2696) — 66,13% só com o Vitest |

## Como rodar

```bash
npm test               # tudo
npm run test:unit      # só unitários (rápido, sem banco)
npm run test:api       # só API (cria um banco de teste próprio)
npm run test:client    # só componentes
npm run test:coverage  # tudo, medido, falha se não bater as metas
```

Relatórios: `coverage/index.html` (backend) e `coverage/frontend/index.html` (frontend).

## O que cada suite prova

**Unitários** — as regras puras que quebrariam caladas numa refatoração: poda de ligações órfãs (RN-12), separação de tags, posse de elemento pelo centro da tela, formatação de texto por trecho, câmera do simulador, seleção múltipla.

**API** — cada arquivo sobe o seu próprio banco (criado pelo runner de migrations de verdade) e o seu próprio `server.js`. Cobre permissões (404 para recurso alheio), as regras de publicação, o like único mesmo com seis cliques simultâneos, o 409 de edição concorrente, a guarda e a restauração de contas, a troca de e-mail e o bloqueio do login depois de cinco senhas erradas (o tempo "passa" empurrando as datas de `login_tentativas` para trás).

**Componentes** — as páginas sobem pelo app inteiro, com rotas e guardas de verdade e a API simulada no módulo. Os testes conferem o que o usuário vê: a mensagem em português, a chamada feita à API, o botão desligado.

## Como a cobertura é medida

1. `c8` roda unitários e API e mede o backend (`*.js` da raiz). O servidor de teste sai por `process.exit()` quando o teste fecha o stdin dele — com `kill()` o V8 não grava a cobertura e o `server.js` sumiria do relatório.
2. O Vitest mede os componentes.
3. `scripts/cobertura-frontend.mjs` junta os dois relatórios do frontend (ver ADR-006 em [[Decisões técnicas]]).

## Qualidade estática

| Ferramenta | O que verifica | Onde roda |
|---|---|---|
| oxlint | Regras de React e de JavaScript no `client/` | `npm run lint`, job `frontend` do CI |
