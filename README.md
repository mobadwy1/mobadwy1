<div align="center">

# Mohamed Badwy

<a href="https://mohamedbadwy.badwy.workers.dev/">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=19&duration=2800&pause=1100&color=10B981&center=true&vCenter=true&width=640&lines=AI+Automation+Engineer+%C2%B7+n8n+Architectures;Production+AI+Agents+%26+RAG+Pipelines;Human-in-the-Loop+Telegram+Bot+Systems;Backend+APIs+%26+Serverless+Integrations" alt="Mohamed Badwy — AI Automation Engineer" />
</a>

I architect production-ready **n8n systems**, **RAG pipelines**, and **API integrations** that turn repetitive business operations into reliable, self-healing workflows.

<br/>

<p>
  <a href="https://mohamedbadwy.badwy.workers.dev/" target="_blank">
    <img src="https://img.shields.io/badge/Explore_Portfolio-0F172A?style=for-the-badge&logo=cloudflare&logoColor=10B981" alt="Explore Portfolio" />
  </a>
  <a href="https://wa.me/201069454667?text=Hi%20Mohamed%2C%20I%27d%20like%20to%20discuss%20an%20AI%20automation%20project." target="_blank">
    <img src="https://img.shields.io/badge/Chat_on_WhatsApp-10B981?style=for-the-badge&logo=whatsapp&logoColor=0F172A" alt="Chat on WhatsApp" />
  </a>
  <a href="https://linkedin.com/in/mohamed-ahmed-badwy" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn" />
  </a>
  <a href="mailto:mohamedbadwy.ai@gmail.com">
    <img src="https://img.shields.io/badge/Email_Me-1E293B?style=for-the-badge&logo=gmail&logoColor=10B981" alt="Email Me" />
  </a>
</p>

<br/>

<sub>
  <a href="#featured-systems"><b>Systems</b></a> &nbsp;·&nbsp;
  <a href="#architecture-blueprint"><b>Live Architecture</b></a> &nbsp;·&nbsp;
  <a href="#tech-stack"><b>Tech Stack</b></a> &nbsp;·&nbsp;
  <a href="#credentials"><b>Credentials</b></a> &nbsp;·&nbsp;
  <a href="#work-with-me"><b>Work With Me</b></a>
</sub>

</div>

---

<table>
  <tr>
    <td width="33%" valign="top" align="center">
      <h3>⚡ n8n Orchestration</h3>
      <sub>Multi-workflow systems engineered with modular sub-workflows, retries, and dedicated error handlers.</sub>
    </td>
    <td width="33%" valign="top" align="center">
      <h3>🧠 Applied AI &amp; RAG</h3>
      <sub>Document parsing with <b>LlamaParse</b>, LLM routing via <b>OpenAI / OpenRouter</b>, and <b>Supabase</b> vector retrieval.</sub>
    </td>
    <td width="33%" valign="top" align="center">
      <h3>🤖 HITL Control Panels</h3>
      <sub>Real-time <b>Telegram Bot</b> approval flows and alerts—zero fragile social API lock-in.</sub>
    </td>
  </tr>
</table>

---

## Featured Systems

> *Click any system card below to inspect the problem, workflow architecture, and request a tailored build.*

<details open>
<summary><strong>01 · 🧠 AI HR &amp; Recruitment Pipeline</strong> &nbsp;<code>HR Automation</code> &nbsp;<code>3-Workflow System</code></summary>

<br/>

- **Challenge:** HR teams lose hours manually downloading CVs, reading unstructured resumes, scoring applicants, and updating tracking sheets.
- **Architecture:** A 3-workflow `n8n` pipeline combining form intake, automated resume parsing via `LlamaParse`, custom `JavaScript` candidate scoring, `Google Sheets` tracking, a `Telegram Bot` for recruiter approvals, and isolated error handling.
- **Outcome:** Eliminates manual resume triage and gives recruiters instant, structured candidate briefs directly on Telegram.
- **Core Stack:** <kbd>n8n</kbd> <kbd>LlamaParse</kbd> <kbd>JavaScript</kbd> <kbd>Google Workspace</kbd> <kbd>Telegram Bot</kbd>

