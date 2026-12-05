<div align="center">

<!-- ═══════════════════════ HEADER ═══════════════════════ -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:203A43,100:00D4FF&height=230&section=header&text=Aiyush%20Kumar&fontSize=64&fontColor=ffffff&fontAlignY=36&animation=fadeIn&desc=Backend%20Software%20Engineer%20%E2%80%A2%20AI%20%2F%20LLM%20Systems&descAlignY=58&descSize=18"/>

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3500&pause=900&color=00D4FF&center=true&vCenter=true&width=720&height=50&lines=Building+LLM+features+that+stay+up+when+providers+don't;Redis+Lua+credit-guard+metering+~50K+daily+users;Socket.IO+across+7%2B+nodes+%40+2%2C000%2B+msgs%2Fsec;NestJS+%C2%B7+TypeScript+%C2%B7+Redis+%C2%B7+BullMQ+%C2%B7+GCP;Open-source+author+%C2%B7+5.0%E2%98%85+Chrome+extension" alt="Typing intro"/>
</a>

<p>
  <a href="https://aiyushkumar.framer.website/"><img src="https://img.shields.io/badge/Portfolio-00D4FF?style=flat-square&logo=framer&logoColor=black" alt="Portfolio"/></a>
  <a href="https://linkedin.com/in/aiyushkumar"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:aiyushkanojia@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://www.npmjs.com/~aiyush007"><img src="https://img.shields.io/badge/npm-aiyush007-CB3837?style=flat-square&logo=npm&logoColor=white" alt="npm"/></a>
  <img src="https://komarev.com/ghpvc/?username=AiyushKumar07&color=00D4FF&style=flat-square&label=Profile+Views" alt="Profile views"/>
</p>

<sub>
  <a href="#-about-me">About</a> •
  <a href="#-impact-at-a-glance">Impact</a> •
  <a href="#-experience">Experience</a> •
  <a href="#-system-design-snapshots">System Design</a> •
  <a href="#-featured-open-source">Open Source</a> •
  <a href="#-tech-stack">Stack</a> •
  <a href="#-github-stats">Stats</a> •
  <a href="#-lets-connect">Connect</a>
</sub>

</div>

---

## 🧑‍💻 About Me

<img align="right" width="320" src="https://raw.githubusercontent.com/abhisheknaiidu/abhisheknaiidu/master/code.gif" alt="Coding animation"/>

```ts
const aiyush = {
  role: "Software Engineer – Backend @ Redrob by McKinley Rice",
  based: "Delhi, India 🇮🇳",
  experience: "~3 years shipping AI products, through a Series-A",
  buildsWith: ["TypeScript", "NestJS", "Redis", "MongoDB", "PostgreSQL"],
  obsessedWith: ["LLM reliability", "concurrency correctness", "p90 latency"],
  rightNow: "Moving inter-service event streaming to Kafka",
  sharpening: ["Advanced system design", "DSA"],
  education: "B.Tech CSE · MSIT (GGSIPU) · CGPA 9.28 / 10",
  funFact: "I optimize everything, from query plans to coffee brewing ☕",
};
```

I build LLM features end to end: prompts, retrieval and model selection at the top, and the atomic Redis Lua layer that meters every model call underneath.

<br clear="right"/>

---

## 📈 Impact at a Glance

<div align="center">

|                🧠 LLM metering                 |                  ⚡ Real-time                  |           🚀 Query speed           |                🛠️ Pipeline health                |
| :--------------------------------------------: | :--------------------------------------------: | :--------------------------------: | :----------------------------------------------: |
| **8 AI features**<br/>metered for **~50K DAU** | **2,000+ msgs/sec**<br/>at **~100 ms** latency | **p90: 2,700 → 729 ms**<br/>(−73%) | **Stuck jobs: ~50% → <10%**<br/>via a custom DLQ |

</div>

---

## 💼 Experience

<details>
<summary><b>🏢 Redrob by McKinley Rice</b> · Backend Engineer · <i>Jan 2024 – Present</i> · <sub>click to expand</sub></summary>
<br/>

- 🤖 **LLM features with multi-provider failover:** RAG, guardrails and per-feature model selection, with a circuit breaker across **Gemini, OpenAI and Claude** so features stay up when a provider fails.
- 🪙 **Credit-guard service:** atomic **Redis Lua** reservations meter 8 AI features for **~50K DAU** with no double-spend under concurrency.
- 📡 **Real-time layer:** horizontally scaled Socket.IO on a custom Redis adapter across **7+ nodes**, sustaining **2,000+ msgs/sec** at ~100 ms.
- 🚀 **Performance:** cut stuck enrichment jobs from **~50% to under 10%** with a custom dead-letter queue, and p90 latency from **2,700 ms to 729 ms** with a data-layer migration.

</details>

---

## 🏗️ System Design Snapshots

> Diagrams of systems I've built, simplified. Click to expand; GitHub renders them live.

<details>
<summary><b>🪙 LLM request path: credit guard → RAG → multi-provider failover</b></summary>
<br/>

