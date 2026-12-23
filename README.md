# Vetta Hub

[Vetta Hub](https://www.vettahub.com.br/) is a small software house from Bahia, Brazil. I founded it and lead a multidisciplinary team of 8, and we work alongside 3 marketing people from Trybe. We design, build and operate the products below ourselves, from backend and mobile to the servers and the deploy.

There is no product source code here. The code is private and belongs to each product's owner; this repository is only the public overview.

## Team

Eleven people in total: 8 at Vetta Hub and 3 in marketing at Trybe.

| Area | Roles |
|---|---|
| Leadership | 1 CEO and CTO |
| Engineering | 1 Tech Lead, 2 mid-level developers, 1 infrastructure engineer, 1 QA |
| Design | 1 designer (UX/UI and front-end) |
| Administration | 1 administrative assistant (finance) |
| Trybe (marketing, shared team) | 1 copywriter, 1 filmmaker, 1 traffic manager |

## Products and numbers

I read these numbers from each product's admin panel on December 22, 2026. Darkgram and Darktube are the exception: those numbers we report ourselves.

| Product | What it is | Who it is for | Users | Stage |
|---|---|---|---|---|
| Modo Caverna app | Subscription mobile app for the Modo Caverna self-development program | Members of the program | 32,000+ registered, 6,400+ active subscribers, about 2,000 active in the last 30 days | On the market, in production (iOS and Android) |
| Afilia Dark | Affiliate hub with lessons, a product showcase and materials | Digital-product affiliates | 107 active affiliates | On the market, in production |
| DarkSystem | Content-operations platform for a creator team | Admins, managers and creators | 12 internal users running 12 social profiles with about 2.5M combined followers | In production (runs our own operation) |
| Darkgram | Instagram content, education and growth platform | Instagram creators and marketers | 4,000+ users | On the market, in production |
| Darktube | Automated posting agent for YouTube (Shorts and posts) | YouTube channel owners | About 20 internal users | Development and validation |

## The products

### Modo Caverna app

Modo Caverna is a self-development program built on courses, community, challenges and habit gamification, with a mascot called "Capitão Caverna". This is its mobile app.

There's no sign-up inside the app. The account is created when someone buys the program. From there, members follow courses and lessons in video and audio, join challenges, track habits and take part in the community. The app has push notifications and in-app subscriptions on iOS, and it speaks Portuguese, English and Spanish.

It has 32,000+ registered users, 6,400+ active subscribers and about 2,000 people active in the last 30 days. It's on the market and in production on iOS and Android, now on version 6.x.

Under the hood:

- Mobile: Flutter/Dart for iOS and Android, Riverpod and go_router, Firebase push notifications, in-app purchase, crash reporting, audio, video and camera features, CI on Codemagic. It replaced our earlier Expo / React Native app under the same store listings, with a new visual identity.
- API: Fastify 5 and TypeScript with Zod validation, PostgreSQL with Prisma (60+ models), Redis and BullMQ job queues, scheduled jobs, object storage on Cloudflare R2, transactional email, WhatsApp messaging, push, App Store server integration and AI features. It has 27+ business modules, documented with OpenAPI.
- Admin panel: Next.js with Radix/shadcn, a rich text editor and dashboards for users and engagement.
- All of it runs in Docker containers on Coolify, a self-hosted PaaS.

### Afilia Dark

A hub for affiliates who promote the digital products we work with. They log in with single sign-on from the DarkCreator tools and find lessons and content, a showcase of products open for affiliation, sales materials, the community group, the next live session, support and their plan (Basic or Premium). Admins edit all of it on screen and follow metrics, sales, affiliates and orders. Sales events come in through webhooks.

107 affiliates are active today. It's on the market and in production.

The API is Hono (Node.js) and the frontend is React with Vite and Tailwind. Data sits in SQLite on a persistent volume, and it all runs in Docker on Coolify with Cloudflare in front.

### DarkSystem

DarkSystem runs the content operation of our own creator team on Instagram, YouTube and TikTok. Twelve internal users (admins, managers and creators) use it to handle 12 social profiles with about 2.5M followers combined. It's in production.

Each creator gets a posting schedule. Posts are planned in a calendar similar to Meta Business Suite, go through approval and then publish on their own at the scheduled time. Metrics such as reach, views, interactions and bio clicks come from the platforms' official APIs: every hour while a post is fresh, less often as it ages.

Creators earn points and show up in a ranking. Notifications arrive in the app or as web push, since it installs as a PWA. On top of that there are dashboards for KPIs and sales per channel, modules for links, tools, affiliations, orders and training, and an AI assistant.

Stack: Express and TypeScript, PostgreSQL, scheduled jobs, WebSockets and web push, browser automation, programmatic video rendering, AI integration and image processing, deployed as Docker containers on Coolify.

### Darkgram

An Instagram content, education and growth platform for creators and marketers, with 4,000+ users. It's on the market and has three parts: the user platform, an admin panel and a backend.

Members take courses with progress tracking, comments and reactions. The community has a forum with posts, hashtags, polls and follows, plus seasons, missions and prizes, moderation and trends. Live sessions come with recordings and reminders, and a marketplace handles freelance listings, professional profiles and reviews.

Then there are the smaller pieces: partner benefits, affiliate products and materials, profile and carousel tools, AI chats for strategy and onboarding, and Instagram quiz funnels. Support runs through an AI-assisted inbox and a knowledge base. Plans, subscriptions, trials and access rights sync from the checkout platforms through webhooks.

How it's built:

- Backend: Fastify 5 and TypeScript, PostgreSQL 17 with Prisma, Redis 7, BullMQ queues and scheduled jobs.
- Auth: self-hosted, with signed JWTs, refresh-token rotation, role-based permissions and server-side sessions.
- Infrastructure: object storage and CDN on Cloudflare R2, transactional email, OpenTelemetry tracing, OpenAPI docs and realtime updates over SSE and WebSocket. Video plays from our self-hosted HLS platform.
- Frontends: Next.js with React Query and shadcn, for both the user platform and the admin panel.

### Darktube

A YouTube agent that plans and publishes Shorts and posts automatically, so channel owners keep a steady rhythm without uploading by hand. It's in development and validation, tested by about 20 people from our internal team. The plan is to validate it first and sell it after. I'm keeping the stack private during validation.

### Vexio

Our own video platform, built to compete with VSL players such as VTurb. It hosts, plays and delivers videos for sales pages (VSL), courses and funnels, for digital-product businesses, course creators and marketers who sell with video.

Videos go up through a resumable upload. A media worker turns each one into adaptive HLS in several qualities, with loudness normalization (useful for VSLs and courses), and an edge layer serves it through an embeddable player or a plain HLS link. Teams work in organizations with members, roles and API keys, and get a webhook when a video is ready. Copy protection (signed playback, encryption, viewer sessions) and deeper analytics are next on the roadmap.

It's a TypeScript monorepo (Turborepo, pnpm) with a Fastify API, a tus upload service, an FFmpeg media worker, an OpenResty edge, web panel and player packages, PostgreSQL with Prisma, Redis-compatible queues, S3-compatible object storage and self-hosted observability (Prometheus, Grafana, Loki). Docker in development and in production. Still in development, built in phases.

### A Quebra da Matrix

A members area for the A Quebra da Matrix program, with courses, live broadcasts, a forum, a job marketplace and a benefits club. Members follow courses and lessons, watch lives and recordings, join a community with seasons, missions and prizes, apply to marketplace listings, sign up for mentorship programs and use partner benefits.

The admin side covers content, community moderation, AI-assisted support, plans and subscriptions synced by checkout webhooks, and a sales CRM. It shares Darkgram's foundation: Fastify 5 and TypeScript, PostgreSQL 17 with Prisma, Redis and BullMQ, self-hosted auth with signed JWTs and role-based permissions, Cloudflare R2 storage, and a Next.js member platform and admin panel.

### Central Caverna

The web platform of Modo Caverna, where members organize their routine. Goals, tasks with a pomodoro flow, rituals and reminders, notes, a calendar that syncs with Google Calendar, meals, workouts, personal finances, a knowledge library, courses, the Cave Challenge, the community and a refer-a-friend program all live in one place.

Fastify and TypeScript API with PostgreSQL and Prisma, Redis for cache and sessions, object storage, a Next.js member platform and admin dashboard, Docker.

### DarkCreator.IA extension

A Chrome extension that makes comics and short animated stories ("novelinhas") in 2D or 3D, one scene at a time, for social profiles.

You tell the story or paste a script. The extension splits it into scenes, generates each one with your own characters and, if you want, turns it into a short video. An approval queue lets you pick the best option per scene, and the built-in video and comic editors handle cuts, speed, transitions, automatic subtitles and branding. It works through the AI tools you're already signed in to in Chrome.

It's for content creators whose DarkCreator.IA plan includes the extension. Chrome Manifest V3, plain JavaScript, local storage in the browser, synced with the DarkCreator.IA account.

### Quiz funnels

Interactive quizzes for Modo Caverna and Darkgram that qualify visitors and send them to the right offer. There's also a visual quiz builder for them, with pages, media, music per page, free positioning and layers.

Next.js, React and TypeScript with Tailwind, typed API clients generated from OpenAPI, end-to-end tests with Playwright, Docker.

### Espelho Mágico

An internal screen-sharing room. You open the site and you're in, with no login and no room to set up. Anyone inside can share their screen in good quality and with low delay, browser to browser over WebRTC.

It's based on the open-source Screego (GPL-3.0), changed to a single room without login, a Portuguese interface and our own look. Go server, React interface, TURN relay, Docker. Our team uses it.

### Internal tools

We also build tools for our sales team, such as a sales hub and lead management. They handle business data, so they stay out of this overview.

## Open-source and personal projects

These are my public repositories on [@umdevbaiano](https://github.com/umdevbaiano):

| Project | What it does | Stack |
|---|---|---|
| [auto-stack-monitor](https://github.com/umdevbaiano/auto-stack-monitor) | Zabbix 7, Grafana and Telegram alerts in one command, with a setup wizard and configuration through the Zabbix API | Docker Compose, Zabbix, Grafana, Python, Bash |
| [project-maia](https://github.com/umdevbaiano/project-maia) | AI workspace for law firms: chat grounded in the firm's documents, cases, deadlines and document generation | FastAPI, React, MongoDB, ChromaDB, Gemini |
| [homelab-network](https://github.com/umdevbaiano/homelab-network) | MikroTik core for a home lab: load balancing over four WAN links and isolated VLANs | RouterOS v7 |
| [ASP-Software](https://github.com/umdevbaiano/ASP-Software) | Maia, a personal AI agent that acts on the PC, Google Calendar, web search and local notes through function calling | Python, FastAPI, Next.js, Gemini |
| [culto-app](https://github.com/umdevbaiano/culto-app) | Church service management with WhatsApp automation: member sign-up by QR code, scheduled messages, attendance history and statistics | Python, Docker |
| [SGC](https://github.com/umdevbaiano/SGC) | Pathfinder club management: members, finances and records, with a Django REST API and a Flutter app | Django, Flutter |
| [vetta-hub](https://github.com/umdevbaiano/vetta-hub) | The Vetta Hub corporate website | Next.js, Node.js, PostgreSQL |

## Screenshots

All data in the system screenshots is masked or blurred: names, e-mails, handles, values, numbers, avatars and anything that could identify a person. Only the interface is shown.

| | |
|---|---|
| ![Website developed by Vetta for a traffic client (Ela Arch Design)](images/ela-hero.png) | ![DarkSystem profiles page with masked data](images/darksystem-perfis.png) |
| **Ela Arch Design**: website developed by Vetta for a traffic client (Ela Arch Design). *Site desenvolvido pela Vetta para uma cliente de tráfego (Ela Arch Design).* | **DarkSystem**: social profiles managed by the team (data masked). |
| ![Afilia Dark product showcase with masked values](images/afiliadark-produtos.png) | ![Modo Caverna admin users dashboard with masked numbers](images/modocaverna-usuarios.png) |
| **Afilia Dark**: product showcase for affiliates (prices and commissions masked). | **Modo Caverna**: admin dashboard for app users and subscriptions (numbers masked). |

## Traffic management (Vetta Hub / Sideral ADS)

This is my paid traffic work for clients at Vetta Hub / Sideral ADS. So far it adds up to R$ 320k invested in ads and more than R$ 1M in revenue, across 6 clients in direct response, food delivery and architecture.

One of those clients is Ela Arch Design, the studio of architect Emmelyn Lopes. On top of the traffic work, Vetta also built her website, [elaarquitetura.com.br](https://elaarquitetura.com.br/).

## Trybe (in validation)

Trybe is Vetta Hub's digital marketing vertical, and it's still being validated. It covers content capture, editing, traffic management and boosting results, with a team of 3: a copywriter, a filmmaker and a traffic manager. It grew out of the traffic work at Vetta Hub / Sideral ADS, but the clients and results above are not Trybe's.

## Resumo em português

A [Vetta Hub](https://www.vettahub.com.br/) é uma software house baiana com um ecossistema próprio de desenvolvimento. Eu fundei a empresa e lidero uma equipe multidisciplinar de 8 pessoas, e trabalhamos junto com mais 3 pessoas de marketing da Trybe.

Somos 11 no total. Na liderança estou eu, como CEO e CTO. A engenharia tem 1 Tech Lead, 2 devs plenos, 1 pessoa de infraestrutura e 1 de QA. Temos 1 designer de UX/UI e front-end e 1 assistente administrativo no financeiro. Na Trybe, que é um time compartilhado, ficam 1 copywriter, 1 filmmaker e 1 gestor de tráfego.

O que construímos e operamos de ponta a ponta:

- O **App Modo Caverna** é o app por assinatura do programa Modo Caverna, com cursos, comunidade, desafios e gamificação de hábitos. A conta nasce na compra, e o app tem push, assinatura na loja e três idiomas. São mais de 32 mil usuários cadastrados, mais de 6,4 mil assinantes ativos e cerca de 2 mil ativos nos últimos 30 dias. Flutter no mobile, API em Fastify + TypeScript com PostgreSQL, Redis e filas, admin em Next.js, tudo em Docker no Coolify. Já está no mercado, em produção.
- No **Afilia Dark**, os afiliados entram com login único pelo DarkCreator e encontram aulas, vitrine de produtos, materiais, canais e os planos Basic e Premium. O admin edita tudo pela tela. Hoje são 107 afiliados ativos. Hono + React, SQLite, Docker, Coolify e Cloudflare. No mercado e em produção.
- O **DarkSystem** roda a operação de conteúdo do nosso próprio time de criadores: cronograma, aprovação e publicação automática, métricas pelas APIs oficiais, pontos e ranking, notificações e painéis de vendas por canal. São 12 usuários internos cuidando de 12 perfis sociais, com cerca de 2,5 milhões de seguidores somados. Express + TypeScript, PostgreSQL, Docker e Coolify, em produção.
- O **Darkgram** é uma plataforma de conteúdo, educação e crescimento no Instagram. Tem cursos, comunidade com temporadas e missões, lives, marketplace de freelas, benefícios, ferramentas de perfil e carrossel, chats com IA e suporte. Mais de 4 mil usuários. Fastify + TypeScript, PostgreSQL, Redis, filas e Next.js, com vídeo na nossa plataforma HLS. No mercado e em produção.
- O **Darktube** é um agente que posta Shorts e posts no YouTube sozinho. Está em desenvolvimento e validação, em teste com cerca de 20 usuários da equipe interna. A ideia é validar primeiro e vender depois.
- O **Vexio** é a nossa plataforma de vídeo self-hosted, feita para concorrer com a VTurb. Hospeda, toca e entrega vídeos de VSL, cursos e funis, com upload retomável, HLS adaptativo, player embutível, organizações e API keys. Proteção contra cópia e analytics estão no roadmap. Monorepo TypeScript (Fastify, worker FFmpeg, edge OpenResty, PostgreSQL, filas, storage S3). Em desenvolvimento, por fases.
- **A Quebra da Matrix** é uma área de membros com cursos, lives, fórum, mercado de trabalho, programas de mentoria e clube de benefícios. Usa a mesma base do Darkgram.
- A **Central Caverna** é a plataforma web do Modo Caverna para organizar a rotina: metas, tarefas com pomodoro, rituais, anotações, agenda com Google Agenda, refeições, treinos, finanças pessoais, cursos, Desafio Caverna e comunidade. API Fastify + TypeScript, PostgreSQL e Next.js.
- A **extensão DarkCreator.IA** cria quadrinhos e novelinhas 2D ou 3D no Chrome, cena por cena, com fila de aprovação e editores de vídeo e de quadrinho. É para assinantes da DarkCreator.IA cujo plano inclui a extensão.
- Os **funis de quiz** do Modo Caverna e do Darkgram vêm com um construtor visual de quiz. Next.js + TypeScript, testes com Playwright.
- O **Espelho Mágico** é a nossa sala interna de compartilhamento de tela, sem login, via WebRTC, feita a partir do Screego (GPL-3.0).
- Também fazemos **ferramentas internas** para o time comercial, como central de vendas e gestão de leads. Elas lidam com dados do negócio, então ficam fora desta vitrine.

Meus projetos pessoais e open source estão na tabela acima: auto-stack-monitor, project-maia, homelab-network, ASP-Software (Maia), culto-app, SGC e o site vetta-hub.

A **Trybe** é a vertical de marketing digital da Vetta Hub, ainda em validação: captação de conteúdo, edição, gestão de tráfego e impulsionamento de resultados. Ela nasce da experiência de gestão de tráfego da Vetta Hub / Sideral ADS.

### Gestão de tráfego (Vetta Hub / Sideral ADS)

É o meu trabalho de gestão de tráfego pago para clientes na Vetta Hub / Sideral ADS. Até aqui foram R$ 320 mil investidos em anúncios e mais de R$ 1 milhão em faturamento, em 6 clientes de direct response, delivery e arquitetura.

Uma dessas clientes é a Ela Arch Design, escritório da arquiteta Emmelyn Lopes. Além do tráfego, a Vetta também fez o site dela, [elaarquitetura.com.br](https://elaarquitetura.com.br/).

As capturas de tela acima têm todos os dados mascarados. Os números foram lidos nos painéis administrativos em 22/12/2026, menos os do Darkgram e do Darktube, que nós mesmos informamos.

## License

The text of this overview is under the [MIT License](LICENSE).