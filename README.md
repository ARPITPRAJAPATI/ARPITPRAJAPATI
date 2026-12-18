
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=230&color=0:050816,45:312E81,100:06B6D4&text=ARPIT%20PRAJAPATI&fontColor=FFFFFF&fontSize=52&fontAlignY=38&desc=BACKEND%20ENGINEERING%20%E2%80%A2%20DISTRIBUTED%20SYSTEMS%20%E2%80%A2%20CLOUD&descAlignY=60&descSize=14&animation=fadeIn" width="100%" />

  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=21&duration=3200&pause=1000&color=67E8F9&center=true&vCenter=true&width=880&lines=%24+whoami+%E2%80%94+Backend+%26+Distributed+Systems+Engineer;Designing+Event-Driven+Microservices+%26+APIs;Building+Reliable%2C+Concurrent+%26+Observable+Systems;Node.js+%7C+PostgreSQL+%7C+Kafka+%7C+Redis+%7C+AWS+%7C+Kubernetes" alt="Typing SVG" />
  </a>

  <br/><br/>

  <a href="https://github.com/ARPITPRAJAPATI">
    <img src="https://komarev.com/ghpvc/?username=ARPITPRAJAPATI&label=PROFILE+VIEWS&color=312E81&style=for-the-badge" alt="Profile Views" />
  </a>
  <a href="https://github.com/ARPITPRAJAPATI?tab=repositories">
    <img src="https://img.shields.io/badge/REPOSITORIES-EXPLORE-0F172A?style=for-the-badge&logo=github&logoColor=white" alt="Repositories" />
  </a>
  <a href="https://github.com/ARPITPRAJAPATI?tab=followers">
    <img src="https://img.shields.io/github/followers/ARPITPRAJAPATI?label=FOLLOWERS&style=for-the-badge&color=164E63&logo=github" alt="Followers" />
  </a>

  <br/><br/>

  <p>
    <a href="#about"><code>01. About</code></a> ·
    <a href="#stack"><code>02. Tech Stack</code></a> ·
    <a href="#featured"><code>03. Featured Projects</code></a> ·
    <a href="#projects"><code>04. Other Projects</code></a> ·
    <a href="#labs"><code>05. Cloud & DevOps Labs</code></a> ·
    <a href="#principles"><code>06. Principles</code></a> ·
    <a href="#analytics"><code>07. Analytics</code></a>
  </p>
</div>

---

<a id="about"></a>
## `01` — SYSTEM.IDENTITY

```yaml
name: Arpit Kumar Prajapati
role: Backend | Distributed Systems | Cloud & DevOps
education: B.Tech in Computer Science (2027)
institution: KIET Group of Institutions

focus_areas:
  - Backend Architecture & REST API Design
  - Distributed Systems & Event-Driven Workflows
  - Database Consistency, Locking & Concurrency Control
  - AWS Infrastructure, Kubernetes & GitOps Automation

active_projects:
  - Calotes: Live Full-Stack E-Commerce Platform
  - Railway: Event-Driven Microservices Reservation System
  - KubePay: Banking Ledger & AI Investigation System
  - OnlyJobs: Campus Talent & Placement Platform
```

I build systems beyond basic CRUD applications — focusing on service boundaries, data consistency, concurrent operations, and automated cloud delivery.

<div align="center">
  <code>DESIGN</code> → <code>BUILD</code> → <code>TEST</code> → <code>AUTOMATE</code> → <code>DEPLOY</code> → <code>OBSERVE</code> → <code>IMPROVE</code>
</div>

---

<a id="stack"></a>
## `02` — TECH.STACK

<div align="center">
  <img src="https://skillicons.dev/icons?i=nodejs,express,js,ts,python,react,nextjs,vite,tailwind&theme=dark" alt="Backend & Frontend" />
  <br/><br/>
  <img src="https://skillicons.dev/icons?i=postgres,mongodb,prisma,redis,kafka,aws,docker,kubernetes,terraform&theme=dark" alt="Databases & Cloud" />
  <br/><br/>
  <img src="https://skillicons.dev/icons?i=jenkins,ansible,linux,bash,nginx,github,githubactions,grafana,prometheus&theme=dark" alt="DevOps & Tools" />
</div>

<br/>

