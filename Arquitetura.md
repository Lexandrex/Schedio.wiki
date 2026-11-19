# Arquitetura

Cliente-servidor: uma SPA em React conversa por HTTPS/JSON com uma API Express, que guarda os dados no PostgreSQL e os arquivos no Cloudinary. Em produção, o próprio Express serve o build do React — é um único App Service.

## C4 — Nível 1: Contexto

![Diagrama de contexto](https://github.com/Lexandrex/Schedio/blob/main/Screenshots/nivel1.png?raw=true)

Quem usa: **autor** (cria e publica), **leitor** (lê, curte, salva, denuncia), **administrador** (avalia denúncias). Sistemas externos: provedor SMTP e Cloudinary.

## C4 — Nível 2: Containers

![Diagrama de containers](https://github.com/Lexandrex/Schedio/blob/main/Screenshots/nivel2.png?raw=true)

| Container | Tecnologia | Responsabilidade |
|---|---|---|
| SPA | React 19 + Vite | Editor visual, leitor, telas de conta e de administração |
| API | Node 22 + Express | Regras de negócio, autenticação, acesso ao banco |
| Banco | PostgreSQL 16 | Usuários, projetos, interações; o documento do canvas em JSONB |
| Arquivos | Cloudinary | Capas, imagens do canvas e fotos de perfil |
| E-mail | SMTP | Códigos de confirmação, recuperação de senha, avisos |

## C4 — Nível 3: Componentes

![Diagrama de componentes](https://github.com/Lexandrex/Schedio/blob/main/Screenshots/nivel3.png?raw=true)

O RFC planejou o backend em camadas **Controller → Service → Repository**. O código atual concentra rotas, regras e consultas em `server.js`, com módulos de apoio separados:

| Arquivo | Papel |
|---|---|
| `server.js` | Rotas, validação e consultas SQL |
| `auth.js` | Emissão e validação do JWT (`signToken`, `requireAuth`) |
| `db.js` | Pool de conexões `pg` |
| `storage.js` | Isola o SDK do Cloudinary (`uploadBuffer`, `destroyImage`) |
| `contasExcluidas.js` | Arquivar, restaurar e expurgar contas excluídas |
| `termos.js` | Texto e versão dos Termos de Uso (fonte única) |
| `tags.js` | Separação e normalização das tags |

### Frontend (`client/src/`)

| Pasta | Conteúdo |
|---|---|
| `pages/` | Uma página por rota (`HomePage`, `EditorPage`, `CanvasPage`, `ProjectDetailPage`, `AdminPage`...) |
| `components/` | Peças reutilizadas (`TermsDialog`, `Avatar`, `CategoryTabs`, `Avisos`...) |
| `canvas/` | Editor visual: `CanvasStage` (mapa, pan/zoom), `PropertiesPanel`, `TextEditor`, `PrototypePlayer` (simulação) e as regras puras (`elements.js`, `connections.js`, `richText.js`, `textMetrics.js`, `smartAnimate.js`) |
| `context/` | `AuthContext` — sessão e token |
| `routes/` | `RequireAuth` (guarda de rota) e `destino.js` (volta ao convite depois do login) |
| `api.js` | `apiRequest`: põe o `Bearer` e trata a resposta |

## O caminho de uma requisição

Exemplo: o autor clica **Publicar** no editor.

```
EditorPage (clique)
  → api.js  apiRequest('PATCH', '/api/projects/:id/status', { status: 'publicado' })
            + header Authorization: Bearer <JWT do localStorage>
  → Express  express.json()  →  rota PATCH /api/projects/:id/status
  → auth.js  requireAuth: valida o JWT (HS256) e põe request.userId
  → server.js  confere dono (WHERE id = $1 AND usuario_id = $2) e a RN-08
  → db.js  pool.query(...)  →  PostgreSQL
  ← 200 { project }  |  400/404 { message }
  ← api.js  devolve o JSON ou lança Error(message)
EditorPage  atualiza a lista
```

Erros previstos viram `ErroHttp(status, mensagem)` e o wrapper `rota()` responde `{ message }`. Erro inesperado vai ao handler final, que registra com `console.error` (visível nos logs — ver [[Monitoramento]]) e responde 500.

## Produção

```
Navegador ──HTTPS──> Azure App Service (Linux B1, Node 22) ──TLS──> Azure PostgreSQL Flexible Server
                         serve a API e o client/dist
                               └─ logs ──> Log Stream e Log Analytics
GitHub Actions ──OIDC──> Azure    (deploy a cada push na main)
Monitor externo ──a cada 5 min──> GET /api/health
```

Detalhes em [[CI CD e deploy]].
