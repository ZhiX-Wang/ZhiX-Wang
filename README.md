<p align="center">
  <a href="https://unicornthu.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
      <img alt="Zhi-Xu Wang // UNICORN-01 — Open-Source Human & AI Builder" src="./assets/banner-light.svg" width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <strong>Building an open-source personal operating system where AI-native workflows, personal context, and public shipping reinforce each other.</strong><br/>
  <sub>清华大学计算法学 · 数据科学背景 · 开源人类 & AI Builder · 以纯文本协议与代码驱动「1 号碳基执行节点」</sub>
</p>

<p align="center">
  <a href="https://unicornthu.com"><strong>Personal Terminal (unicornthu.com)</strong></a> &nbsp;·&nbsp;
  <a href="https://unicornthu.com/llms.txt"><code>/llms.txt</code> (Agent Feed)</a> &nbsp;·&nbsp;
  <a href="#the-4-doc-personal-os">4-Doc Architecture</a> &nbsp;·&nbsp;
  <a href="#selected-works">Selected Works</a> &nbsp;·&nbsp;
  <a href="#connect--open-collaboration">Connect</a>
</p>

---

### `01 //` About & Operating Thesis

I am **Zhi-Xu Wang (王智旭)** — operating publicly as **`UNICORN-01`**. With a B.S. in Data Science and graduate studies in Computational Law at **Tsinghua University**, I build at the intersection of personal context engineering, AI-native software, and public knowledge systems.

> **Core Thesis:** High-agency execution does not come from stronger willpower; it comes from lowering friction to near zero and letting a high-context system continuously tilt the odds in your favor (`Effort + High-Win-Rate System -> Inevitable Compounding`).

What I am actively building:

- **Personal Context Engineering（个人上下文工程）** — Replacing bloated note-taking stacks with a minimal, plain-text 4-document backbone, single-entry capture, and strict signal-to-noise hygiene (stripping AI replies and preserving only human-processed thoughts).
- **AI-Native Workflows & Proactive Agents（AI 原生工作流与主动干预工具）** — Moving from passive chatboxes to closed-loop utilities: pre-meal nutrition intervention, local SQLite comment-mining engines, and cognitive-loop auditing.
- **Content-to-System Loops（内容-数据-系统飞轮）** — Shipping real systems in public rather than empty templates, mining audience questions across hundreds of comments, and feeding empirical pain points back into the next build cycle.

---

### `02 //` The 4-Doc Personal OS

