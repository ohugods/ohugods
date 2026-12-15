<div align="center">

<img src="./assets/banner.svg" width="100%" alt="Hugo Dalmasio — Software Engineer · CEO @ Dalmasio · open to opportunities" />

<br />

**Software engineer building AI-powered products, offline-first apps and the systems that keep real operations running.**

<sub>CEO & founder of [Dalmasio](https://dalmasio.dev) · Anthropic Academy certified (Claude Code, MCP) · Brazil · BRT (UTC−3) · remote-first</sub>

<br /><br />

[![Site](https://img.shields.io/badge/dalmasio.dev-0f2a21?style=for-the-badge&logo=googlechrome&logoColor=5eead4&labelColor=0f2a21)](https://dalmasio.dev)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-hugods-0f2a21?style=for-the-badge&logo=linkedin&logoColor=5eead4&labelColor=0f2a21)](https://www.linkedin.com/in/hugods/)
[![Email](https://img.shields.io/badge/hugo.devbr@gmail.com-0f2a21?style=for-the-badge&logo=gmail&logoColor=5eead4&labelColor=0f2a21)](mailto:hugo.devbr@gmail.com)

</div>

<br />

<img src="./assets/section-about.svg" width="100%" alt="About" />

I’m a full-stack / mobile engineer who bridges **software engineering, product thinking, automation and business context**, shipping systems that are fast, reliable and intentional in the UI.

A growing part of my work is **AI engineering**: products built on top of LLMs (**Claude API**, agents, tool use, **MCP servers**) and **AI-assisted development** to ship faster without lowering the bar.

I care about **offline-first mobile**, **internal dashboards**, **integrations**, **PDF workflows**, **auth/storage/data on Supabase**, and **interfaces that stay calm under real operational pressure**.

<details>
<summary><strong>Em português</strong></summary>

<br />

Engenheiro de Software e CEO da **Dalmasio**, focado em **aplicações mobile, web, IA aplicada, automações e sistemas operacionais com impacto real**. Construo produtos sob medida, ferramentas internas e fluxos que sobrevivem ao mundo físico, especialmente **operação de campo**, **sincronização** e **ganho de produtividade**.

</details>

<br />

<img src="./assets/section-work.svg" width="100%" alt="Flagship work" />

<sub>Source code for these is private (client work or commercial products). Each case study covers the problem, who uses it, what changed, the architecture and the technical decisions.</sub>

<p align="center">
  <a href="https://github.com/ohugods/spotflow-case"><img src="./assets/case-spotflow.svg" width="49%" alt="SpotFlow case study" /></a>
  <a href="https://github.com/ohugods/salve-case"><img src="./assets/case-salve.svg" width="49%" alt="Salve case study" /></a>
  <a href="https://github.com/ohugods/vitoria-ambiental-case"><img src="./assets/case-vitoria.svg" width="49%" alt="Vitória Ambiental case study" /></a>
  <a href="https://github.com/ohugods/agroflow-case"><img src="./assets/case-agroflow.svg" width="49%" alt="AgroFlow case study" /></a>
</p>

<details>
<summary><strong>More detail on each project</strong></summary>

<br />

| | |
|:---|:---|
| **[SpotFlow](https://spotflow.site)** | Dalmasio’s first **SaaS**, live in production. Shopee affiliate **offer discovery** with recurring niche routines, **trackable links**, approval flow and automated publishing to **WhatsApp** groups/channels (Telegram as second channel). **Node + Prisma + PostgreSQL**, scheduled workers, **Stripe / Mercado Pago** billing, 2FA, contract and e2e tests, plus an in-house **read-only MCP server** so AI agents can work with operational data without exposing customer data. |
| **Salve** | **Roadside assistance platform**: two **React Native / Expo** apps (drivers and tow/repair providers) in a shared monorepo, with guided triage, nearby quotes, in-app payment, tracking and reviews. **Supabase Edge Functions** (OTP, routing, push, ops alerts) and **Mercado Pago** (charges, boleto, wallet, refunds). |
| **VAPP** · Vitória Ambiental | Mobile operations for field teams: **offline-first**, resilient sync to **Supabase**, **PDF generation**, **digital signatures**, built for drivers and operators when connectivity is unreliable. |
| **VADM** · Vitória Ambiental | Internal **web dashboard**: operational visibility, **RDO management**, monitoring and admin UX. |
| **IEMA panel** · Vitória Ambiental | Automated validation of waste transport manifests (MTR) against a government API, with batching, **1 h cache**, controlled parallelism and rate-limit queueing. From **2–4 h** to **10–20 min**, with ~**95% fewer API calls**. |
| **VARC** · Vitória Ambiental | Report pipeline: **PDF ingestion**, editing, **live preview**, generation and client portal delivery. Reports that took **50+ minutes** now take **under 5**. |
| **AgroFlow** | **Local-first** farm management desktop app: no login, no cloud, no monthly fee. Fields drawn on **interactive maps** with cost per hectare and yield, tasks, crops, finance and stock. **Tauri 2 + React + SQLite** (first version on Electron), offline license check. |

</details>

<br />

<img src="./assets/section-oss.svg" width="100%" alt="Open source" />

<p align="center">
  <a href="https://github.com/ohugods/mcp-readonly-postgres"><img src="./assets/case-mcp.svg" width="49%" alt="mcp-readonly-postgres" /></a>
</p>

A clean, generic rewrite of the read-only MCP server pattern I use in SpotFlow: AI agents query PostgreSQL through an allowlist, with parameterized SQL, masked personal data, `READ ONLY` transactions and timeouts. Tested, MIT licensed.

<br />

<img src="./assets/section-stack.svg" width="100%" alt="Operating stack" />

<p align="center">
  <img src="https://skillicons.dev/icons?i=ts,react,nodejs,vite,tailwind,electron,supabase,postgres,prisma,vercel,cloudflare,github&perline=12" alt="TypeScript, React, Node.js, Vite, Tailwind, Electron, Supabase, PostgreSQL, Prisma, Vercel, Cloudflare, GitHub" />
</p>

| | |
|:---|:---|
| **Core** | `TypeScript` · `React Native` / `Expo` · `React` · `Node.js` · `Vite` |
| **Data & platform** | `Supabase` · `PostgreSQL` · `Prisma` · `REST APIs` · `Auth` · `Storage` |
| **AI engineering** | `Claude API` · `Model Context Protocol (MCP)` · `LLM agents & tool use` · `Claude Code` |
| **UI & desktop** | `Tailwind CSS` · `Electron` |
| **Craft** | `Offline-first` · `Sync strategies` · `PDF generation` · `AI-assisted development` |

<br />

<img src="./assets/section-dalmasio.svg" width="100%" alt="Dalmasio" />

**[Dalmasio](https://dalmasio.dev)** is the studio I founded and run as CEO: **custom software, automation and AI** for small and mid-sized businesses, and the home of products like **SpotFlow** and **Salve**. · [Site](https://dalmasio.dev) · [LinkedIn](https://www.linkedin.com/company/dalmasio/)

<br />

<img src="./assets/section-certs.svg" width="100%" alt="Certifications" />

| Anthropic Academy | |
|:---|:---|
| Claude 101 | [verify](https://academy.claude.com/verify/c6c3e6ecf5031dc17704f3292c8af24b) |
| Claude Code 101 | [verify](https://academy.claude.com/verify/5229680976d13a52de1c8dc3124e2d94) |
| Claude Code in Action | [verify](https://academy.claude.com/verify/c95a94ee48efca4172cbdbe6896a783a) |
| Introduction to Model Context Protocol | [verify](https://academy.claude.com/verify/48027342ba964fb28ae1b617e41eac7d) |
| Model Context Protocol: Advanced Topics | [verify](https://academy.claude.com/verify/e4335408e484086f393612f79cd95ec4) |

<sub>Also: GitHub Career Essentials, AWS Cloud Architecture (LinkedIn), Oracle for Devs (Rocketseat), freeCodeCamp JS Algorithms & Responsive Web Design.</sub>

<br />

<img src="./assets/section-activity.svg" width="100%" alt="Activity" />

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ohugods/ohugods/output/snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ohugods/ohugods/output/snake.svg" />
    <img alt="Contribution graph being eaten by a snake" src="https://raw.githubusercontent.com/ohugods/ohugods/output/snake.svg" width="100%" />
  </picture>
</p>

<p align="center">
  <img height="150" src="https://github-readme-streak-stats.demolab.com/?user=ohugods&hide_border=true&background=0f2a21&ring=2dd4bf&fire=5eead4&currStreakNum=ecfdf8&sideNums=ecfdf8&currStreakLabel=5eead4&sideLabels=a7c4bb&dates=5b7a70&stroke=1f4a3c" alt="GitHub streak" />
</p>

<sub>Most of my work lives in private repositories, so it shows up as contributions rather than public code.</sub>

<br />

<div align="center">

**Open to remote engineering roles** (especially AI and product-focused teams), **freelance / PJ** and **B2B partnerships**.

[hugo.devbr@gmail.com](mailto:hugo.devbr@gmail.com) · studio: [dalmasio.dev@gmail.com](mailto:dalmasio.dev@gmail.com) · [linkedin.com/in/hugods](https://www.linkedin.com/in/hugods/)

<br />

<sub>Software, systems and interfaces, built with purpose, precision and a bit of music.</sub>

</div>
