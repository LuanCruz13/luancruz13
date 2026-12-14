### Olá, sou o Luan

Desenvolvedor Web Full Stack TypeScript, com experiência em sistemas reais do setor público. Construo projetos de ponta a ponta (modelagem, API, front-end e deploy), com foco em segurança, testes e decisões técnicas documentadas.

- **Atualmente estudando:** testes automatizados e CI com GitHub Actions
- **Fale comigo sobre:** TypeScript, Node.js, PostgreSQL, NestJS, React e Next.js
- **IA no dia a dia:** uso Claude Code, revisando e testando o código que ele gera
- **Contato:** luan.viniciusc@hotmail.com
- **LinkedIn:** [linkedin.com/in/luanvcruz](https://www.linkedin.com/in/luanvcruz)

---

### Stack

![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/-Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![NestJS](https://img.shields.io/badge/-NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![Express](https://img.shields.io/badge/-Express-000000?style=flat-square&logo=express&logoColor=white)
![tRPC](https://img.shields.io/badge/-tRPC-2596BE?style=flat-square&logo=trpc&logoColor=white)
![React](https://img.shields.io/badge/-React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/-Next.js-000000?style=flat-square&logo=next.js&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/-Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Prisma](https://img.shields.io/badge/-Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Vitest](https://img.shields.io/badge/-Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)
![Testing Library](https://img.shields.io/badge/-Testing_Library-E33332?style=flat-square&logo=testinglibrary&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

---

### Experiência

**Empresa Mato-Grossense de Tecnologia da Informação (MTI)** - Desenvolvedor Web Full Stack (Bolsista), 2024-2025

Atuei no desenvolvimento e na manutenção de sistemas do governo de Mato Grosso, em equipe, da especificação ao deploy.

- **SPS (Sistema de Processo Seletivo):** sistema único para padronizar os processos seletivos de contratação de profissionais temporários em todos os órgãos de Mato Grosso. Participei da construção do zero, da entrega do MVP até a produção. Hoje ele é o padrão usado pela MTI e por diversas secretarias e órgãos do estado.
- **Ser Família Pro:** sistema do programa SER Família Habitação, do Governo do Estado, que oferece moradias gratuitas e subsídios para a compra da casa própria a famílias em vulnerabilidade social. Mantive o sistema em produção, com base ativa de usuários, investigando e corrigindo bugs reportados.
- **Back-end:** APIs REST com Node.js, TypeScript e PostgreSQL, com autenticação OAuth 2.0 e JWT.
- **Front-end:** interfaces responsivas com React, Next.js e Material UI, consumindo essas APIs.
- **Processo:** equipe ágil com Scrum e Kanban, versionamento com Git/GitLab.

---

### Projetos em destaque

**[attest.ai - Certificação técnica com entrevista por IA](https://github.com/ProgramadoresSemPatria/attest-ai)**
*Hackathon Base 2026 (Borderless Coding - dezembro de 2026) · equipe de 4 · MVP em 7 dias, do planejamento ao deploy*

O candidato resolve um desafio gerado para ele, defende o próprio código numa entrevista conduzida por IA e recebe um certificado que qualquer recrutador pode verificar.

**Minha parte: o front-end do fluxo do candidato** (Next.js e TypeScript)
- Plano de front-end e protótipo clicável antes do código.
- Telas de desafio (editor de código Monaco), entrevista com IA e relatório, integradas ao backend via tRPC, com layout em abas no celular.
- Regras de integridade da prova: bloqueio de outras abas e de busca, documentação oficial embutida no desafio e telemetria de colagens, saídas da página e tempo, enviada com a submissão.
- Rascunho de cada parte do desafio salvo no navegador.
- **Testes:** procedimentos tRPC e interação das telas (Vitest e Testing Library) para as funcionalidades que implementei, incluindo o envio da telemetria e o painel de documentação.
- 16 pull requests integrados, com CI rodando a cada PR.

**Do time:** API em FastAPI com arquitetura em camadas, execução do código do candidato em sandbox isolada, autenticação e certificado com hash SHA-256, com as decisões registradas em ADRs.

`Next.js` `TypeScript` `tRPC` `Monaco Editor` `Vitest` `Testing Library`

[Ver repositório](https://github.com/ProgramadoresSemPatria/attest-ai) · [Ver demo](https://web-production-23fc5939.up.railway.app/)

---

**[Agendaí - Sistema de Agendamento Multi-tenant](https://github.com/LuanCruz13/agendamento-multitenant)**

Cada organização (salão, consultório) define seus horários e recebe agendamentos por uma página pública, sem nunca acessar dados de outra organização.

- **Isolamento multi-tenant:** a organização vem sempre do token de login, nunca de IDs enviados na requisição, e as alterações no banco são filtradas por organização numa única query.
- **Autenticação:** JWT com refresh token armazenado como hash, recuperação de senha por e-mail e rate limiting contra brute force.
- **Bug real investigado até a causa raiz:** tokens antigos continuavam válidos porque o bcrypt só compara os primeiros 72 bytes da entrada. Troquei por SHA-256.
- **Decisões, trade-offs e limitações conhecidas** documentados no README.

`NestJS` `Prisma` `PostgreSQL` `Next.js` `React Hook Form` `Zod` `JWT` `Docker` `Resend`

[Ver repositório](https://github.com/LuanCruz13/agendamento-multitenant) · [Ver demo](https://agendai-booking.vercel.app) (conta de demonstração no README)

---

**[Meli Tracker - Rastreador de Preços do Mercado Livre](https://github.com/LuanCruz13/mercadoLivre-price-tracker)**

Monorepo (API em Node.js + front-end em Next.js) para cadastrar produtos do Mercado Livre e acompanhar o histórico de preços.

- **OAuth2 entre servidores**, com renovação automática do token do Mercado Livre.
- **Fallback** quando a API oficial bloqueia, com detecção de páginas anti-bot e erros honestos (503) em vez de dados falsos.
- **Degradação controlada:** quando o Mercado Livre endureceu o acesso (nov/2026), testei hipóteses, documentei o diagnóstico e mantive o sistema funcionando dentro da restrição de custo zero.

`Node.js` `TypeScript` `Next.js` `Prisma` `PostgreSQL` `Axios` `Tailwind CSS`

[Ver repositório](https://github.com/LuanCruz13/mercadoLivre-price-tracker) · [Ver demo](https://mercado-livre-price-tracker-web.vercel.app/)
