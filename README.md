# Vetta Hub ecosystem

[Vetta Hub](https://www.vettahub.com.br/) is a small software house from Bahia, Brazil: **a team of 3 developers plus the founder, Samuel Miranda**, with its own development ecosystem. We design, build and operate the products below end to end, from backend and mobile to infrastructure and deployment.

This repository is a public overview. It holds **no product source code**: the code is private and belongs to the products' owners.

## Products we build and run

User numbers were read from each product's own admin panel on **December 22, 2026**. Where we could not verify a number, the table says so instead of guessing.

| Product | What it is | Who it is for | Users (verified Dec 22, 2026) | Stack and infrastructure (high level) |
|---|---|---|---|---|
| **Modo Caverna app** | Subscription mobile app for the Modo Caverna self-development program | Members of the program | **32,000+ registered users**, **6,400+ active subscribers**, about 2,000 active in the last 30 days | Flutter (migrated from Expo / React Native), TypeScript API and admin panel, containers on a self-hosted PaaS (Coolify) |
| **Afilia Dark** | Affiliate platform with Basic and Premium plans and single sign-on into the DarkCreator tools | Digital-product affiliates | **107 active affiliates** | TypeScript, Docker, SQLite on a persistent volume, Coolify, Cloudflare in front |
| **DarkSystem** | Internal content-operations platform: posting schedules, metrics, rankings, sales per channel and notifications | A creator team (admins, managers and creators) | **12 internal users** running **12 social profiles** (Instagram, YouTube and TikTok) with about **2.5M combined followers** | TypeScript web app, containers on Coolify |
| **Darkgram** | Instagram content and growth platform, with a user platform, an admin panel and a backend | Instagram creators and marketers | No verified count yet | Next.js and TypeScript, PostgreSQL, video on our self-hosted HLS platform with object storage |
| **Darktube** | Automated posting agent for YouTube (Shorts and posts) | YouTube channel owners | No verified count yet | Not documented here yet |

Shared building blocks: a self-hosted video platform (upload, adaptive HLS, embeddable player and dashboard), Docker-based deployments on Coolify, and Cloudflare for DNS and edge protection.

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

## Trybe (in validation)

Trybe is a digital marketing vertical we are validating: content capture, editing, traffic management and results boosting.

## Client work

- **Ela Arch Design** (architect Emmelyn Lopes): we built [elaarquitetura.com.br](https://elaarquitetura.com.br/) for this traffic-management client.
- Traffic management results across our clients: **R$ 320k invested in ads**, **more than R$ 1M in revenue**, **ROAS 11**.

## Resumo em português

A [Vetta Hub](https://www.vettahub.com.br/) é uma software house baiana com **3 desenvolvedores mais o fundador, Samuel Miranda**, e um ecossistema próprio de desenvolvimento. Construímos e operamos de ponta a ponta:

- **App Modo Caverna**: app mobile por assinatura do programa Modo Caverna. **32 mil+ usuários cadastrados**, **6,4 mil+ assinantes ativos**, cerca de 2 mil ativos nos últimos 30 dias. Flutter, API e admin em TypeScript, Coolify.
- **Afilia Dark**: plataforma de afiliados de produtos digitais (planos Basic e Premium, SSO com o DarkCreator). **107 afiliados ativos**. TypeScript, Docker, SQLite, Coolify, Cloudflare.
- **DarkSystem**: plataforma interna de operação de conteúdo de um time de criadores. **12 usuários internos**, **12 perfis sociais** com cerca de **2,5 milhões de seguidores** somados. TypeScript, Coolify.
- **Darkgram**: plataforma de conteúdo e crescimento no Instagram. Número de usuários ainda não verificado. Next.js, PostgreSQL, vídeo em plataforma HLS própria.
- **Darktube**: agente de postagens automáticas no YouTube (Shorts e posts). Número de usuários ainda não verificado.
- **Trybe**: vertical de marketing digital em validação (captação de conteúdo, edição, gestão de tráfego e potencialização de resultados).
- **Clientes**: site [elaarquitetura.com.br](https://elaarquitetura.com.br/) para a Ela Arch Design (Emmelyn Lopes). Em gestão de tráfego: **R$ 320 mil investidos**, **mais de R$ 1 milhão em faturamento**, **ROAS 11**.

Números lidos nos painéis administrativos de cada produto em 22/12/2026.

## License

The text of this overview is under the [MIT License](LICENSE).