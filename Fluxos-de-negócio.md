# Fluxos de negócio

A linha Web Apps exige **ao menos três fluxos completos**. O Schedio Drasis tem cinco. Os diagramas do RFC estão em [Fluxos e Comportamento do Sistema](https://github.com/Lexandrex/Schedio/blob/main/README.md#3-fluxos-e-comportamento-do-sistema).

![Fluxo principal](https://github.com/Lexandrex/Schedio/blob/main/Screenshots/Fluxoprincipal.png?raw=true)

## 1. Entrar na plataforma

1. **Cadastro** — e-mail, senha e aceite dos Termos (o botão só libera depois de 5 s de leitura). O servidor grava em `pending_registrations`, **não** em `users`, e envia um código de 6 dígitos por e-mail.
2. **Confirmação** — com o código certo, a conta nasce em `users` e a linha pendente some. Antes disso a conta não existe: o login responde "E-mail não cadastrado".
3. **Login** — devolve um JWT, guardado no navegador. Cinco senhas erradas seguidas bloqueiam o login daquele e-mail por 5 minutos.
4. **Recuperação de senha** — e-mail → código → nova senha.
5. **Alternar entre Telespectador e Editor** — o menu da conta leva de *Início* (vitrine e leitura) a *Editor* (os próprios projetos e o canvas) e de volta, sem sair da sessão. As duas áreas exigem login (RF-05, RF-06, RN-03).

Regras: RN-01, RN-02, RN-03, RNF-03. Testes: `tests/api/auth.test.mjs`, `tests/api/termos.test.mjs`, `tests/api/tentativas-login.test.mjs`, `client/tests/autenticacao.test.jsx`.

## 2. Criar e publicar uma história

![Fluxo do editor](https://github.com/Lexandrex/Schedio/blob/main/Screenshots/FluxoprincipalEditor.png?raw=true)

1. Em `/editor`, **Novo projeto**: título, tags e descrição. O projeto nasce **privado**.
2. No canvas, o autor cria **telas**, põe formas, textos, ícones e imagens.
3. Liga elementos a telas com **gatilho** (clique, mouse, rolagem, tempo) e **transição**.
4. **Simular** abre a história como o leitor verá.
5. O canvas salva sozinho a cada 10 s (e com Ctrl+S).
6. **Publicar** salva antes e muda o status. Sem conteúdo, o servidor recusa (RN-08).

Regras: RN-04, RN-05, RN-08, RN-10, RN-12. Testes: `tests/api/projetos.test.mjs`, `client/tests/editor.test.jsx`, `tests/unit/connections.test.mjs`.

## 3. Ler e interagir

![Fluxo alternativo](https://github.com/Lexandrex/Schedio/blob/main/Screenshots/FluxoAlternado.png?raw=true)

1. Na tela inicial, o leitor **pesquisa** ou filtra por **tag**.
2. A **apresentação** mostra capa, autor, data e sinopse.
3. **Ler** abre o leitor. Quando a tela tem mais de um caminho, a seta "avançar" fica desabilitada: a escolha é do leitor, clicando no conteúdo — é isso que faz a história ramificar.
4. Ao sair, o leitor pode **curtir**, **salvar** para depois, **compartilhar** o link ou **denunciar**.

Regras: RN-06, RN-07, RN-13, RN-14, RN-16. Testes: `tests/api/interacoes.test.mjs`, `client/tests/leitura.test.jsx`, `client/tests/paginas.test.jsx`.

## 4. Colaborar

1. O dono abre **Compartilhar** no canvas e gera um link de **visualização** ou de **colaboração**, com prazo de 1, 24 ou 72 h.
2. O link aparece **uma vez** — o banco guarda só o hash.
3. Quem abre o link sem sessão passa pelo login e volta ao convite.
4. Visualização: vê e simula, sem gravar. Colaboração: ao aceitar, passa a editar o canvas.
5. Se dois salvam ao mesmo tempo, o segundo recebe **409** e escolhe entre recarregar ou sobrescrever.

Regras: RN-17 a RN-20. Testes: `tests/api/compartilhamento.test.mjs`, `client/tests/compartilhamento.test.jsx`.

## 5. Moderar

1. Denúncias somam contadores em `projetos.denuncias` e `users.denuncias`.
2. Em `/admin`, o administrador vê obras e criadores do mais para o menos denunciado.
3. Pode excluir uma obra (o autor recebe um aviso na plataforma e por e-mail) ou encerrar uma conta.
4. Conta encerrada pela moderação pode ser **restaurada** dentro do prazo dos Termos.

Regras: RN-15. Testes: `tests/api/administracao.test.mjs`, `client/tests/administracao.test.jsx`.
