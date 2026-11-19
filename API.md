# API

Todas as rotas respondem JSON. Erros vêm como `{ "message": "..." }`, em português. Rotas marcadas com * exigem o header `Authorization: Bearer <token>`.

Convenção importante: **recurso de outra pessoa responde 404, não 403**. A consulta já filtra pelo dono, então a API nem confirma que o projeto existe. A exceção é `/api/admin/*`, que responde 403 — ali a rota existe para todos e o que falta é o papel.

## Públicas

| Método | Rota | O que faz |
|---|---|---|
| GET | `/api/health` | Estado do servidor, banco, SMTP e armazenamento |
| GET | `/api/termos` | Texto e versão vigente dos Termos de Uso |

## Autenticação

| Método | Rota | O que faz |
|---|---|---|
| POST | `/api/auth/register` | Cadastro pendente; exige `termsVersion` vigente |
| POST | `/api/auth/email-verification/resend` | Reenvia o código |
| POST | `/api/auth/email-verification/verify` | Confirma e cria a conta |
| POST | `/api/auth/login` | Devolve o JWT. Na 5ª senha errada seguida, **429** com `Retry-After`: o e-mail fica bloqueado por 5 minutos |
| GET * | `/api/auth/me` | Dados da sessão (inclui `admin`, `dono`, troca de e-mail pendente) |
| POST | `/api/auth/password-recovery` | Envia o código de recuperação |
| POST | `/api/auth/password-recovery/verify` | Confere o código |
| POST | `/api/auth/password-recovery/reset` | Define a nova senha |

## Conta e perfil *

| Método | Rota | O que faz |
|---|---|---|
| PATCH | `/api/users/me` | Nome, bio e cor |
| POST | `/api/users/me/email` | Pede a troca de e-mail (exige a senha) |
| POST | `/api/users/me/email/confirmar` | Confirma com o código enviado ao novo endereço |
| DELETE | `/api/users/me/email` | Desiste da troca |
| POST / DELETE | `/api/users/me/foto` | Envia / remove a foto de perfil |
| DELETE | `/api/users/me` | Exclui a conta (exige a senha) |
| GET | `/api/users/:id/perfil` | Perfil público e obras |
| GET | `/api/users/me/denuncias` | O que eu denunciei |
| POST | `/api/users/:id/denuncia` | Denuncia um criador |
| GET | `/api/avisos` | Avisos não lidos |
| POST | `/api/avisos/:id/lido` | Marca o aviso como lido |

## Projetos *

| Método | Rota | Quem | O que faz |
|---|---|---|---|
| GET | `/api/projects` | todos | Vitrine (publicados, com `salvo` de quem pede) |
| GET | `/api/projects/mine` | dono | Meus projetos |
| GET | `/api/projects/compartilhados` | colaborador | Projetos compartilhados comigo |
| POST | `/api/projects` | todos | Cria (nasce privado) |
| GET | `/api/projects/:id` | dono, colaborador | Projeto para edição, com `papel` |
| PATCH | `/api/projects/:id` | dono | Título, descrição, tags — **409 se publicado** |
| PATCH | `/api/projects/:id/status` | dono | Publicar / privatizar (RN-08) |
| PUT | `/api/projects/:id/conteudo` | dono, colaborador | Grava o canvas; com `versao` desatualizada, **409** |
| GET | `/api/projects/:id/versao` | dono, colaborador | Versão atual do conteúdo (sincronia a cada 10 s) |
| DELETE | `/api/projects/:id` | dono | Exclui, com os arquivos no Cloudinary |
| GET | `/api/projects/:id/leitura` | todos | Leitura — **só se publicado** |
| PUT / DELETE | `/api/projects/:id/like` | todos | Curte / descurte (RN-14) |
| PUT / DELETE | `/api/projects/:id/salvo` | todos | Salva / tira dos salvos |
| POST | `/api/projects/:id/denuncia` | todos, menos o autor | Denuncia (não se desfaz) |

## Imagens *

| Método | Rota | O que faz |
|---|---|---|
| GET / POST | `/api/projects/:id/imagens` | Lista / envia imagem do canvas (até 5 MB, `image/*`) |
| DELETE | `/api/imagens/:id` | Apaga a imagem e o arquivo |
| POST | `/api/projects/:id/capa` | Troca a capa (apaga a anterior) |

## Compartilhamento *

| Método | Rota | Quem | O que faz |
|---|---|---|---|
| GET | `/api/projects/:id/compartilhamento` | dono | Links ativos e colaboradores |
| POST | `/api/projects/:id/links` | dono | Gera link (`tipo`, `horas` = 1, 24 ou 72); o token vem **só nesta resposta** |
| DELETE | `/api/projects/:id/links/:linkId` | dono | Revoga |
| DELETE | `/api/projects/:id/colaboradores/:userId` | dono, ou o próprio | Remove / sai |
| GET | `/api/convites/:token` | todos | Abre o convite (404 se inválido ou vencido) |
| POST | `/api/convites/:token/aceitar` | todos | Vira colaborador |

## Administração * (só administradores — 403 para os demais)

| Método | Rota | O que faz |
|---|---|---|
| GET | `/api/admin/denuncias` | Obras e criadores denunciados |
| DELETE | `/api/admin/projetos/:id` | Exclui obra e avisa o autor |
| GET | `/api/admin/usuarios` | Busca conta por e-mail |
| DELETE | `/api/admin/usuarios/:id` | Encerra conta (vai para a guarda) |
| GET | `/api/admin/contas-excluidas` | Cópias no prazo |
| POST | `/api/admin/contas-excluidas/:id/restaurar` | Restaura conta encerrada pela moderação |
| GET / POST | `/api/admin/admins` | Lista / concede administrador |
| DELETE | `/api/admin/admins/:id` | Revoga (o dono não pode ser revogado) |