| Domain | Technologies |
| :--- | :--- |
| **Backend & APIs** | Node.js, Express.js, REST APIs, TypeScript, JavaScript, Python |
| **Databases & ORMs** | PostgreSQL, MongoDB, Prisma, Mongoose |
| **Caching & Messaging** | Redis, Apache Kafka |
| **Cloud & IaC** | AWS (EC2, VPC, IAM, S3, EKS), Terraform, Ansible |
| **Containers & Orchestration** | Docker, Docker Compose, Kubernetes, Helm, NGINX Ingress |
| **CI/CD & GitOps** | Jenkins, GitHub Actions, Argo CD |
| **Observability & Security** | Prometheus, Grafana, Trivy, SonarQube, OWASP Dependency-Check |
| **Frontend** | React, Next.js, Vite, Tailwind CSS |

---

<a id="featured"></a>
## `03` — FEATURED.PROJECTS

### `01` 🛍️ Calotes Vintage — Full-Stack E-Commerce Platform

<p>
  <a href="https://www.calotes.in">
    <img src="https://img.shields.io/badge/LIVE-STOREFRONT-C85A32?style=for-the-badge&logo=vercel&logoColor=white" alt="Live Store" />
  </a>
  <a href="https://github.com/ARPITPRAJAPATI/calotes">
    <img src="https://img.shields.io/badge/SOURCE-CODE-181717?style=for-the-badge&logo=github" alt="Source Code" />
  </a>
</p>

A live, production-oriented e-commerce platform for curated vintage and pre-owned fashion — engineered around real storefront, inventory, checkout, payment, and admin workflows.

| Layer | Implementation |
| :--- | :--- |
| **Auth & Security** | Credentials + Google OAuth, JWT sessions, protected admin routes, Upstash Redis rate limiting |
| **Commerce & Orders** | Product catalogue, search/filtering, cart/wishlist, server-side order & pricing validation |
| **Payment Integrity** | Razorpay order creation, HMAC-SHA256 signature verification & idempotent webhooks |
| **Media & Experience** | Cloudinary asset pipeline, Resend transactional emails & interactive virtual outfit canvas |

<details>
<summary><b>View System Architecture</b></summary>

```mermaid
flowchart TD
    U["Customer / Admin"] --> V["Vercel Edge"]
    V --> N["Next.js Application"]
    N --> M[("MongoDB Atlas")]
    N --> R[("Upstash Redis")]
    N <--> P["Razorpay"]
    P --> W["Payment Webhook"]
    W --> N
    N --> C["Cloudinary"]
    N --> E["Resend"]
```

</details>

> **Stack:** `Next.js 16` · `React 19` · `TypeScript` · `MongoDB Atlas` · `Mongoose` · `NextAuth.js` · `Upstash Redis` · `Razorpay` · `Cloudinary` · `Resend` · `Tailwind CSS` · `Vercel`

---

### `02` 🚆 Railway — Event-Driven Microservices Reservation System

<p>
  <a href="https://github.com/ARPITPRAJAPATI/railway">
    <img src="https://img.shields.io/badge/SOURCE-CODE-181717?style=for-the-badge&logo=github" alt="Source Code" />
  </a>
  <img src="https://img.shields.io/badge/STATUS-ACTIVE%20DEVELOPMENT-6D28D9?style=for-the-badge" alt="Active Development" />
</p>

A microservices-based railway reservation platform focused on booking reliability, segment-aware seat inventory, distributed transaction workflows, and asynchronous event processing.

| Service | Responsibility |
| :--- | :--- |
| **API Gateway** | Central routing, service proxying, sliding-window Redis rate limiting, timeouts & circuit breakers |
| **User Service** | Email OTP authentication, Google OAuth, access/refresh tokens & profile workflows |
| **Admin Service** | Stations, trains, routes, coaches, seats & schedule management |
| **Search Service** | Train discovery, route matching & station autocomplete |
| **Booking Service** | Saga orchestration (`HOLD_SEATS → CREATE_PAYMENT → CONFIRM_SEATS`), idempotency & seat-lock coordination |
| **Inventory Service** | Seat availability source of truth, segment-aware locking & transactional outbox |
| **Payment Service** | Razorpay order processing, payment state transitions & signature-verified webhooks |
| **Notification Service** | Asynchronous email notifications driven by Kafka consumers |

<details>
<summary><b>View System Architecture</b></summary>

```mermaid
flowchart TB
    U["React + Vite Frontend"] --> G["API Gateway"]
    G --> US["User Service"]
    G --> AS["Admin Service"]
    G --> SS["Search Service"]
    G --> BS["Booking Service"]
    G --> PS["Payment Service"]
    BS <--> IS["Inventory Service"]
    BS <--> PS

    US --> DB[("PostgreSQL / Prisma")]
    AS --> DB
    SS --> DB
    BS --> DB
    IS --> DB
    PS --> DB

    G <--> R[("Redis")]
    BS <--> R
    IS <--> R

    BS --> K["Apache Kafka"]
    IS --> K
    AS --> K
    US --> K
    K --> NS["Notification Service"]
```