```mermaid
flowchart LR
    U(["Users ~50K DAU"]) --> API["NestJS Chat Service"]
    API --> CG{{"Credit Guard<br/>atomic Redis Lua reserve"}}
    CG -- "insufficient credits" --> R["Rejected before any model call"]
    CG -- "reserved" --> P["Prompt + RAG + Guardrails"]
    P --> CB{"Circuit Breaker"}
    CB --> G["Gemini"]
    CB -. "failover" .-> O["OpenAI"]
    CB -. "failover" .-> C["Claude"]
    G & O & C --> S["Settle / refund credits"]
    S --> L[("Langfuse traces")]
```

</details>

<details>
<summary><b>📡 Tiered result delivery across microservices</b></summary>
<br/>

```mermaid
flowchart LR
    SVC["NestJS Microservice"] --> WS{"WebSocket<br/>Socket.IO on Redis adapter, 7+ nodes"}
    WS -- "delivered + acked" --> OK(["Consumer"])
    WS -- "channel down" --> GR{"gRPC"}
    GR -- "delivered" --> OK
    GR -- "channel down" --> WH["Webhook"]
    WH --> OK
```

</details>

<details>
<summary><b>🔁 Enrichment pipeline with dead-letter recovery</b></summary>
<br/>

```mermaid
flowchart LR
    REQ["Bulk request"] --> IDEM{"Request-hash<br/>idempotency, 10 min"}
    IDEM -- "duplicate" --> DROP["Ignored"]
    IDEM -- "new" --> Q1["BullMQ stage"] --> DEDUP{"Pre-call dedup"}
    DEDUP -- "seen" --> CACHE["Reuse result"]
    DEDUP -- "new" --> EXT["Paid 3rd-party API"]
    EXT -- "success" --> DONE(["Stored per workspace"])
    EXT -- "retries exhausted" --> DLQ[("Dead-letter queue")]
    DLQ -- "recover" --> Q1
```

</details>

---

## 🌟 Featured Open Source

<div align="center">

<a href="https://github.com/AiyushKumar07/secure-capsule"><img src="https://github-readme-stats-sigma-five.vercel.app/api/pin/?username=AiyushKumar07&repo=secure-capsule&theme=tokyonight&hide_border=true" alt="secure-capsule"/></a>
<a href="https://github.com/AiyushKumar07/ai-pr-extension"><img src="https://github-readme-stats-sigma-five.vercel.app/api/pin/?username=AiyushKumar07&repo=ai-pr-extension&theme=tokyonight&hide_border=true" alt="PR-Scribe-AI"/></a>

</div>

