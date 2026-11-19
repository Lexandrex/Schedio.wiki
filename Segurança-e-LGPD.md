# Segurança e LGPD

## Autenticação e autorização

| Ponto | Como é feito | Onde |
|---|---|---|
| Senhas | bcrypt com custo 12; a senha nunca é gravada nem devolvida | `server.js` (cadastro, troca de senha) |
| Sessão | JWT assinado com `JWT_SECRET` em **HS256**; o `verify` aceita só esse algoritmo | `auth.js` |
| Rotas protegidas | `requireAuth` exige `Authorization: Bearer` | `auth.js` |
| Dados de outra pessoa | O filtro pelo dono está **na própria consulta** (`WHERE id = $1 AND usuario_id = $2`); quem não é dono recebe 404 | `server.js` |
| Administração | `requireAdmin`; o dono da plataforma vem da configuração (`ADMIN_DONO_EMAIL`) e não pode ser revogado | `server.js` |
| Códigos por e-mail | 6 dígitos aleatórios (`crypto.randomInt`), gravados como hash, com prazo | cadastro, recuperação, troca de e-mail |
| Links de compartilhamento | Token aleatório; o banco guarda só o SHA-256 | ADR-007 em [[Decisões técnicas]] |

## Ataques comuns

| Ataque | Proteção |
|---|---|
| SQL injection | Todas as consultas são parametrizadas (`$1`, `$2`) — nenhum valor do usuário é concatenado no SQL |
| XSS | O React escapa todo texto; o projeto não usa `dangerouslySetInnerHTML` |
| CSRF | O token vai no header `Authorization`, não em cookie — o navegador não o envia sozinho para outro site |
| Upload malicioso | Só `image/*`, até 5 MB, direto da memória para o Cloudinary — nada é gravado em disco |
| Corpo gigante | `express.json` limitado a 2 MB |
| Força bruta no login | 5 senhas erradas seguidas bloqueiam o login daquele e-mail por **5 minutos** (429 com `Retry-After`), até para a senha certa. A contagem fica no banco (`login_tentativas`) e zera com um login certo — ADR-009 em [[Decisões técnicas]]. Limitação: não há limite por IP, e quem sabe o e-mail de alguém consegue travar o login dessa pessoa por 5 minutos |

## Infraestrutura

- **HTTPS obrigatório** no App Service (`--https-only`), TLS 1.2 no mínimo, FTP desligado.
- Banco com conexão TLS (`sslmode=require`) e acesso controlado por firewall.
- Segredos só no Environment `producao` do GitHub; senhas do banco e `JWT_SECRET` gerados aleatoriamente pelo script de provisionamento e nunca exibidos.
- Deploy por OIDC, sem credencial de longa duração.
- `.env` fora do Git.

## LGPD e dados pessoais

| Dado | Por quê | Por quanto tempo |
|---|---|---|
| E-mail | Login e comunicação (códigos, avisos) | Enquanto a conta existir |
| Nome, bio, foto, cor | Perfil público, informados pela pessoa | Enquanto a conta existir; a foto é apagada na hora da exclusão |
| Hash da senha | Autenticação | Enquanto a conta existir |
| Aceite dos Termos (versão e data) | Registro do consentimento | Enquanto a conta existir |
| Likes, salvos, denúncias feitas | Funcionamento da comunidade | Enquanto a conta existir |

- **Termos de Uso** (versão 1.2) aceitos no cadastro; o servidor recusa cadastro sem o aceite da versão vigente.
- **Exclusão de conta**: tira tudo da plataforma na hora (perfil, obras, e-mail livre para novo cadastro). Uma cópia de guarda fica em `contas_excluidas` por **6 meses**, conforme os Termos, e é apagada automaticamente depois (expurgo diário).
- Conta encerrada pela moderação pode ser restaurada dentro do prazo; a autoexclusão é definitiva.
- O e-mail do autor não é exposto nas telas públicas de convite.