<p>
  <a href="https://mohamedbadwy.badwy.workers.dev/" target="_blank">
    <img src="https://img.shields.io/badge/View_Case_Study-0F172A?style=for-the-badge&logo=cloudflare&logoColor=10B981" alt="View Case Study" />
  </a>
  <a href="https://wa.me/201069454667?text=Hi%20Mohamed%2C%20I%27m%20interested%20in%20an%20AI%20HR%20%26%20CV%20Screening%20pipeline." target="_blank">
    <img src="https://img.shields.io/badge/Request_Similar_System-10B981?style=for-the-badge&logo=whatsapp&logoColor=0F172A" alt="Request Similar System" />
  </a>
</p>

</details>

<details>
<summary><strong>02 · 🛍️ Automated Shopify Product Catalog Engine</strong> &nbsp;<code>E-Commerce</code> &nbsp;<code>Vision AI</code></summary>

<br/>

- **Challenge:** Resizing product images and manually writing structured catalog copy slows down e-commerce store launches.
- **Architecture:** Watches `Google Drive` for newly uploaded product photos, resizes assets automatically, extracts attributes and SEO copy via `OpenAI Vision (GPT-4o-mini)`, and writes publish-ready Shopify rows into `Google Sheets`.
- **Outcome:** Turns raw image folders into structured, store-ready product listings with zero manual data entry.
- **Core Stack:** <kbd>n8n</kbd> <kbd>OpenAI Vision</kbd> <kbd>Shopify</kbd> <kbd>Google Drive</kbd> <kbd>Google Sheets</kbd>

<p>
  <a href="https://mohamedbadwy.badwy.workers.dev/" target="_blank">
    <img src="https://img.shields.io/badge/View_Case_Study-0F172A?style=for-the-badge&logo=cloudflare&logoColor=10B981" alt="View Case Study" />
  </a>
  <a href="https://wa.me/201069454667?text=Hi%20Mohamed%2C%20I%27m%20interested%20in%20an%20Automated%20Shopify%20Catalog%20Engine." target="_blank">
    <img src="https://img.shields.io/badge/Request_Similar_System-10B981?style=for-the-badge&logo=whatsapp&logoColor=0F172A" alt="Request Similar System" />
  </a>
</p>

</details>

<details>
<summary><strong>03 · 🎯 SaaS Lead-Qualification Bot (Reddit &amp; RSS)</strong> &nbsp;<code>Lead Generation</code> &nbsp;<code>Real-Time Alerts</code></summary>

<br/>

- **Challenge:** Manually scanning niche communities for high-intent SaaS buyers wastes hours daily and misses time-sensitive leads.
- **Architecture:** Scheduled `RSS` monitoring → custom `JavaScript` noise filtering → LLM intent scoring via `OpenRouter` → instant, actionable lead cards pushed to `Telegram`.
- **Outcome:** Delivers only pre-qualified buyer signals in real time so founders can respond first.
- **Core Stack:** <kbd>n8n</kbd> <kbd>OpenRouter</kbd> <kbd>JavaScript</kbd> <kbd>RSS</kbd> <kbd>Telegram Bot</kbd>

<p>
  <a href="https://mohamedbadwy.badwy.workers.dev/" target="_blank">
    <img src="https://img.shields.io/badge/View_Case_Study-0F172A?style=for-the-badge&logo=cloudflare&logoColor=10B981" alt="View Case Study" />
  </a>
  <a href="https://wa.me/201069454667?text=Hi%20Mohamed%2C%20I%27m%20interested%20in%20an%20AI%20Lead-Qualification%20Bot." target="_blank">
    <img src="https://img.shields.io/badge/Request_Similar_System-10B981?style=for-the-badge&logo=whatsapp&logoColor=0F172A" alt="Request Similar System" />
  </a>
</p>

</details>

---

## Architecture Blueprint

<details open>
<summary><strong>Interactive Flow · AI HR &amp; Recruitment Pipeline (Zoom &amp; Pan Enabled)</strong></summary>

<br/>

