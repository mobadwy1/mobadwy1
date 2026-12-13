<div align="center">

<h1>Mohamed Badwy</h1>

<p>
  <img src="https://img.shields.io/badge/Status-Open_for_AI_Automation_Projects-10B981?style=flat-square&labelColor=0F172A" alt="Status: Open for AI Automation Projects" />
  <img src="https://img.shields.io/badge/Focus-n8n_%C2%B7_RAG_%C2%B7_HITL_Systems-0F172A?style=flat-square&labelColor=1E293B" alt="Focus" />
</p>

<a href="https://mohamedbadwy.badwy.workers.dev/">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&duration=2600&pause=1100&color=10B981&center=true&vCenter=true&width=640&lines=AI+Automation+Engineer+%C2%B7+n8n+Architectures;Production+AI+Agents+%26+RAG+Pipelines;Self-Healing+Workflows+%26+Error+Handlers;Human-in-the-Loop+Telegram+Control+Panels" alt="Mohamed Badwy — AI Automation Engineer" />
</a>

<p>
  I architect production-ready <b>n8n systems</b>, <b>RAG pipelines</b>, and <b>API integrations</b><br/>
  that turn repetitive business operations into reliable, self-healing workflows.
</p>

<p>
  <a href="https://mohamedbadwy.badwy.workers.dev/">
    <img src="https://img.shields.io/badge/Explore_Portfolio-0F172A?style=for-the-badge&logo=cloudflare&logoColor=10B981" alt="Explore Portfolio" />
  </a>
  <a href="https://wa.me/201069454667?text=Hi%20Mohamed%2C%20I%27d%20like%20to%20discuss%20an%20AI%20automation%20project.">
    <img src="https://img.shields.io/badge/Chat_on_WhatsApp-10B981?style=for-the-badge&logo=whatsapp&logoColor=0F172A" alt="Chat on WhatsApp" />
  </a>
  <a href="https://linkedin.com/in/mohamed-ahmed-badwy">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:mohamedbadwy.ai@gmail.com">
    <img src="https://img.shields.io/badge/Email_Me-1E293B?style=for-the-badge&logo=gmail&logoColor=10B981" alt="Email Me" />
  </a>
</p>

<sub>
  <a href="#featured-systems--blueprints"><b>Systems &amp; JSONs</b></a> &nbsp;·&nbsp;
  <a href="#architecture-blueprint"><b>Architecture</b></a> &nbsp;·&nbsp;
  <a href="#engineering-standards"><b>How I Build</b></a> &nbsp;·&nbsp;
  <a href="#tech-stack"><b>Tech Stack</b></a> &nbsp;·&nbsp;
  <a href="#credentials"><b>Credentials</b></a> &nbsp;·&nbsp;
  <a href="#work-with-me"><b>Work With Me</b></a>
</sub>

</div>

<br/>

<table>
  <tr>
    <td width="33%" valign="top" align="center">
      <h4>⚡ n8n Orchestration</h4>
      <sub>Modular sub-workflows engineered with retries, idempotency, and dedicated error handlers.</sub>
    </td>
    <td width="33%" valign="top" align="center">
      <h4>🧠 Applied AI &amp; RAG</h4>
      <sub>Document parsing with <b>LlamaParse</b>, LLM routing via <b>OpenAI / OpenRouter</b>, and <b>Supabase</b> vector search.</sub>
    </td>
    <td width="33%" valign="top" align="center">
      <h4>🤖 HITL Control Panels</h4>
      <sub>Real-time <b>Telegram Bot</b> approval gates and alerts—zero fragile social API lock-in.</sub>
    </td>
  </tr>
</table>

## Featured Systems & Blueprints

> [!TIP]
> **30-Second n8n Import:** Every system below includes a sanitized `.json` blueprint in [`/workflows`](./workflows). Click **Inspect JSON**, hit **Copy raw file**, and press `Ctrl+V` directly on your n8n canvas.

<details open>
<summary><strong>01 · 🧠 AI HR &amp; Recruitment Pipeline</strong> &nbsp;<code>HR Automation</code> &nbsp;<code>3-Workflow System</code> &nbsp;<code>JSON Ready</code></summary>

<br/>

| Dimension | Implementation |
|---|---|
| **Challenge** | HR teams lose hours manually downloading CVs, reading unstructured resumes, scoring applicants, and updating trackers. |
| **Architecture** | 3-workflow `n8n` system combining form intake, `LlamaParse` resume extraction, custom `JavaScript` candidate scoring, `Google Sheets` CRM sync, `Telegram Bot` recruiter approvals, and isolated error handling. |
| **Outcome** | Eliminates manual resume triage and delivers structured, decision-ready candidate briefs directly to Telegram. |
| **Core Stack** | <kbd>n8n</kbd> <kbd>LlamaParse</kbd> <kbd>JavaScript</kbd> <kbd>Google Workspace</kbd> <kbd>Telegram Bot</kbd> |

<p>
  <a href="./workflows/01-ai-hr-recruitment-pipeline.json">
    <img src="https://img.shields.io/badge/Inspect_n8n_JSON-EA4B71?style=flat-square&logo=n8n&logoColor=white" alt="Inspect n8n JSON" />
  </a>
  <a href="https://mohamedbadwy.badwy.workers.dev/">
    <img src="https://img.shields.io/badge/Case_Study-0F172A?style=flat-square&logo=cloudflare&logoColor=10B981" alt="Case Study" />
  </a>
  <a href="https://wa.me/201069454667?text=Hi%20Mohamed%2C%20I%27m%20interested%20in%20an%20AI%20HR%20%26%20CV%20Screening%20pipeline.">
    <img src="https://img.shields.io/badge/Request_Custom_Build-10B981?style=flat-square&logo=whatsapp&logoColor=0F172A" alt="Request Custom Build" />
  </a>
