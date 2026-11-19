# Modelo de dados

PostgreSQL 16. O schema nasce inteiro de `db/migrations/` — um banco vazio + `npm run db:migrate` gera exatamente o que o app usa (os testes de API provam isso a cada execução, criando um banco do zero).

## Entidades

```
users ─┬─< projetos ─┬─< imagens
       │             ├─< projeto_links
       │             └─< projeto_colaboradores >─ users
       ├─< avisos
       └ (likes, salvos, reportados, criadores_reportados: arrays JSONB de ids)

pending_registrations      (cadastros ainda não confirmados — sem FK)
contas_excluidas           (cópia de guarda das contas excluídas — sem FK, de propósito)
login_tentativas           (senhas erradas por e-mail, para o bloqueio do login — sem FK)
schema_migrations          (controle do runner de migrations)
```

| Tabela | O que guarda | Pontos de atenção |
|---|---|---|
| `users` | Conta: e-mail único, hash da senha, nome, bio, foto, cor, aceite dos Termos, papel de administrador | Só existe **depois** da confirmação do e-mail |
| `pending_registrations` | Cadastro aguardando o código | Apagada na confirmação |
| `projetos` | Título, descrição, tags (`categoria`), capa, status, contadores, `conteudo` (JSONB) | `status` é `privado` ou `publicado` (CHECK) |
| `imagens` | URL + `public_id` de cada imagem do canvas | Cascade ao excluir o projeto |
| `projeto_links` | Hash do token, tipo (visualização/colaboração), vencimento | O token em si nunca é gravado |
| `projeto_colaboradores` | Quem aceitou um convite de colaboração | Par (projeto, usuário) |
| `avisos` | Mensagens para o usuário (ex.: obra removida pela moderação) | Somem da tela quando lidas |
| `contas_excluidas` | Cópia da conta excluída e dos projetos dela, com vencimento | Expurgada após o prazo dos Termos |
| `login_tentativas` | Por e-mail: falhas seguidas, data da última, `bloqueado_ate` | Conta também e-mail que não existe; a linha some no login certo e no expurgo diário |

## O documento do canvas (`projetos.conteudo`)

```json
{
  "version": 2,
  "elements": [
    { "id": "t1", "type": "screen", "x": 0, "y": 0, "width": 390, "height": 844, "name": "Início" },
    { "id": "b1", "type": "rect", "x": 40, "y": 700, "width": 310, "height": 56, "fill": "#7c5cff" },
    { "id": "x1", "type": "text", "x": 60, "y": 80, "text": "Era uma vez", "fontSize": 32,
      "runs": [ { "start": 0, "end": 3, "fontWeight": 700 } ] }
  ],
  "connections": [
    { "id": "c1", "from": "b1", "to": "t2", "trigger": "click", "transition": "slide-left", "duration": 350 }
  ],
  "startScreen": "t1"
}
```

- Um elemento pertence à tela **cujo retângulo contém o centro dele** — não há campo de parentesco.
- `runs` guarda só os trechos de texto com estilo diferente do elemento.
- Documentos da versão 1 (só `elements`) continuam abrindo sem migração.
- `conteudo_versao` sobe a cada gravação e impede que um colaborador sobrescreva o outro em silêncio (409).

Por que JSONB e não MongoDB, como o RFC previa: ADR-001 em [[Decisões técnicas]].

## Migrations

| Arquivo | O que faz |
|---|---|
| `001_users.sql` | Tabela `users` (base consolidada a partir do banco real) |
| `002_pending_registrations.sql` | Cadastros pendentes |
| `003_projetos.sql` | Projetos + índice parcial dos publicados |
| `004_imagens.sql` | Imagens do canvas |
| `005_termos.sql` | Versão e data do aceite dos Termos |
| `006_interacoes.sql` | Contador de denúncias de projeto |
| `007_foto_perfil.sql` | `public_id` da foto de perfil |
| `008_denuncia_criador_e_contas_excluidas.sql` | Denúncia de criador + tabela de guarda |
| `009_compartilhamento.sql` | Links, colaboradores e versão do conteúdo |
| `010_administracao.sql` | Papel de administrador, avisos, dados de restauração |
| `011_troca_email.sql` | Troca de e-mail com confirmação |
| `012_tentativas_login.sql` | Tentativas de login, para o bloqueio contra força bruta |

Regras do runner (`scripts/migrate.js`):

- aplica em ordem alfabética e registra cada arquivo em `schema_migrations`;
- cada migration e o registro dela vão **numa transação só** — por isso um arquivo não pode ter `BEGIN`/`COMMIT` próprio;
- **nunca edite uma migration já aplicada**: crie a próxima numerada;
- as migrations são **só de ida** e aditivas (`ADD COLUMN ... DEFAULT`), o que permite voltar o código sem voltar o banco.
