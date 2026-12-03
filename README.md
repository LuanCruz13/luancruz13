### Olá, sou o Luan 👋

Desenvolvedor Web Full Stack TypeScript, com experiência em sistemas reais do setor público. Construo projetos de ponta a ponta (modelagem, API, front-end e deploy), com foco em segurança e decisões técnicas documentadas.

- 🔭 Atualmente: **testes automatizados** (Jest + Supertest) e **CI** com GitHub Actions
- 💬 Fale comigo sobre **TypeScript, Node.js, NestJS, React e Next.js**
- 🤖 Uso **Claude Code** no dia a dia, revisando e testando o código que ele gera
- 📫 Contato: luan.viniciusc@hotmail.com
- 🔗 [LinkedIn](https://www.linkedin.com/in/luanvcruz)

---

### 🛠️ Stack

![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/-Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![NestJS](https://img.shields.io/badge/-NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![Express](https://img.shields.io/badge/-Express-000000?style=flat-square&logo=express&logoColor=white)
![React](https://img.shields.io/badge/-React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/-Next.js-000000?style=flat-square&logo=next.js&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/-Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Prisma](https://img.shields.io/badge/-Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/-MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

---

### 🚀 Projetos em destaque

**[Agendaí — Sistema de Agendamento Multi-tenant](https://github.com/LuanCruz13/agendamento-multitenant)**

Cada organização (salão, consultório) define seus horários e recebe agendamentos por uma página pública, sem nunca acessar dados de outra organização.

- **Isolamento multi-tenant:** a organização vem sempre do token de login, nunca de IDs enviados na requisição, e as alterações no banco são filtradas por organização numa única query
- **Autenticação:** JWT com refresh token armazenado como hash, recuperação de senha por e-mail e rate limiting contra força bruta
- **Bug real investigado até a causa raiz:** tokens antigos continuavam válidos porque o bcrypt só compara os primeiros 72 bytes da entrada. Troquei por SHA-256
- **Decisões, trade-offs e limitações conhecidas** documentados no README

`NestJS` `Prisma` `PostgreSQL` `Next.js` `React Hook Form` `Zod` `JWT` `Docker` `Resend`

🔗 [Ver repositório](https://github.com/LuanCruz13/agendamento-multitenant) &nbsp;|&nbsp; 🌐 [Ver demo](https://agendai-booking.vercel.app) (conta de demonstração no README)

---

**[Meli Tracker — Rastreador de Preços do Mercado Livre](https://github.com/LuanCruz13/mercadoLivre-price-tracker)**

Monorepo (API em Node.js + front-end em Next.js) para cadastrar produtos do Mercado Livre e acompanhar o histórico de preços.

- **OAuth2 entre servidores**, com renovação automática do token do Mercado Livre
- **Fallback** quando a API oficial bloqueia, com detecção de páginas anti-bot e erros honestos (503) em vez de dados falsos
- **Degradação controlada:** quando o Mercado Livre endureceu o acesso (nov/2026), testei hipóteses, documentei o diagnóstico e mantive o sistema funcionando dentro da restrição de custo zero

`Node.js` `TypeScript` `Next.js` `Prisma` `PostgreSQL` `Axios` `Tailwind CSS`

🔗 [Ver repositório](https://github.com/LuanCruz13/mercadoLivre-price-tracker) &nbsp;|&nbsp; 🌐 [Ver demo](https://mercado-livre-price-tracker-web.vercel.app/)

---

### 💼 Experiência

**Empresa Mato-Grossense de Tecnologia da Informação (MTI)** — Desenvolvedor Web Full Stack (Bolsista), 2024–2025
Desenvolvimento e manutenção de APIs REST (Node.js, TypeScript) com autenticação OAuth 2.0 e JWT, e de interfaces responsivas (React, Next.js) para sistemas governamentais, como o SPS, adotado por múltiplos órgãos públicos do estado, e o Ser Família Pro, sistema social em produção com usuários ativos.
