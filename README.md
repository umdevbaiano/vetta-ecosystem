# Vetta Hub ecosystem

[Vetta Hub](https://www.vettahub.com.br/) is a small software house from Bahia, Brazil: **a team of 3 developers plus the founder, Samuel Miranda**, with its own development ecosystem. We design, build and operate the products below end to end, from backend and mobile to infrastructure and deployment.

This repository is a public overview. It holds **no product source code**: the code is private and belongs to the products' owners.

## Products at a glance

Numbers were read from each product's own admin panel on **December 22, 2026**, except Darkgram and Darktube, which were provided by Samuel Miranda.

| Product | What it is | Who it is for | Users | Stage |
|---|---|---|---|---|
| **Modo Caverna app** | Subscription mobile app for the Modo Caverna self-development program | Members of the program | **32,000+ registered**, **6,400+ active subscribers**, about 2,000 active in the last 30 days | In production (iOS and Android) |
| **Afilia Dark** | Affiliate hub with lessons, a product showcase and materials | Digital-product affiliates | **107 active affiliates** | In production |
| **DarkSystem** | Content-operations platform for a creator team | Admins, managers and creators | **12 internal users** running **12 social profiles** with about **2.5M combined followers** | In production (internal) |
| **Darkgram** | Instagram content, education and growth platform | Instagram creators and marketers | **4,000+ users** | In production |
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

**Stage.** In production on iOS and Android (version 6.x).

### Afilia Dark

**What it is.** A hub for affiliates who promote digital products from the ecosystem.

**How it works.** Affiliates log in with single sign-on from the DarkCreator tools. Inside they find lessons and content, a showcase of products open for affiliation, sales materials, channels (community group, next live session, support) and their plan (Basic or Premium). Admins edit all of this on screen and manage metrics, sales, affiliates and orders. Sales events arrive through webhooks.

**Who it is for.** Digital-product affiliates.

**Users.** 107 active affiliates.

**Stack and infrastructure (high level).** Hono (Node.js) API, React + Vite + Tailwind frontend, SQLite on a persistent volume, Docker, Coolify, Cloudflare in front.

**Stage.** In production.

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

**Stage.** In production (internal use).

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

**Stage.** In production.

### Darktube

**What it is.** An automated posting agent for YouTube (Shorts and posts).

**How it works.** The agent plans and publishes content to YouTube channels automatically, so channel owners keep a steady posting rhythm without manual uploads.

**Who it is for.** YouTube channel owners.

**Users.** About 20 internal users (source: Samuel Miranda).

**Stack and infrastructure.** Kept private during validation.

**Stage.** In development and validation, tested by our internal team. The goal is to validate it first and then sell it.

## Shared building blocks

A self-hosted video platform (upload, adaptive HLS, embeddable player and dashboard), Docker-based deployments on Coolify, and Cloudflare for DNS and edge protection.

```mermaid
flowchart LR
    V[Vetta Hub team] --> MC[Modo Caverna app]
    V --> AD[Afilia Dark]
    V --> DS[DarkSystem]
    V --> DG[Darkgram]
    V --> DT[Darktube]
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
| ![Ela Arch Design website hero](images/ela-hero.png) | ![DarkSystem profiles page with masked data](images/darksystem-perfis.png) |
| **Ela Arch Design**: hero of the public website we built. | **DarkSystem**: social profiles managed by the team (data masked). |
| ![DarkSystem metrics dashboard with masked numbers](images/darksystem-metricas.png) | ![Afilia Dark product showcase with masked values](images/afiliadark-produtos.png) |
| **DarkSystem**: metrics dashboard (numbers and names masked). | **Afilia Dark**: product showcase for affiliates (prices and commissions masked). |
| ![Modo Caverna admin users dashboard with masked numbers](images/modocaverna-usuarios.png) | |
| **Modo Caverna**: admin dashboard for app users and subscriptions (numbers masked). | |

## Trybe (in validation)

Trybe is a digital marketing vertical we are validating: content capture, editing, traffic management and results boosting.

## Client work

- **Ela Arch Design** (architect Emmelyn Lopes): we built [elaarquitetura.com.br](https://elaarquitetura.com.br/) for this traffic-management client.
- Traffic management results across our clients: **R$ 320k invested in ads**, **more than R$ 1M in revenue**, **ROAS 11**.

## Resumo em português

A [Vetta Hub](https://www.vettahub.com.br/) é uma software house baiana com **3 desenvolvedores mais o fundador, Samuel Miranda**, e um ecossistema próprio de desenvolvimento. Construímos e operamos de ponta a ponta:

- **App Modo Caverna**: app mobile por assinatura do programa Modo Caverna (cursos, comunidade, desafios e gamificação de hábitos). A conta nasce na compra; o app tem push, assinatura na loja e três idiomas. **32 mil+ usuários cadastrados**, **6,4 mil+ assinantes ativos**, cerca de 2 mil ativos nos últimos 30 dias. Flutter no mobile, API em Fastify + TypeScript com PostgreSQL, Redis e filas, admin em Next.js, tudo em Docker no Coolify. Em produção.
- **Afilia Dark**: hub de afiliados com login único pelo DarkCreator, aulas, vitrine de produtos, materiais, canais e planos Basic e Premium, tudo editável pelo admin. **107 afiliados ativos**. Hono + React, SQLite, Docker, Coolify, Cloudflare. Em produção.
- **DarkSystem**: plataforma de operação de conteúdo de um time de criadores: cronograma, aprovação e publicação automática, métricas pelas APIs oficiais, pontos e ranking, notificações e painéis de vendas por canal. **12 usuários internos**, **12 perfis sociais** com cerca de **2,5 milhões de seguidores** somados. Express + TypeScript, PostgreSQL, Docker, Coolify. Em produção (uso interno).
- **Darkgram**: plataforma de conteúdo, educação e crescimento no Instagram: cursos, comunidade com temporadas e missões, lives, marketplace de freelas, benefícios, ferramentas de perfil e carrossel, chats com IA e suporte. **Mais de 4 mil usuários** (fonte: Samuel). Fastify + TypeScript, PostgreSQL, Redis, filas, Next.js, vídeo em plataforma HLS própria. Em produção.
- **Darktube**: agente de postagens automáticas no YouTube (Shorts e posts). Em **fase de desenvolvimento e validação**, em teste com a equipe interna, com cerca de **20 usuários internos**; a meta é validar para depois comercializar (fonte: Samuel).
- **Trybe**: vertical de marketing digital em validação (captação de conteúdo, edição, gestão de tráfego e potencialização de resultados).
- **Clientes**: site [elaarquitetura.com.br](https://elaarquitetura.com.br/) para a Ela Arch Design (Emmelyn Lopes). Em gestão de tráfego: **R$ 320 mil investidos**, **mais de R$ 1 milhão em faturamento**, **ROAS 11**.

As capturas de tela acima têm todos os dados mascarados. Números lidos nos painéis administrativos em 22/12/2026; Darkgram e Darktube informados pelo Samuel.

## License

The text of this overview is under the [MIT License](LICENSE).