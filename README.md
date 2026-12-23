# Vetta Hub ecosystem

[Vetta Hub](https://www.vettahub.com.br/) is a small software house from Bahia, Brazil: **a multidisciplinary team of 8 people led by the founder, Samuel Miranda, plus 3 marketing people from Trybe**, with its own development ecosystem. We design, build and operate the products below end to end, from backend and mobile to infrastructure and deployment.

This repository is a public overview. It holds **no product source code**: the code is private and belongs to the products' owners.

## Team

A multidisciplinary team of 8 people at Vetta Hub, plus 3 marketing people at Trybe: 11 in total.

| Area | Roles |
|---|---|
| Leadership | 1 CEO and CTO |
| Engineering | 1 Tech Lead, 2 mid-level developers, 1 infrastructure engineer, 1 QA |
| Design | 1 designer (UX/UI and front-end) |
| Administration | 1 administrative assistant (finance) |
| Trybe (marketing, shared team) | 1 copywriter, 1 filmmaker, 1 traffic manager |

## Products at a glance

Numbers were read from each product's own admin panel on **December 22, 2026**, except Darkgram and Darktube, which were provided by Samuel Miranda.

| Product | What it is | Who it is for | Users | Stage |
|---|---|---|---|---|
| **Modo Caverna app** | Subscription mobile app for the Modo Caverna self-development program | Members of the program | **32,000+ registered**, **6,400+ active subscribers**, about 2,000 active in the last 30 days | Commercialized, in production (iOS and Android) |
| **Afilia Dark** | Affiliate hub with lessons, a product showcase and materials | Digital-product affiliates | **107 active affiliates** | Commercialized, in production |
| **DarkSystem** | Content-operations platform for a creator team | Admins, managers and creators | **12 internal users** running **12 social profiles** with about **2.5M combined followers** | In production (runs our own operation) |
| **Darkgram** | Instagram content, education and growth platform | Instagram creators and marketers | **4,000+ users** | Commercialized, in production |
| **Darktube** | Automated posting agent for YouTube (Shorts and posts) | YouTube channel owners | About **20 internal users** | Development and validation |

## The products in detail

### Modo Caverna app

**What it is.** The mobile app of Modo Caverna, a self-development program that combines courses, community, challenges and habit gamification, guided by the mascot "Capitão Caverna".

**How it works.** The account is created when someone buys the program, so there is no sign-up inside the app. Members follow courses and lessons (video and audio), join challenges, track habits and take part in the community. The app sends push notifications and supports in-app subscriptions on iOS. It is available in Portuguese, English and Spanish.

**Who it is for.** Members of the Modo Caverna program.

**Users.** 32,000+ registered users, 6,400+ active subscribers and about 2,000 users active in the last 30 days.

**Stack and infrastructure (high level).**
- Mobile: Flutter/Dart for iOS and Android, Riverpod and go_router, Firebase push notifications, in-app purchase, crash reporting, audio, video and camera features, CI with Codemagic. It replaced the earlier Expo / React Native app under the same store listings, with a new visual identity.
- API: Fastify 5 + TypeScript with Zod validation, PostgreSQL with Prisma (60+ models), Redis and BullMQ job queues, scheduled jobs, object storage on Cloudflare R2, transactional email, WhatsApp messaging, push, App Store server integration and AI features. 27+ business modules, documented with OpenAPI.
- Admin panel: Next.js with Radix/shadcn, a rich text editor and dashboards for users and engagement.
- Everything runs in Docker containers on a self-hosted PaaS (Coolify).

**Stage.** Commercialized and in production on iOS and Android (version 6.x).

### Afilia Dark

**What it is.** A hub for affiliates who promote digital products from the ecosystem.

**How it works.** Affiliates log in with single sign-on from the DarkCreator tools. Inside they find lessons and content, a showcase of products open for affiliation, sales materials, channels (community group, next live session, support) and their plan (Basic or Premium). Admins edit all of this on screen and manage metrics, sales, affiliates and orders. Sales events arrive through webhooks.

**Who it is for.** Digital-product affiliates.

**Users.** 107 active affiliates.

**Stack and infrastructure (high level).** Hono (Node.js) API, React + Vite + Tailwind frontend, SQLite on a persistent volume, Docker, Coolify, Cloudflare in front.

**Stage.** Commercialized and in production.

### DarkSystem

**What it is.** A platform that runs the content operation of a creator team across many social profiles (Instagram, YouTube and TikTok).

**How it works.**
- Creators get a posting schedule. Posts are planned in a Meta Business Suite style calendar, go through an approval flow and are then published automatically at the scheduled time.
- Metrics (reach, views, interactions, bio clicks and more) are collected from the platforms' official APIs: hourly for fresh posts, then less often as posts age.
- Creators earn points and appear in a ranking. Notifications arrive in the app and as web push (the app installs as a PWA).
- Dashboards show KPIs and sales per channel. There are also modules for links, tools, affiliations, orders and training, and an AI assistant.

**Who it is for.** A creator team: admins, managers and creators.

**Users.** 12 internal users running 12 social profiles with about 2.5M combined followers.

**Stack and infrastructure (high level).** Express + TypeScript, PostgreSQL, scheduled jobs, WebSockets and web push, browser automation, programmatic video rendering, AI integration, image processing. Docker containers deployed on Coolify.

**Stage.** In production, running the content operation of our own creator team.

### Darkgram

**What it is.** An Instagram content, education and growth platform, made of a user platform, an admin panel and a backend.

**How it works.**
- Members take courses and lessons with progress tracking, comments and reactions.
- A community area has a forum with posts, hashtags, polls and follows, plus seasons, missions and prizes, moderation and trends.
- Live sessions come with recordings and reminders. A marketplace handles freelance listings, professional profiles and reviews.
- Other areas: partner benefits, affiliate products and materials, profile and carousel tools, AI chats for strategy and onboarding, and Instagram quiz funnels.
- Support is an inbox assisted by AI and a knowledge base. Plans, subscriptions, trials and access rights are synced from the checkout platforms through webhooks.

**Who it is for.** Instagram creators and marketers.

**Users.** 4,000+ users (source: Samuel Miranda).

**Stack and infrastructure (high level).**
- Backend: Fastify 5 + TypeScript, PostgreSQL 17 with Prisma, Redis 7, BullMQ queues and scheduled jobs.
- Auth: self-hosted with signed JWTs, refresh-token rotation, role-based permissions and server-side sessions.
- Infrastructure: object storage and CDN on Cloudflare R2, transactional email, OpenTelemetry tracing, OpenAPI docs, realtime updates (SSE/WebSocket). Video runs on our self-hosted HLS platform.
- Frontends: Next.js with React Query and shadcn for both the user platform and the admin panel.

**Stage.** Commercialized and in production.

### Darktube

**What it is.** An automated posting agent for YouTube (Shorts and posts).

**How it works.** The agent plans and publishes content to YouTube channels automatically, so channel owners keep a steady posting rhythm without manual uploads.

**Who it is for.** YouTube channel owners.

**Users.** About 20 internal users (source: Samuel Miranda).

**Stack and infrastructure.** Kept private during validation.

**Stage.** In development and validation, tested by our internal team. The goal is to validate it first and then sell it.

### Vexio

**What it is.** A self-hosted video platform built to compete with VSL video players such as VTurb: hosting, playback and delivery of videos for sales pages (VSL), courses and funnels.

**How it works.** A video is uploaded through a resumable upload, a media worker processes it into adaptive HLS in several qualities (with loudness normalization, which helps VSLs and courses), and an edge layer delivers it with an embeddable player or a plain HLS link. Teams work in organizations with members, roles and API keys, and receive webhooks when a video is ready. The roadmap adds copy protection (signed playback, encryption, viewer sessions) and deeper analytics.

**Who it is for.** Digital-product businesses, course creators and marketers who sell with video.

**Stack and infrastructure (high level).** TypeScript monorepo (Turborepo, pnpm): Fastify API, tus upload service, FFmpeg media worker, OpenResty edge, web panel and player packages, PostgreSQL with Prisma, Redis-compatible queues, S3-compatible object storage, self-hosted observability (Prometheus, Grafana, Loki). Docker in development and production.

**Stage.** In development, built in phases.

### A Quebra da Matrix

**What it is.** A members area with courses, live broadcasts, a forum, a job marketplace and a benefits club.

**How it works.** Members follow courses and lessons, watch lives and recordings, take part in a community with seasons, missions and prizes, apply to listings in the marketplace, join mentorship programs and use partner benefits. The admin side covers content, community moderation, support with AI, plans and subscriptions synced by checkout webhooks, and a commercial CRM.

**Who it is for.** Members of the A Quebra da Matrix program.

**Stack and infrastructure (high level).** Same foundation as Darkgram: Fastify 5 + TypeScript, PostgreSQL 17 with Prisma, Redis and BullMQ, self-hosted auth with signed JWTs and role-based permissions, Cloudflare R2 storage, Next.js member platform and admin panel.

### Central Caverna

**What it is.** The web platform of the Modo Caverna program, where members organize their routine.

**How it works.** In one place, members use goals, tasks with a productivity flow (pomodoro), rituals and reminders, notes, a calendar with Google Calendar sync, meals, workouts, personal finances, a knowledge library, courses, the Cave Challenge, a community and a refer-a-friend program.

**Who it is for.** Members of the Modo Caverna program.

**Stack and infrastructure (high level).** Fastify + TypeScript API with PostgreSQL and Prisma, Redis cache and sessions, object storage, Next.js member platform and admin dashboard, Docker.

### DarkCreator.IA extension

**What it is.** A Chrome extension that creates comics and short animated stories ("novelinhas") in 2D or 3D, scene by scene, for social profiles.

**How it works.** The user tells the story (or pastes a script), the extension splits it into scenes, generates each scene with the user's own characters and, if wanted, turns it into a short video. An approval queue lets the user pick the best option per scene, and built-in video and comic editors handle cuts, speed, transitions, automatic subtitles and branding. It drives the AI tools the user is already signed in to in Chrome.

**Who it is for.** Content creators with a DarkCreator.IA plan that includes the extension.

**Stack and infrastructure (high level).** Chrome Manifest V3 extension in plain JavaScript, local storage in the browser, sync with the DarkCreator.IA account.

### Quiz funnels

**What they are.** Interactive quiz funnels for Modo Caverna and Darkgram that qualify visitors and lead them to the right offer, plus a visual quiz builder (pages, media, music per page, free positioning and layers).

**Stack and infrastructure (high level).** Next.js + React + TypeScript with Tailwind, typed API clients generated from OpenAPI, end-to-end tests with Playwright, Docker.

### Espelho Mágico

**What it is.** An internal screen-sharing room: open the site and you are in, no login and no room setup. Anyone in the room can share their screen with good quality and low delay (WebRTC, browser to browser).

**Stack and infrastructure (high level).** Based on the open-source Screego (GPL-3.0) with a single room, no login, a Portuguese interface and a new visual identity. Go server, React interface, TURN relay, Docker.

**Stage.** In use by our team.

### Internal tools

We also build internal tools for the commercial team of the ecosystem (sales hub and lead management). They handle business data, so we keep them out of this overview.

## Open-source and personal projects

Public repositories by Samuel Miranda ([@umdevbaiano](https://github.com/umdevbaiano)):

| Project | What it does | Stack |
|---|---|---|
| [auto-stack-monitor](https://github.com/umdevbaiano/auto-stack-monitor) | Zabbix 7 + Grafana + Telegram alerts in one command, with a setup wizard and API-driven configuration | Docker Compose, Zabbix, Grafana, Python, Bash |
| [project-maia](https://github.com/umdevbaiano/project-maia) | AI workspace for law firms: chat grounded in the firm's documents, cases, deadlines and document generation | FastAPI, React, MongoDB, ChromaDB, Gemini |
| [homelab-network](https://github.com/umdevbaiano/homelab-network) | MikroTik core for a home lab: load balancing over four WAN links and isolated VLANs | RouterOS v7 |
| [ASP-Software](https://github.com/umdevbaiano/ASP-Software) | Maia, a personal AI agent that acts on the PC, Google Calendar, web search and local files through function calling | Python, Gemini |
| [culto-app](https://github.com/umdevbaiano/culto-app) | Church service management with WhatsApp automation: member sign-up by QR code, scheduled messages, attendance history and statistics | Python, Docker |
| [SGC](https://github.com/umdevbaiano/SGC) | Club management system (members and finances) with a REST backend and a native Flutter frontend | Dart, Flutter |
| [SistemaContabil](https://github.com/umdevbaiano/SistemaContabil) | Console calculator for Brazilian business taxes: MEI, Simples Nacional, Lucro Presumido and Lucro Real | Java |
| [vetta-hub](https://github.com/umdevbaiano/vetta-hub) | The Vetta Hub corporate website | Next.js, Node.js, PostgreSQL |

## Shared building blocks

A self-hosted video platform (upload, adaptive HLS, embeddable player and dashboard), Docker-based deployments on Coolify, and Cloudflare for DNS and edge protection.

```mermaid
flowchart LR
    V[Vetta Hub team] --> MC[Modo Caverna app]
    V --> AD[Afilia Dark]
    V --> DS[DarkSystem]
    V --> DG[Darkgram]
    V --> DT[Darktube]
    V --> VE[Vexio]
    V --> QM[A Quebra da Matrix]
    V --> CC[Central Caverna]
    V --> T[Trybe]
    AD -- SSO --> DC[DarkCreator tools]
    DG --> VX[Self-hosted video platform]
    MC & AD & DS --> C[Coolify + Docker]
    C --> CF[Cloudflare]
```

## Screenshots

All data in the system screenshots is masked or blurred: names, e-mails, handles, values, numbers, avatars and anything that could identify a person. Only the interface is shown.

| | |
|---|---|
| ![Website developed by Vetta for a traffic client (Ela Arch Design)](images/ela-hero.png) | ![DarkSystem profiles page with masked data](images/darksystem-perfis.png) |
| **Ela Arch Design**: website developed by Vetta for a traffic client (Ela Arch Design). *Site desenvolvido pela Vetta para uma cliente de tráfego (Ela Arch Design).* | **DarkSystem**: social profiles managed by the team (data masked). |
| ![Afilia Dark product showcase with masked values](images/afiliadark-produtos.png) | ![Modo Caverna admin users dashboard with masked numbers](images/modocaverna-usuarios.png) |
| **Afilia Dark**: product showcase for affiliates (prices and commissions masked). | **Modo Caverna**: admin dashboard for app users and subscriptions (numbers masked). |

## Traffic management (Vetta Hub / Sideral ADS)

**What it is.** Samuel's paid traffic management work for clients at Vetta Hub / Sideral ADS.

**Results.** **R$ 320k invested in ads** and **more than R$ 1M in revenue**, across 6 clients in direct response, food delivery and architecture.

**Traffic client: Ela Arch Design.** Architect Emmelyn Lopes's studio is a Vetta Hub / Sideral ADS traffic client. As an extra, Vetta also developed her website, [elaarquitetura.com.br](https://elaarquitetura.com.br/).

## Trybe (in validation)

Vetta Hub's digital marketing vertical, now in validation: content capture, editing, traffic management and results boosting, with a team of 3 (copywriter, filmmaker and traffic manager). It grows out of the traffic management experience at Vetta Hub / Sideral ADS; the clients and results above are not Trybe's.

## Resumo em português

A [Vetta Hub](https://www.vettahub.com.br/) é uma software house baiana com **uma equipe multidisciplinar de 8 pessoas liderada pelo fundador, Samuel Miranda, mais 3 pessoas de marketing na Trybe**, e um ecossistema próprio de desenvolvimento.

**Equipe** (11 pessoas):
- Liderança: 1 CEO e CTO.
- Engenharia: 1 Tech Lead, 2 Devs Pleno, 1 infraestrutura, 1 QA.
- Design: 1 Designer (UX/UI e front-end).
- Administrativo: 1 assistente administrativo (financeiro).
- Trybe (marketing, time compartilhado): 1 copywriter, 1 filmmaker, 1 gestor de tráfego.

Construímos e operamos de ponta a ponta:

- **App Modo Caverna**: app mobile por assinatura do programa Modo Caverna (cursos, comunidade, desafios e gamificação de hábitos). A conta nasce na compra; o app tem push, assinatura na loja e três idiomas. **32 mil+ usuários cadastrados**, **6,4 mil+ assinantes ativos**, cerca de 2 mil ativos nos últimos 30 dias. Flutter no mobile, API em Fastify + TypeScript com PostgreSQL, Redis e filas, admin em Next.js, tudo em Docker no Coolify. Comercializado e em produção.
- **Afilia Dark**: hub de afiliados com login único pelo DarkCreator, aulas, vitrine de produtos, materiais, canais e planos Basic e Premium, tudo editável pelo admin. **107 afiliados ativos**. Hono + React, SQLite, Docker, Coolify, Cloudflare. Comercializado e em produção.
- **DarkSystem**: plataforma de operação de conteúdo de um time de criadores: cronograma, aprovação e publicação automática, métricas pelas APIs oficiais, pontos e ranking, notificações e painéis de vendas por canal. **12 usuários internos**, **12 perfis sociais** com cerca de **2,5 milhões de seguidores** somados. Express + TypeScript, PostgreSQL, Docker, Coolify. Em produção, na operação do nosso próprio time.
- **Darkgram**: plataforma de conteúdo, educação e crescimento no Instagram: cursos, comunidade com temporadas e missões, lives, marketplace de freelas, benefícios, ferramentas de perfil e carrossel, chats com IA e suporte. **Mais de 4 mil usuários** (fonte: Samuel). Fastify + TypeScript, PostgreSQL, Redis, filas, Next.js, vídeo em plataforma HLS própria. Comercializado e em produção.
- **Darktube**: agente de postagens automáticas no YouTube (Shorts e posts). Em **fase de desenvolvimento e validação**, em teste com a equipe interna, com cerca de **20 usuários internos**; a meta é validar para depois comercializar (fonte: Samuel).
- **Vexio**: plataforma de vídeo self-hosted para concorrer com a VTurb: hospedagem, player e entrega de vídeos para VSL, cursos e funis, com upload retomável, HLS adaptativo, player embutível, organizações e API keys. Proteção contra cópia e analytics no roadmap. Monorepo TypeScript (Fastify, worker FFmpeg, edge OpenResty, PostgreSQL, filas, storage S3). Em desenvolvimento, por fases.
- **A Quebra da Matrix**: área de membros com cursos, lives, fórum, mercado de trabalho, programas de mentoria e clube de benefícios. Mesma base do Darkgram (Fastify + TypeScript, PostgreSQL, Redis, Next.js).
- **Central Caverna**: plataforma web do Modo Caverna para organizar a rotina: metas, tarefas com pomodoro, rituais, anotações, agenda com Google Agenda, refeições, treinos, finanças pessoais, cursos, Desafio Caverna e comunidade. API Fastify + TypeScript, PostgreSQL, Next.js.
- **Extensão DarkCreator.IA**: extensão do Chrome que cria quadrinhos e novelinhas 2D ou 3D cena por cena, com fila de aprovação e editores de vídeo e de quadrinho. Para assinantes da DarkCreator.IA com plano que inclui a extensão.
- **Funis de quiz**: quizzes interativos do Modo Caverna e do Darkgram, mais um construtor visual de quiz. Next.js + TypeScript, testes com Playwright.
- **Espelho Mágico**: sala interna de compartilhamento de tela, sem login, via WebRTC, feita a partir do Screego (GPL-3.0). Em uso pelo time.
- **Ferramentas internas**: central comercial e gestão de leads do time de vendas; por lidarem com dados do negócio, ficam fora desta vitrine.
- **Projetos pessoais e open source** do Samuel: auto-stack-monitor, project-maia, homelab-network, ASP-Software (Maia), culto-app, SGC, SistemaContabil e o site vetta-hub (tabela acima).
- **Trybe**: vertical de marketing digital em validação (captação de conteúdo, edição, gestão de tráfego e impulsionamento de resultados), que nasce da experiência de gestão de tráfego da Vetta Hub / Sideral ADS.

### Gestão de tráfego (Vetta Hub / Sideral ADS)

**O que é.** Trabalho de gestão de tráfego pago do Samuel para clientes na Vetta Hub / Sideral ADS.

**Resultados.** **R$ 320 mil investidos** em anúncios e **mais de R$ 1 milhão em faturamento**, em 6 clientes de direct response, delivery e arquitetura.

**Cliente de tráfego: Ela Arch Design.** O escritório da arquiteta Emmelyn Lopes é cliente de tráfego da Vetta Hub / Sideral ADS. Como extra, a Vetta também desenvolveu o site dela, [elaarquitetura.com.br](https://elaarquitetura.com.br/).

As capturas de tela acima têm todos os dados mascarados. Números lidos nos painéis administrativos em 22/12/2026; Darkgram e Darktube informados pelo Samuel.

## License

The text of this overview is under the [MIT License](LICENSE).