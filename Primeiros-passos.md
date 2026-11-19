# Primeiros passos

Como rodar o Schedio Drasis na sua máquina, do clone até a tela de login.

## Pré-requisitos

- **Node.js 22** (o CI e a produção usam essa versão)
- **PostgreSQL 16** rodando localmente
- Opcional: conta SMTP (para o cadastro e a recuperação de senha) e conta no Cloudinary (para imagens)

## 1. Clonar e instalar

São **dois pacotes npm independentes**: a raiz (backend, CommonJS) e `client/` (frontend, ESM). Cada um tem o seu `package.json` e lockfile.

```bash
git clone https://github.com/Lexandrex/Schedio.git
cd Schedio
npm ci
npm --prefix client ci
```

## 2. Configurar o `.env`

Crie um `.env` na raiz (ele está no `.gitignore` e nunca vai para o repositório):

```ini
# Banco (ou use DATABASE_URL)
DB_HOST=localhost
DB_PORT=5432
DB_NAME=Schedio
DB_USER=postgres
DB_PASSWORD=sua-senha

# Autenticação
JWT_SECRET=um-segredo-longo-e-aleatorio
JWT_EXPIRES_IN=7d

# E-mail — sem isto, cadastro e recuperação de senha respondem 503
SMTP_HOST=smtp.seu-provedor.com
SMTP_PORT=587
SMTP_USER=
SMTP_PASS=

# Imagens — sem isto, só as rotas de imagem respondem 503
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=

# Conta dona da plataforma (acesso a /admin)
ADMIN_DONO_EMAIL=
```

| Variável ausente | O que acontece |
|---|---|
| `JWT_SECRET` | O servidor não sobe |
| `SMTP_USER` / `SMTP_PASS` | Cadastro e recuperação de senha respondem 503. Em produção, o servidor não sobe |
| Cloudinary | Só as rotas de imagem respondem 503; o resto funciona |
| `ADMIN_DONO_EMAIL` | Ninguém é administrador até ganhar a coluna `users.admin` pelo banco |

## 3. Criar o banco e aplicar as migrations

```bash
createdb Schedio
npm run db:migrate
npm run db:verify
```

O `db:migrate` aplica `db/migrations/*.sql` em ordem e registra cada uma em `schema_migrations`. O `db:verify` sai com erro se faltar alguma.

## 4. Rodar

**Modo integrado** (tudo em `localhost:4173`):

```bash
npm run build:client
npm run dev
```

**Modo com hot reload** (frontend em `localhost:5173`, API pelo proxy do Vite), em dois terminais:

```bash
npm run dev
```
```bash
npm run dev:client
```

> As duas metades atualizam de jeitos diferentes. O frontend precisa de `npm run build:client` no modo integrado; o backend precisa ser **reiniciado** (não há watch). Rota nova sem reiniciar aparece como **"Not Found"** em inglês — é o 404 padrão do Express, não um erro do app.

## 5. Conferir

```bash
curl http://localhost:4173/api/health
```

Resposta esperada: `{"status":"ok","database":"connected","smtp":"configured","storage":"configured"}`.

## Diagnóstico

| Comando | O que mostra |
|---|---|
| `npm run auth:inspect` | Contagens e colunas das tabelas de autenticação |
| `npm run smtp:inspect` | Se o SMTP está configurado (sem mostrar segredos) |
| `npm run storage:inspect` | Credenciais do Cloudinary e um ping na API |

## Próximo passo

Rode os testes: veja [[Testes e qualidade]].