Instead of publishing sanitized, lifeless templates, **`UNICORN-01`** runs on a live **4-Document Personal OS** stored in Google Drive and exposed through an explicit **Privacy Firewall** to GitHub and [`unicornthu.com`](https://unicornthu.com).

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/architecture-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/architecture-light.svg">
    <img alt="4-Doc Personal OS x Open-Source Human Architecture" src="./assets/architecture-light.svg" width="100%">
  </picture>
</p>

| Layer | Document | Role & Scope | Permission Gate |
| :--- | :--- | :--- | :--- |
| **`01` Kernel** | **`About_Me 静态宪章`**<br/><sub>Static Charter</sub> | Long-term strategy, first-principles rules, action filters, and system boundaries. | `LOCKED` — Human sign-off required |
| **`02` Memory** | **`动态语料库 (Monthly)`**<br/><sub>Dynamic Corpus</sub> | Monthly rolling log of human-processed reflections and raw mental models (AI replies stripped). | `AUTO` — Instant capture + daily cutoff |
| **`03` Pipeline** | **`作品与行动素材池`**<br/><sub>Works & Seed Pool</sub> | Dual-outlet staging pool routing insights into essays/videos (`[Content]`) and tools (`[Prototype]`). | `AUTO` — Continuous clustering |
| **`04` Runtime** | **`每日主线与待办日志`**<br/><sub>Daily Mainline & Log</sub> | Single-threaded execution queue, divider-pointer archiving, and `01:30` hard cutoff wrap-up. | `HOT` — Proposal-assisted / auto-check |

**Public–Private Boundary（公私边界协议）:**
- **Always Stripped:** Real-time geolocation, personal schedules, private contacts, third-party NDAs, credentials/keys, and unedited AI reply noise.
- **Radically Open:** First-principles operating rules, real thought slices, active milestones, prototypes, and executable code. *The moat is never a hidden template — it is iteration speed, taste, and execution density.*

---

### `03 //` Selected Works

Curated live systems, essays, and prototypes from [`unicornthu.com`](https://unicornthu.com/#act-works):

| # | Work | Status | Summary | Terminal |
| :---: | :--- | :--- | :--- | :---: |
| **`01`** | **4-Doc Personal OS**<br/><sub>四文档人生操作系统</sub> | `MVP Live` | Plain-text second brain built on 4 documents, a single top-pinned capture entry, cold/hot data separation, and 3-tier permission gating. | [Inspect ↗](https://unicornthu.com/#act-works) |
| **`02`** | **Next-Gen AI as a "Protagonist System"**<br/><sub>下一代 AI 是“爽文系统”</sub> | `Essay` | Bilingual long-form thesis & thread on the transition from reactive Personal Agents to continuous, sensory Proactive Agents. | [Inspect ↗](https://unicornthu.com/#act-works) |
| **`03`** | **Douyin 609-Comment Semantic Mining Engine**<br/><sub>抖音 609 条评论语义挖掘引擎</sub> | `Live Pipeline` | Local SQLite (WAL) ingestion and cross-video semantic clustering across 19 videos (592K views / 609 comments) to drive next-cycle topics. | [Inspect ↗](https://unicornthu.com/#act-works) |
| **`04`** | **3D Contour Souvenir Generator for Hiking**<br/><sub>徒步 3D 等高线纪念品生成器</sub> | `Prototype` | Converts raw GPX elevation tracks into luminous dark-titanium 3D topographic reliefs, summit pins, and rotatable highlight clips. | [Inspect ↗](https://unicornthu.com/#act-works) |
| **`05`** | **Pre-Meal AI Nutrition Intervention Assistant**<br/><sub>AI 餐前增重/饮食干预助手</sub> | `Human MVP` | Flips post-meal calorie logging into pre-meal plate capture that issues real-time protein & surplus adjustment directives before eating. | [Inspect ↗](https://unicornthu.com/#act-works) |
| **`06`** | **Cognitive Loop ("Broken Record") Detector**<br/><sub>「车轱辘话」思维死循环检测器</sub> | `Prototype` | Audits historical self-utterances across weeks to quantify recurring mental loops and surface evolving thought trajectories. | [Inspect ↗](https://unicornthu.com/#act-works) |

---

### `04 //` Stack & Toolchain

```text
LANGUAGES & DATA   Python · JavaScript / TypeScript · SQL (SQLite WAL) · Shell
AI & AGENTS        Multi-Model Orchestration · Context Engineering · MCP · Structured /llms.txt
WEB & VISUALS      Three.js (WebGL) · Vanilla HTML/CSS · Self-Hosted SVG · Static Edge Hosting
PERSONAL OS INFRA  Google Drive 4-Doc Backbone · Single-Entry Capture · Git · Markdown Pipelines
```

---

### `05 //` Connect & Open Collaboration

I enjoy connecting with builders, researchers, and independent thinkers working on **AI-native workflows**, **personal context systems**, **data-driven content engineering**, and **zero-friction C-end prototypes**.

- **Interactive 3D Terminal:** [https://unicornthu.com](https://unicornthu.com) — Live directives, 3D droplet portfolio, charter imprints, and direct reach.
- **AI Agent Direct Read:** [`unicornthu.com/llms.txt`](https://unicornthu.com/llms.txt) · [`unicornthu.com/rss.xml`](https://unicornthu.com/rss.xml) — Zero-noise structured profile for LLM agents and feeds.
- **GitHub:** Open an issue or reach out via repositories under [`@ZhiX-Wang`](https://github.com/ZhiX-Wang) for technical collaboration.

<p align="center">
  <sub><code>NODE 01 // UNICORN-01</code> &nbsp;·&nbsp; <code>SELF-HOSTED ASSETS · ZERO THIRD-PARTY STAT DEPENDENCIES</code> &nbsp;·&nbsp; <a href="https://unicornthu.com"><code>unicornthu.com</code></a></sub>
</p>