</details>

> **Stack:** `Node.js` · `Express 5` · `React 18` · `Vite` · `PostgreSQL` · `Prisma` · `Redis` · `Apache Kafka` · `Docker` · `Razorpay`

---

<a id="projects"></a>
## `04` — OTHER.ENGINEERING.PROJECTS

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h3>🏦 KubePay — Banking Ledger & AI Investigation</h3>
      <a href="https://github.com/ARPITPRAJAPATI/Advance_bank_system">
        <img src="https://img.shields.io/badge/SOURCE-CODE-181717?style=flat-square&logo=github" alt="KubePay Repo" />
      </a>
      <p>Banking backend focused on financial consistency, transaction safety, AI-assisted investigation, and DevSecOps automation.</p>
      <ul>
        <li>Double-entry ledger with ACID transactions & pessimistic locks</li>
        <li>Idempotency keys with parameter-mismatch protection & reconciliation</li>
        <li>AI investigation with human-in-the-loop approval</li>
        <li>Jenkins CI (Trivy, SonarQube, OWASP), Argo CD on EKS, Prometheus & Grafana</li>
      </ul>
      <sub><b>Stack:</b> Node.js · Express · MongoDB · React · Docker · Jenkins · AWS EKS · Terraform · Argo CD</sub>
    </td>
    <td width="50%" valign="top">
      <h3>🎓 OnlyJobs — Campus Talent & Placement Platform</h3>
      <a href="https://github.com/ARPITPRAJAPATI/Only_jobs">
        <img src="https://img.shields.io/badge/SOURCE-CODE-181717?style=flat-square&logo=github" alt="OnlyJobs Repo" />
      </a>
      <p>Team-built campus platform connecting student portfolios, verified achievements, placement drives, and alumni.</p>
      <ul>
        <li>RBAC workflows for students, faculty, TPO, Dean, and admins</li>
        <li>Student portfolios, academic records, certifications & badge approvals</li>
        <li>Campus feed, institutional signals & alumni directory</li>
        <li>Job drives, eligibility checks & application tracking</li>
      </ul>
      <sub><b>Stack:</b> Node.js · Express · PostgreSQL · Prisma · Next.js · React · Docker</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🌙 Night Nova — Nightlife Discovery & Venue Booking</h3>
      <a href="https://github.com/ARPITPRAJAPATI/Night-Nova">
        <img src="https://img.shields.io/badge/SOURCE-CODE-181717?style=flat-square&logo=github" alt="Night Nova Repo" />
      </a>
      <p>Full-stack platform for discovering nightlife venues, browsing occupancy and operational details, and managing table reservations.</p>
    </td>
    <td width="50%" valign="top">
      <h3>⚡ LetsDeal — Solana P2P Escrow Protocol</h3>
      <a href="https://github.com/ARPITPRAJAPATI/lets_deal">
        <img src="https://img.shields.io/badge/SOURCE-CODE-181717?style=flat-square&logo=github" alt="LetsDeal Repo" />
      </a>
      <a href="https://explorer.solana.com/address/FzwhoLmFm8avMRpgwTL5mWiC8oi8RSqkbDdYBU7SeQj?cluster=devnet">
        <img src="https://img.shields.io/badge/SOLANA-DEVNET-14F195?style=flat-square&logo=solana&logoColor=black" alt="Solana Devnet" />
      </a>
      <p>Non-custodial escrow protocol for peer-to-peer SOL and NFT trades using deterministic PDAs, on-chain state transitions, and deadline-based refunds.</p>
      <sub><b>Stack:</b> Rust · Solana · Anchor · React · Vite · Solana Wallet Adapter</sub>
    </td>
  </tr>
</table>