</p>

</details>

<details>
<summary><strong>02 · 🛍️ Automated Shopify Product Catalog Engine</strong> &nbsp;<code>E-Commerce</code> &nbsp;<code>Vision AI</code> &nbsp;<code>JSON Ready</code></summary>

<br/>

| Dimension | Implementation |
|---|---|
| **Challenge** | Resizing product images and manually writing structured SEO catalog copy slows down e-commerce store launches. |
| **Architecture** | Watches `Google Drive` for newly uploaded product photos, resizes assets automatically, extracts structured attributes & SEO copy via `OpenAI Vision (GPT-4o-mini)`, and writes publish-ready Shopify rows into `Google Sheets`. |
| **Outcome** | Turns raw image folders into structured, store-ready product listings with zero manual data entry. |
| **Core Stack** | <kbd>n8n</kbd> <kbd>OpenAI Vision</kbd> <kbd>Shopify</kbd> <kbd>Google Drive</kbd> <kbd>Google Sheets</kbd> |

<p>
  <a href="./workflows/02-shopify-vision-catalog-engine.json">
    <img src="https://img.shields.io/badge/Inspect_n8n_JSON-EA4B71?style=flat-square&logo=n8n&logoColor=white" alt="Inspect n8n JSON" />
  </a>
  <a href="https://mohamedbadwy.badwy.workers.dev/">
    <img src="https://img.shields.io/badge/Case_Study-0F172A?style=flat-square&logo=cloudflare&logoColor=10B981" alt="Case Study" />
  </a>
  <a href="https://wa.me/201069454667?text=Hi%20Mohamed%2C%20I%27m%20interested%20in%20an%20Automated%20Shopify%20Catalog%20Engine.">
    <img src="https://img.shields.io/badge/Request_Custom_Build-10B981?style=flat-square&logo=whatsapp&logoColor=0F172A" alt="Request Custom Build" />
  </a>
</p>

</details>

<details>
<summary><strong>03 · 🎯 SaaS Lead-Qualification Bot (Reddit &amp; RSS)</strong> &nbsp;<code>Lead Generation</code> &nbsp;<code>Real-Time Alerts</code> &nbsp;<code>JSON Ready</code></summary>

<br/>

| Dimension | Implementation |
|---|---|
| **Challenge** | Manually scanning niche communities for high-intent SaaS buyers wastes hours daily and misses time-sensitive leads. |
| **Architecture** | Scheduled `RSS` ingestion → custom `JavaScript` noise filtering & deduplication → LLM buyer-intent scoring via `OpenRouter` → instant, actionable lead cards pushed to `Telegram`. |
| **Outcome** | Delivers only pre-qualified buyer signals in real time so founders can respond first. |
| **Core Stack** | <kbd>n8n</kbd> <kbd>OpenRouter</kbd> <kbd>JavaScript</kbd> <kbd>RSS</kbd> <kbd>Telegram Bot</kbd> |

<p>
  <a href="./workflows/03-saas-lead-qualification-bot.json">
    <img src="https://img.shields.io/badge/Inspect_n8n_JSON-EA4B71?style=flat-square&logo=n8n&logoColor=white" alt="Inspect n8n JSON" />
  </a>
  <a href="https://mohamedbadwy.badwy.workers.dev/">
    <img src="https://img.shields.io/badge/Case_Study-0F172A?style=flat-square&logo=cloudflare&logoColor=10B981" alt="Case Study" />
  </a>
  <a href="https://wa.me/201069454667?text=Hi%20Mohamed%2C%20I%27m%20interested%20in%20an%20AI%20Lead-Qualification%20Bot.">
    <img src="https://img.shields.io/badge/Request_Custom_Build-10B981?style=flat-square&logo=whatsapp&logoColor=0F172A" alt="Request Custom Build" />
  </a>
</p>

</details>

## Architecture Blueprint

<details open>
<summary><strong>Interactive Flow · AI HR &amp; Recruitment Pipeline (Zoom &amp; Pan Enabled)</strong></summary>

<br/>

```mermaid
flowchart LR
    subgraph Intake["1 · Intake & Extraction"]
        A[Applicant Form & CV] --> B[n8n Webhook Trigger]
        B --> C[LlamaParse Extractor]
    end

    subgraph Core["2 · Scoring & Storage"]
        C --> D[JS Candidate Scoring]
        D --> E[(Google Sheets CRM)]
    end

    subgraph Ops["3 · HITL & Reliability"]
        D --> F[Telegram HITL Bot]
        F -->|Approve / Reject| G[Shortlist & Interview Alert]
        B -.->|On Failure| H[Isolated Error Handler]
    end

    style A fill:#0F172A,stroke:#475569,color:#F8FAFC
    style B fill:#EA4B71,stroke:#BE123C,color:#FFFFFF
    style C fill:#0F172A,stroke:#10B981,color:#F8FAFC
    style D fill:#0F172A,stroke:#10B981,color:#F8FAFC
    style E fill:#1E293B,stroke:#38BDF8,color:#F8FAFC
    style F fill:#0284C7,stroke:#0369A1,color:#FFFFFF
    style G fill:#10B981,stroke:#047857,color:#0F172A
    style H fill:#7F1D1D,stroke:#EF4444,color:#FEF2F2
