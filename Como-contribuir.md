# Como contribuir

## Fluxo de trabalho

1. Abra uma **issue** descrevendo o problema ou a funcionalidade.
2. Crie um branch a partir da `main`: `feature/<assunto>` ou `fix/<assunto>`.
3. Faça commits pequenos, com mensagem descritiva **em português**, no imperativo ou no presente:
   - Correto: `troca de e-mail exige a senha atual`
   - Correto: `corrige contador dos Termos que perdia tiques`
   - Errado: `hotfix`, `ajustes`, `teste`
4. Rode `npm test` antes de abrir o pull request.
5. Abra o **PR** contra a `main`, citando a issue (`Closes #12`). O CI roda lint, build, testes e cobertura; o PR só entra com tudo verde.
6. Depois do merge, a `main` vai ao ar sozinha.

## Convenções do código

- Código, interface, mensagens de erro e commits **em português**.
- Erro previsto na API: `throw new ErroHttp(status, 'mensagem')` — o wrapper `rota()` responde `{ message }`.
- Recurso de outra pessoa: **404**, não 403 (o filtro pelo dono fica na consulta).
- Schema: sempre uma **migration nova** numerada; nunca edite uma já aplicada.
- Elementos do canvas são **imutáveis**: toda edição cria um objeto novo (o cache de medição de texto depende disso).
- Mudou `tags.js` na raiz? Mude `client/src/tags.js` também — um teste compara as duas cópias.
- Mudou o texto dos Termos? Suba a `versao` em `termos.js`.

## Onde pôr um teste novo

| O que mudou | Onde testar |
|---|---|
| Regra pura (sem React) | `tests/unit/*.test.mjs` |
| Rota da API | `tests/api/*.test.mjs` — use `iniciarAmbiente()` e e-mails `@example.com` |
| Componente ou página | `client/tests/*.test.jsx` — API simulada com `simularApi()` |

## Antes de mexer no canvas

A organização de `client/src/canvas/` está em [[Arquitetura]]. Duas armadilhas já custaram caro:

- a captura de ponteiro faz `click` e `dblclick` chegarem com `event.target` no `<svg>`, não no elemento — use o alvo guardado no `pointerdown`;
- evento sintético disparado direto no elemento não prova que a interação funciona; teste com o mouse de verdade.
