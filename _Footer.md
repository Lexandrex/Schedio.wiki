# Schedio Drasis

Plataforma web para **criar, prototipar e ler histórias interativas**. Junta a ficção interativa (histórias que se ramificam conforme a escolha de quem lê) com a prototipagem visual no estilo do Figma: o autor desenha telas num mapa, liga uma tela à outra com gatilhos e transições, e publica a história para outras pessoas lerem.

Projeto de Portfólio de Engenharia de Software — Católica SC, linha **Web Apps**.

| | |
|---|---|
| **Aplicação no ar** | https://schedio-drasis.azurewebsites.net |
| **Repositório** | https://github.com/Lexandrex/Schedio |
| **RFC completo** | [README.md](https://github.com/Lexandrex/Schedio/blob/main/README.md) |
| **Versão atual** | [v1.4.31](https://github.com/Lexandrex/Schedio/releases/tag/v1.4.31) |
| **Autor** | Alexadre Sebastian Basso Muller

## O problema

Este projeto surgiu como uma proposta alternativa ao Figma, com o objetivo de oferecer uma plataforma acessível e intuitiva para introduzir novos usuários ao universo da prototipagem e criação de interfaces interativas. Como diferencial, a ferramenta também possibilita a publicação e o compartilhamento de histórias interativas, unindo os conceitos de design, criatividade e narrativa em um único ambiente.

## A solução em uma frase por parte

- **Editor visual** — mapa infinito com telas, formas, textos com formatação por caractere, ícones e imagens.
- **Prototipagem** — ligações entre elementos com gatilhos (clique, passar o mouse, rolagem, tempo) e transições (deslizar, dissolver, Inteligente).
- **Leitura** — a história publicada abre num leitor que respeita as escolhas do leitor; a seta "avançar" só existe quando a tela tem um único caminho.
- **Comunidade** — vitrine, perfil do criador, curtir, salvar, compartilhar e denunciar.
- **Colaboração** — links de visualização e de coedição com prazo de validade.
- **Moderação** — painel de administração para avaliar denúncias.

## Stack

| Camada | Tecnologia |
|---|---|
| Frontend | React 19, Vite 8, React Router 7 |
| Backend | Node.js 22, Express 4 |
| Banco | PostgreSQL 16 (dados relacionais + documento do canvas em JSONB) |
| Arquivos | Cloudinary (capas, imagens, fotos de perfil) |
| E-mail | SMTP via Nodemailer |
| Hospedagem | Azure App Service + Azure Database for PostgreSQL |
| CI/CD | GitHub Actions, com login no Azure por OIDC |
| Testes | `node:test`, Vitest + Testing Library, c8 |

## Mapa da Wiki

| Página | Para quê |
|---|---|
| [[Primeiros passos]] | Rodar o projeto na sua máquina |
| [[Arquitetura]] | Diagramas C4 e o caminho de uma requisição |
| [[Fluxos de negócio]] | Os fluxos completos, passo a passo |
| [[Modelo de dados]] | Tabelas, migrations e o documento do canvas |
| [[API]] | Todas as rotas do backend |
| [[Decisões técnicas]] | Registro das decisões (ADRs) e por quê |
| [[Testes e qualidade]] | Suites, cobertura e como rodar |
| [[CI CD e deploy]] | Pipeline, deploy, rollback e pausa |
| [[Monitoramento]] | Onde ver logs, alertas e o health check |
| [[Segurança e LGPD]] | Autenticação, senhas, dados pessoais e retenção |
| [[Como contribuir]] | Branches, commits, PR e convenções |