| Project                   | What it does                                                                                                                                                                                             | Links                                                                                                                                                             |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 🤖 **PR-Scribe-AI**       | Chrome extension that writes PR titles and descriptions from code diffs using OpenAI and Gemini. **Local-only by design:** diffs and API keys never leave the browser. **5.0★** on the Chrome Web Store. | [Store](https://chromewebstore.google.com/detail/github-pr-scribe-ai/ajnplipmiafledgelgdajdfepjamafml) · [Code](https://github.com/AiyushKumar07/ai-pr-extension) |
| 🔐 **secure-capsule**     | **AES-256-GCM** and **RSA-2048+** encryption with field-level encryption and Express middleware that protects API responses.                                                                             | [npm](https://www.npmjs.com/~aiyush007) · [Code](https://github.com/AiyushKumar07/secure-capsule)                                                                 |
| 🛡️ **secure-auth-helper** | Lightweight auth utility: entropy-based password validation, secure random password generation and pattern analysis.                                                                                     | [npm](https://www.npmjs.com/~aiyush007)                                                                                                                           |

---

## 🧰 Tech Stack

<div align="center">

<a href="#-tech-stack"><img src="https://skillicons.dev/icons?i=ts,js,python,java,cpp,nodejs,nestjs,express&perline=8&theme=dark" alt="Languages and backend"/></a><br/>
<a href="#-tech-stack"><img src="https://skillicons.dev/icons?i=mongodb,postgres,mysql,redis,elasticsearch,prisma,kafka,docker&perline=8&theme=dark" alt="Data and infra"/></a><br/>
<a href="#-tech-stack"><img src="https://skillicons.dev/icons?i=gcp,aws,githubactions,jest,postman,git,linux,vscode&perline=8&theme=dark" alt="Cloud and tooling"/></a>

</div>

<details>
<summary><b>🔍 Show the full toolbox</b></summary>
<br/>

**🧠 AI / LLM**<br/>
![Claude](https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=anthropic&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge)
![RAG](https://img.shields.io/badge/RAG_&_Embeddings-0F172A?style=for-the-badge)
![Guardrails](https://img.shields.io/badge/Guardrails-334155?style=for-the-badge)
![Langfuse](https://img.shields.io/badge/Langfuse-111827?style=for-the-badge)
![Document AI](https://img.shields.io/badge/GCP_Document_AI-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)

**⚙️ Backend & APIs**<br/>
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-244C5A?style=for-the-badge)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=for-the-badge&logo=socketdotio&logoColor=white)
![REST](https://img.shields.io/badge/REST_&_Webhooks-005571?style=for-the-badge)

**🗄️ Data & ORMs**<br/>
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Redis](<https://img.shields.io/badge/Redis_(Lua,_Pub/Sub)-DC382D?style=for-the-badge&logo=redis&logoColor=white>)
![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=for-the-badge&logo=elasticsearch&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![Mongoose](https://img.shields.io/badge/Mongoose-880000?style=for-the-badge&logo=mongoose&logoColor=white)
![TypeORM](https://img.shields.io/badge/TypeORM-FE0803?style=for-the-badge&logo=typeorm&logoColor=white)

**📬 Messaging**<br/>
![BullMQ](https://img.shields.io/badge/BullMQ-DD2C00?style=for-the-badge&logo=redis&logoColor=white)
![Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
![AWS SQS](https://img.shields.io/badge/AWS_SQS-FF4F8B?style=for-the-badge&logo=amazonsqs&logoColor=white)
![DLQ](https://img.shields.io/badge/Dead--Letter_Queues-374151?style=for-the-badge)

**☁️ Cloud, DevOps & Observability**<br/>
![GCP](https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![AWS](<https://img.shields.io/badge/AWS_(EC2,_S3,_SQS)-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white>)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-000000?style=for-the-badge&logo=opentelemetry&logoColor=white)
![SonarQube](https://img.shields.io/badge/SonarQube-4E9BCD?style=for-the-badge&logo=sonarqube&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-C21325?style=for-the-badge&logo=jest&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black)

**🔐 Payments & Security**<br/>
![Stripe](https://img.shields.io/badge/Stripe-635BFF?style=for-the-badge&logo=stripe&logoColor=white)
![SendGrid](https://img.shields.io/badge/SendGrid-1A82E2?style=for-the-badge)
![OAuth2](https://img.shields.io/badge/OAuth2-EB5424?style=for-the-badge&logo=auth0&logoColor=white)
![JWT](https://img.shields.io/badge/JWT_/_Passport_/_JOSE-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![Encryption](https://img.shields.io/badge/AES--256--GCM_&_RSA-0F766E?style=for-the-badge)

</details>

---

## 📊 GitHub Stats

<div align="center">

<img height="170" src="https://github-readme-stats-sigma-five.vercel.app/api?username=AiyushKumar07&show_icons=true&theme=tokyonight&include_all_commits=true&count_private=true&hide_border=true&rank_icon=github" alt="GitHub stats"/>
<img height="170" src="https://github-readme-stats-sigma-five.vercel.app/api/top-langs/?username=AiyushKumar07&layout=compact&theme=tokyonight&hide_border=true&langs_count=8" alt="Top languages"/>

<a href="https://git.io/streak-stats"><img src="https://streak-stats.demolab.com?user=AiyushKumar07&theme=tokyonight&hide_border=true&ring=00D4FF&fire=FF6B35&currStreakLabel=00D4FF" alt="GitHub streak"/></a>

<details>
<summary><b>📈 Show my contribution activity graph</b></summary>
<br/>
<a href="https://github.com/ashutosh00710/github-readme-activity-graph"><img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=AiyushKumar07&theme=tokyo-night&hide_border=true&area=true" alt="Activity graph"/></a>
</details>

<br/>

<!-- Snake: generated daily by .github/workflows/snake.yml -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AiyushKumar07/AiyushKumar07/output/github-snake-dark.svg"/>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/AiyushKumar07/AiyushKumar07/output/github-snake.svg"/>
  <img alt="Contribution snake animation" src="https://raw.githubusercontent.com/AiyushKumar07/AiyushKumar07/output/github-snake-dark.svg"/>
</picture>

</div>

---

## 🤝 Let's Connect

<div align="center">

**Building something scalable with AI in it? I'd love to hear about it.**

<a href="https://linkedin.com/in/aiyushkumar"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
<a href="https://aiyushkumar.framer.website/"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=framer&logoColor=white" alt="Portfolio"/></a>
<a href="mailto:aiyushkanojia@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
<a href="https://leetcode.com/aiyush007"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode"/></a>
<a href="https://codechef.com/users/a_kumar007"><img src="https://img.shields.io/badge/CodeChef-5B4638?style=for-the-badge&logo=codechef&logoColor=white" alt="CodeChef"/></a>
<a href="https://www.npmjs.com/~aiyush007"><img src="https://img.shields.io/badge/npm-CB3837?style=for-the-badge&logo=npm&logoColor=white" alt="npm"/></a>
<a href="https://chromewebstore.google.com/detail/github-pr-scribe-ai/ajnplipmiafledgelgdajdfepjamafml"><img src="https://img.shields.io/badge/Chrome_Web_Store-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Chrome Web Store"/></a>

<br/><br/>

<img src="https://quotes-github-readme.vercel.app/api?type=horizontal&theme=tokyonight" alt="Random dev quote"/>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:00D4FF,50:203A43,100:0F2027&height=120&section=footer"/>

<sub>⭐ If one of my repos helped you, a star is always appreciated!</sub>

</div>