```mermaid
flowchart LR
    A[Applicant Form & CV] --> B[n8n Intake Trigger]
    B --> C[LlamaParse Extractor]
    C --> D[JS Candidate Scoring]
    D --> E[(Google Sheets CRM)]
    D --> F[Telegram HITL Bot]
    F -->|Recruiter Action| G[Shortlist / Interview Alert]
    B -.->|On Error| H[Error Handler & Alert]

    style A fill:#0F172A,stroke:#334155,color:#F8FAFC
    style B fill:#EA4B71,stroke:#BE123C,color:#FFFFFF
    style C fill:#0F172A,stroke:#10B981,color:#F8FAFC
    style D fill:#0F172A,stroke:#10B981,color:#F8FAFC
    style E fill:#1E293B,stroke:#38BDF8,color:#F8FAFC
    style F fill:#0284C7,stroke:#0369A1,color:#FFFFFF
    style G fill:#10B981,stroke:#047857,color:#0F172A
    style H fill:#7F1D1D,stroke:#EF4444,color:#FEF2F2
```

</details>

---

## Tech Stack

| Layer | Tools &amp; Technologies |
|---|---|
| **AI &amp; Automation** | ![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white) ![AI Agents](https://img.shields.io/badge/AI_Agents-0F172A?style=flat-square) ![RAG](https://img.shields.io/badge/RAG_Pipelines-0F172A?style=flat-square) ![OpenAI](https://img.shields.io/badge/OpenAI-1E293B?style=flat-square) ![OpenRouter](https://img.shields.io/badge/OpenRouter-4F46E5?style=flat-square) ![LlamaParse](https://img.shields.io/badge/LlamaParse-0F172A?style=flat-square) ![Telegram Bots](https://img.shields.io/badge/Telegram_Bots-26A5E4?style=flat-square&logo=telegram&logoColor=white) ![Power Automate](https://img.shields.io/badge/Power_Automate-0066FF?style=flat-square) |
| **Languages &amp; APIs** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=flat-square&logo=javascript&logoColor=F7DF1E) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![REST & Webhooks](https://img.shields.io/badge/REST_APIs_%26_Webhooks-0284C7?style=flat-square) |
| **Data, Cloud &amp; Ops** | ![Supabase](https://img.shields.io/badge/Supabase-10B981?style=flat-square&logo=supabase&logoColor=0F172A) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-F38020?style=flat-square&logo=cloudflare&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white) ![Azure AI Foundry](https://img.shields.io/badge/Azure_AI_Foundry-0078D4?style=flat-square) ![Git](https://img.shields.io/badge/Git-F05033?style=flat-square&logo=git&logoColor=white) |

---

## Credentials

- **B.Sc. in Computer Science (AI Specialization)** — Nahda University (NUB)
- **AI Automation Workflow with n8n (Professional Track)** — Digital Egypt Pioneers Initiative (DEPI)
- **Certifications:** Building AI Agents with Azure AI Foundry · Microsoft Power Platform Automation Tools · MCIT AI Advanced

---

## Work With Me

<details>
<summary><strong>Services &amp; Engagement Options (Click to Expand)</strong></summary>

<br/>

| Engagement | Best For | Deliverables |
|---|---|---|
| **Workflow Automation Audit** | Teams stuck in repetitive manual operations | Bottleneck map, architecture blueprint, and ROI breakdown |
| **Custom n8n &amp; AI Agent Build** | Businesses ready to deploy end-to-end automation | Production workflows, error handling, Telegram HITL controls, and docs |
| **RAG &amp; API Integrations** | Connecting internal docs, CRMs, and LLMs cleanly | Supabase vector pipelines, custom Python/JS nodes, and webhooks |

</details>

<br/>

<div align="center">

**Have a manual process eating up your team's time? Let's automate it.**

<p>
  <a href="https://wa.me/201069454667?text=Hi%20Mohamed%2C%20I%20saw%20your%20GitHub%20profile%20and%20want%20to%20automate%20a%20workflow." target="_blank">
    <img src="https://img.shields.io/badge/Start_a_Project_on_WhatsApp-10B981?style=for-the-badge&logo=whatsapp&logoColor=0F172A" alt="Start a Project on WhatsApp" />
  </a>
  <a href="https://mohamedbadwy.badwy.workers.dev/" target="_blank">
    <img src="https://img.shields.io/badge/Visit_Full_Portfolio-0F172A?style=for-the-badge&logo=cloudflare&logoColor=10B981" alt="Visit Full Portfolio" />
  </a>
</p>

</div>
