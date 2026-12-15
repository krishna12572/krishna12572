<h1 align="center">Krishna Pandey</h1>

<p align="center">
  <b>Backend, data & applied AI engineer</b><br>
  I build AI features that don't guess: the model suggests, code verifies, and anything uncertain goes to a person.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/krishna-pandey-5b2205345/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:kp123pkl@gmail.com"><img src="https://img.shields.io/badge/Email-kp123pkl%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <img src="https://img.shields.io/badge/Tokyo-Permanent_resident-BC002D?style=for-the-badge" alt="Tokyo, permanent resident">
  <img src="https://img.shields.io/badge/English-Native-1f6feb?style=for-the-badge" alt="English native">
  <img src="https://img.shields.io/badge/日本語-JLPT_N1_180%2F180-2ea043?style=for-the-badge" alt="Japanese JLPT N1">
</p>

<p align="center">
  CS @ Temple University, Japan Campus ('28) · Software Engineer Intern (Backend / Data Platform) @ <b>Quollio Technologies</b>
</p>

---

### 📊 By the numbers

| **93%** | **0** | **75–80%** | **🥇 1st** | **3** |
|:---:|:---:|:---:|:---:|:---:|
| orders automated<br><sub>up from 74% with rules alone</sub> | silent errors<br><sub>on a 104-email benchmark</sub> | accuracy on high-confidence<br><sub>table classification PoC</sub> | alliz × Code Chrysalis<br><sub>Hackathon 2026</sub> | engineering internships<br><sub>Quollio · TECH-BASE · Humongous Win</sub> |

---

### 🚀 Start here

#### 📨 [order-email-to-sheets](https://github.com/krishna12572/order-email-to-sheets)
Turns Japanese and English order emails into Google Sheets rows, inside the customer's own Google account. **Rules first; an LLM (Claude / Gemini) only for what rules can't read; code checks every AI answer against the email.** PDF order forms are read by AI and always routed to a person.

- Benchmarked on 104 labelled emails with a local Japanese model (ELYZA via Ollama): **74% → 93% automated, 0 silent errors**, LLM called on only 38 emails
- Product-master matching (codes, prices, totals), alerts and a review dashboard · **65 tests in CI**

<p align="center">
  <img src="https://raw.githubusercontent.com/krishna12572/order-email-to-sheets/main/docs/dashboard.png" width="88%" alt="Order dashboard">
</p>

#### 🗾 [おかえり (Okaeri)](https://main.okaeri-3m3.pages.dev/), live AI travel concierge for Hakodate
Primary developer on a team of 4 (31 of 58 commits); owned the AI layer and backend integration.

- RAG chat grounded in real local spot, food and transit data (Claude API); moved one feature from RAG to local data after retrieval proved unreliable for it
- Every screen and AI answer in **English, Chinese and Korean** · memory notebook with personalized letters · offline caching

---

### 💼 At work: Quollio Technologies (data catalog SaaS)

- Build the **metadata scanner**: Python connectors that collect schemas, tables and columns from customer databases (PostgreSQL, Snowflake, SQL Server, Databricks…)
- Fixed 5 bugs in PostgreSQL schema filtering, then tested on live cloud databases and found **2 more that unit tests missed**; added 12 tests and a verification report
- ML PoC: classified tables from metadata with a small local model, using a 21-class taxonomy and a ~370-table labelled set, reaching **75–80% on high-confidence predictions** (vs. ~5% random), which led to a human-in-the-loop design

---

### 🧩 Also built

| Project | What it is |
|---|---|
| 🔐 [**auth-server**](https://github.com/krishna12572/auth-server) | GraphQL auth in **Go**: JWT access + rotating refresh tokens, Postgres/Ent; refuses to start without a strong secret; CI |
| 🎓 [**OnTrack**](https://on-track-seven.vercel.app/) | AI academic planner that builds a 4-year course plan. **🥇 1st place, alliz × Code Chrysalis Hackathon 2026** |
| 🗄️ [**db-metadata-scanner**](https://github.com/krishna12572/db-metadata-scanner) | Scans PostgreSQL/MySQL schemas into JSON for data catalogs; no-setup SQLite demo |
| 👥 **TECH-BASE (PHP internship)** | Sub-leader of a 6-person team, all in Japanese. **🥇 1st place as a team** |

---

### 🛠️ Tech

<p>
  <img src="https://skillicons.dev/icons?i=py,go,postgres,mysql,js,ts,dart,flutter,docker,githubactions,cloudflare,git,linux" alt="Tech stack">
</p>

**AI:** LLM apps · RAG · LLM evaluation · Claude & Gemini APIs · local LLMs (Ollama) · Hugging Face<br>
**Data:** Snowflake · Databricks · Redshift · SQL Server