> **Also Built:** [🤖 AI Resume Analyser](https://github.com/ARPITPRAJAPATI/Ai-resume-analyser) — ATS-oriented resume scoring, job-description matching, STAR bullet rewriting, and AI career coaching.

---

<a id="labs"></a>
## `05` — CLOUD.AND.DEVOPS.LABS

| Area | Repository | Engineering Focus |
| :--- | :--- | :--- |
| **IaC** | [Terraform on AWS](https://github.com/ARPITPRAJAPATI/terraform) | Reusable modules, remote state & state locking |
| **IaC** | [Terraform Workspaces](https://github.com/ARPITPRAJAPATI/terraform-workspace) | Multi-environment isolation (`dev` / `staging` / `prod`) |
| **IaC** | [Terraform EKS](https://github.com/ARPITPRAJAPATI/terraform-eks) | VPC, EKS cluster, managed node groups & AWS networking |
| **Config** | [Ansible Infrastructure](https://github.com/ARPITPRAJAPATI/ansible-infra) | SSH-based server configuration & automated provisioning |
| **Network** | [AWS VPC Peering](https://github.com/ARPITPRAJAPATI/aws-vpc-peering) | Private network connectivity & multi-VPC isolation |
| **CI/CD** | [Jenkins Master-Agent](https://github.com/ARPITPRAJAPATI/jenkins-project) | Distributed CI/CD execution on AWS EC2 |
| **CI/CD** | [Jenkins Shared Library](https://github.com/ARPITPRAJAPATI/jenkins-shared-lib) | Reusable Jenkins pipeline components |
| **K8s** | [Three-Tier Kubernetes App](https://github.com/ARPITPRAJAPATI/three-tier-app-with-k8s) | React, Node.js & MongoDB with Ingress, PV/PVC & Secrets |
| **K8s** | [Kubernetes Labs](https://github.com/ARPITPRAJAPATI/k8s) | Workloads, networking, persistent storage & Helm charts |
| **K8s** | [Kubernetes Starter](https://github.com/ARPITPRAJAPATI/kubestarter) | Kubernetes architecture, installation & practical examples |
| **Docker** | [Docker Projects](https://github.com/ARPITPRAJAPATI/docker-projects) | Containerized apps & Docker Compose workflows |

---

<a id="principles"></a>
## `06` — ENGINEERING.PRINCIPLES

| Principle | Focus |
| :--- | :--- |
| **01. Consistency** | ACID transactions, double-entry ledger invariants, idempotency & reconciliation |
| **02. Concurrency** | Distributed locks, atomic updates & race-condition prevention |
| **03. Resilience** | Retries, circuit breakers, saga compensation & signature-verified webhooks |
| **04. Event-Driven** | Kafka producers/consumers, domain events & transactional outbox |
| **05. Security** | RBAC, JWT/OAuth, secrets management, Trivy, SonarQube & OWASP checks |
| **06. Delivery** | CI/CD pipelines, Docker, Kubernetes, Terraform, GitOps & Prometheus/Grafana |

---

<a id="analytics"></a>
## `07` — GITHUB.ANALYTICS

<div align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=ARPITPRAJAPATI&theme=tokyonight&v=20261219" width="100%" alt="GitHub Profile Summary" />
  <br/><br/>
  <img height="175" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=ARPITPRAJAPATI&theme=tokyonight&v=20261219" alt="GitHub Stats" />
  <img height="175" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=ARPITPRAJAPATI&theme=tokyonight&v=20261219" alt="Top Languages" />
  <br/><br/>
  <img src="https://streak-stats.demolab.com?user=ARPITPRAJAPATI&hide_border=true&background=050816&ring=818CF8&fire=67E8F9&currStreakLabel=67E8F9&sideLabels=CBD5E1&dates=94A3B8&v=20261219" alt="GitHub Streak" />
</div>

---

## `08` — CONNECT

<div align="center">
  <b>Open to Backend Engineering · Distributed Systems · Cloud & DevOps Internships & Open-Source Collaboration</b>
  <br/><br/>
  <a href="https://github.com/ARPITPRAJAPATI">
    <img src="https://img.shields.io/badge/CONNECT_ON-GITHUB-181717?style=for-the-badge&logo=github" alt="GitHub" />
  </a>
  <!-- Add your LinkedIn URL below when ready -->
  <!--
  <a href="YOUR_LINKEDIN_URL">
    <img src="https://img.shields.io/badge/CONNECT_ON-LINKEDIN-0A66C2?style=for-the-badge&logo=linkedin" alt="LinkedIn" />
  </a>
  -->

  <br/><br/>
  <sub><b>BUILD SYSTEMS THAT WORK. UNDERSTAND WHY THEY WORK.</b></sub>
  <br/>
  <sub>THINK DEEPLY · BUILD RELIABLY · KEEP IMPROVING</sub>

  <img src="https://capsule-render.vercel.app/api?type=waving&height=130&section=footer&color=0:050816,45:312E81,100:06B6D4" width="100%" />
</div>
