# Decisões técnicas (ADRs)

Cada decisão segue o formato curto de um *Architecture Decision Record*: **contexto** (o problema), **decisão** (o que foi feito), **consequências** (o que se ganha e o que se paga). Decisões novas entram no fim, numeradas; uma decisão revista não é apagada — ganha o status *Substituída por ADR-XXX*.

| ADR | Decisão | Status |
|---|---|---|
| 001 | Documento do canvas em JSONB no PostgreSQL, não em MongoDB | Aceita |
| 002 | Conta só existe depois da confirmação do e-mail | Aceita |
| 003 | Tags num texto só, separadas na leitura | Aceita |
| 004 | Medir texto com canvas 2D fora da tela, não com `getBBox` | Aceita |
| 005 | Azure + GitHub Actions com OIDC, sem segredo de longa duração | Aceita |
| 006 | Cobertura do frontend combinando `node:test` e Vitest | Aceita |
| 007 | Links de compartilhamento guardam só o hash do token | Aceita |
| 008 | Backend em `server.js` único em vez das camadas do RFC | Aceita |
| 009 | Limite de tentativas de login por e-mail, guardado no banco | Aceita |


---

## ADR-001 — Documento do canvas em JSONB, não em MongoDB

**Contexto.** O RFC previa MongoDB para o estado do editor (telas, elementos, ligações): um documento grande, aninhado e de forma variável. Integrar um segundo banco significaria outra conexão, outro serviço hospedado, outro backup e outra camada de testes — antes mesmo de o editor existir.

**Decisão.** O documento fica em `projetos.conteudo` (JSONB), **no mesmo formato** que iria para o MongoDB.

**Consequências.**
-  Um banco só para operar, testar e pagar; o projeto e o seu conteúdo são gravados na mesma transação.
-  JSONB é binário e indexável; o PostgreSQL consulta dentro dele se for preciso.
-  Migrar depois é mover o JSON — o editor não muda.
-  Cada salvamento grava o documento inteiro (não há atualização parcial).

## ADR-002 — A conta só existe depois da confirmação do e-mail

**Contexto.** Gravar o usuário no cadastro e marcar "verificado" depois deixa contas fantasmas, e-mails tomados por quem nunca confirmou e regras espalhadas ("está verificado?") por todo o código.

**Decisão.** O cadastro grava em `pending_registrations`; o `INSERT` em `users` só acontece na verificação do código. O JWT só é emitido no login.

**Consequências.**
-  Todo registro em `users` é de alguém que provou ser dono do e-mail; nenhuma rota precisa checar isso.
-  Recadastrar antes de confirmar só renova a pendência.
-  Login com e-mail não confirmado responde "E-mail não cadastrado" — é verdade, mas pode surpreender.
- A mesma ideia vale na troca de e-mail (RF-04): o novo só entra em `users.email` depois do código.

## ADR-003 — Tags num texto só, separadas na leitura

**Contexto.** O campo nasceu como categoria única (`projetos.categoria`) e passou a aceitar várias tags.

**Decisão.** O banco guarda as tags num texto canônico (`"a, b, c"`); a separação (vírgula **e** espaço, repetidas descartadas ignorando acento e caixa) é feita por `parseTags`, que existe em duas cópias: `tags.js` (backend, CommonJS) e `client/src/tags.js` (frontend, ESM).

**Consequências.**
-  Tag não tem espaço no meio ("ficção científica" viram duas) — o campo avisa o usuário.

## ADR-004 — Medir texto com canvas 2D fora da tela

**Contexto.** Alinhar e quebrar texto exige saber a largura antes de desenhar. `getBBox` só mede o que já foi renderizado, o que cria o ciclo medir → posicionar → medir.

**Decisão.** `textMetrics.js` mede com `measureText` de um canvas 2D fora da tela, com cache pela identidade do elemento (`WeakMap`).

**Consequências.**
-  Layout calculado antes da pintura; com o cache, uma tecla custa ~15 ms num projeto que antes levava ~300 ms por render.
-  Elementos precisam ser imutáveis (toda edição cria um objeto novo), senão o cache fica velho.
-  O cache é esquecido quando uma fonte web termina de carregar.

## ADR-005 — Azure + GitHub Actions com OIDC

**Contexto.** As regras da disciplina vedam Vercel, Netlify, Render e Firebase Hosting, e reprovam deploy manual por SSH ou FTP.

**Decisão.** App Service (Linux, Node 22) e PostgreSQL Flexible Server no Azure; o deploy é um job do GitHub Actions que entra no Azure por **OIDC** (identidade federada), sem senha guardada no GitHub. Infraestrutura criada por script (`infra/provisionar.sh`).

**Consequências.**
-  Nenhum segredo de longa duração para vazar; a identidade só vale para o Environment `producao`.
-  Todo deploy passa por lint, build e testes.
-  Custo fixo (~US$ 47/mês); por isso existe o workflow de pausar e retomar.

## ADR-006 — Cobertura do frontend combinando dois runners

**Contexto.** As regras puras do client são testadas por `node:test` (sem navegador); os componentes React, por Vitest + jsdom. O c8 conta toda linha do arquivo, inclusive comentário; o Vitest conta só linha executável.

**Decisão.** `scripts/cobertura-frontend.mjs` usa as linhas executáveis do Vitest como denominador e conta como coberta a linha que qualquer um dos dois executou. Arquivos que nenhum teste importa entram com 0%.

**Consequências.**
- Testes agora levam em consideração apenas linhas de função.

## ADR-007 — Links de compartilhamento guardam só o hash

**Contexto.** Um link de colaboração dá acesso de edição. Se o banco vazasse com os tokens em texto, todos os links valeriam para quem os tivesse.

**Decisão.** O token é aleatório (24 bytes) e só o SHA-256 dele é gravado. O link aparece uma única vez, na resposta que o cria. Prazos fixos de 1, 24 ou 72 h (RN-20).

**Consequências.**
-  Um vazamento do banco não revela nenhum link.
-  Não dá para mostrar um link de novo — o dono gera outro.


## ADR-008 — Backend em arquivo único 

**Contexto.** A proposta era aplicar boas práticas e ter uma arquitetura completa, demonstrando domínio e competência na área de desenvolvimento.

**Decisão.** A complexidade da cobertura de testes, somada ao curto prazo, resultou na adoção de um método mais simples, utilizando um único arquivo.

**Consequências.**
-  Menor rastreabilidade de funções.
-  Falta de boas práticas.
-  Mais simples de implementar.


## ADR-009 — Limite de tentativas de login por e-mail, guardado no banco

**Contexto.** O login respondia a quantas senhas alguém quisesse testar, o que deixava qualquer conta aberta a força bruta.

**Decisão.** Cinco senhas erradas seguidas bloqueiam o login daquele e-mail por cinco minutos (429 com `Retry-After`). A checagem vem antes da senha, então nem a senha certa entra durante o bloqueio. A contagem fica na tabela `login_tentativas`, por e-mail normalizado, e não na memória do processo. Um login certo zera a contagem, e falhas espaçadas por mais de 15 minutos não se acumulam. Cada falha é gravada num único `INSERT ... ON CONFLICT`, para tentativas simultâneas não se perderem.

**Consequências.**
-  Reiniciar o servidor não zera o bloqueio, e ele valeria igual com mais de uma instância.
-  E-mail que não existe também é contado, então o bloqueio não depende de a conta existir.
-  Quem sabe o e-mail de alguém consegue travar o login dessa pessoa por cinco minutos.
-  Não há limite por IP: testar uma senha em muitos e-mails diferentes não é barrado.
