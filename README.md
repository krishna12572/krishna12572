<h1 align="center">Krishna Pandey</h1>

<p align="center"><b>English</b> | <a href="https://github.com/krishna12572/krishna12572/blob/main/README.ja.md">日本語</a></p>

<p align="center">
  <b>Backend · Data · Applied AI</b><br>
  I build AI features that don't guess: <i>the model suggests, code verifies, and anything uncertain goes to a person.</i>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/krishna-pandey-5b2205345/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:kp123pkl@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <img src="https://img.shields.io/badge/Tokyo-Permanent%20resident-BC002D?style=for-the-badge" alt="Tokyo, permanent resident">
  <img src="https://img.shields.io/badge/English-Native-1f6feb?style=for-the-badge" alt="English: native">
  <img src="https://img.shields.io/badge/%E6%97%A5%E6%9C%AC%E8%AA%9E-JLPT%20N1%20180%2F180-2ea043?style=for-the-badge" alt="Japanese: JLPT N1 180/180">
</p>

<p align="center">
  CS @ <b>Temple University, Japan Campus</b> ('28) &nbsp;·&nbsp; Software Engineer Intern (Backend / Data Platform) @ <b>Quollio Technologies</b>
</p>

<br>

<table align="center">
  <tr>
    <td align="center" width="20%"><h2>93%</h2><sub>orders automated<br>(74% with rules alone)</sub></td>
    <td align="center" width="20%"><h2>0</h2><sub>silent errors<br>on a 104-email benchmark</sub></td>
    <td align="center" width="20%"><h2>75–80%</h2><sub>accuracy on confident<br>table classifications</sub></td>
    <td align="center" width="20%"><h2>🥇 1st</h2><sub>alliz × Code Chrysalis<br>Hackathon 2026</sub></td>
    <td align="center" width="20%"><h2>3</h2><sub>engineering<br>internships</sub></td>
  </tr>
</table>

---

## 🚀 Featured work

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="https://github.com/krishna12572/order-email-to-sheets"><img src="https://raw.githubusercontent.com/krishna12572/order-email-to-sheets/main/docs/dashboard.png" alt="Order dashboard"></a>
      <h3>📨 <a href="https://github.com/krishna12572/order-email-to-sheets">order-email-to-sheets</a></h3>
      Order emails → spreadsheet rows, with AI only where rules fail, and every AI answer checked by code.<br>
      ▶ <a href="https://youtu.be/X54GHKIGAhM"><b>Watch the 1:39 demo</b></a><br><br>
      <code>Apps Script</code> <code>Claude</code> <code>Gemini</code> <code>Python</code>
    </td>
    <td width="33%" valign="top">
      <a href="https://main.okaeri-3m3.pages.dev/"><img src="okaeri.png" alt="Okaeri: Hakodate AI concierge"></a>
      <h3>🗾 <a href="https://main.okaeri-3m3.pages.dev/">おかえり · 旅友</a></h3>
      Live AI travel concierge for Hakodate. Primary developer on a team of 4.<br><br>
      <code>Flutter</code> <code>Cloudflare Workers</code> <code>RAG</code> <code>Claude API</code>
    </td>
    <td width="33%" valign="top">
      <a href="https://on-track-seven.vercel.app/"><img src="ontrack.png" alt="OnTrack: AI degree planning"></a>
      <h3>🎓 <a href="https://on-track-seven.vercel.app/">OnTrack</a></h3>
      Team project: AI degree planner (4-year roadmap, scheduling, career advice). Our team won <b>🥇 1st place</b> at the alliz × Code Chrysalis Hackathon 2026.<br><br>
      <code>LLM</code> <code>Web</code>
    </td>
  </tr>
</table>

### 📨 order-email-to-sheets: AI that can't silently get an order wrong
Reads Japanese and English order emails and writes them to Google Sheets, running entirely inside the customer's own Google account. ▶ [Demo video (1:39)](https://youtu.be/X54GHKIGAhM)

- **Rules first, then AI:** an LLM (Claude or Gemini) is used only for emails the rules can't read. It copies values as written; tested code converts dates and checks that every product and quantity really appears in the email.
- **Measured:** on 104 labelled emails with a local Japanese model (ELYZA via Ollama), automation rose from **74% to 93% with 0 silent errors**, calling the LLM on only 38 emails. The benchmark also caught a silent bug in my own rule parser.
- **A complete product:** PDF order forms (always human-reviewed), product-master matching with codes, prices and totals, alerts, and a review dashboard. **65 tests in CI.**

### 🗾 おかえり · 旅友: a trip that continues after you go home
Started at the Progate Hackathon and developed well past the MVP. I was primary developer (31 of 58 commits) and owned the AI layer and backend integration.

- RAG chat whose Claude answers are grounded in real Hakodate spot, food and transit data; I moved one feature from RAG to local data after retrieval proved unreliable for it
- Voice and camera input, and every screen and AI answer in **English, Chinese and Korean**
- Memory notebook that turns travelers' photos and notes into seasonal letters, plus offline caching and a multilingual SOS feature

---

## 💼 Experience

**Quollio Technologies** (data catalog SaaS), *Software Engineer Intern, Backend / Data Platform*, Aug 2026 – present

- Build the **metadata scanner**: Python connectors that collect schemas, tables and columns from customer databases (PostgreSQL, Snowflake, SQL Server, Databricks…)
- Fixed 5 bugs in PostgreSQL schema filtering, then tested on live cloud databases and found **2 more that unit tests had missed**; added 12 tests and a verification report
- ML PoC: classified tables from metadata alone with a small local model (21-class taxonomy, ~370 labelled tables), reaching **75–80% accuracy on high-confidence predictions** vs. ~5% random, which led to a human-in-the-loop design

**TECH-BASE**, *PHP Engineer Intern & Sub-leader*, May – Jun 2026: led stand-ups, reviews and reports for a 6-person team, all in Japanese. **🥇 1st place as a team.**

**Humongous Win**, *AI Development Intern*, May – Aug 2025: AI characters, generative music and AI game prototypes.

---

## 🧩 More projects

| Project | What it is |
|---|---|
| 🔐 [**auth-server**](https://github.com/krishna12572/auth-server) | GraphQL auth in Go: JWT access + rotating refresh tokens, Postgres/Ent. Refuses to start without a strong secret; tests in CI. |
| 🗄️ [**db-metadata-scanner**](https://github.com/krishna12572/db-metadata-scanner) | Scans PostgreSQL/MySQL schemas (tables, columns, keys) into JSON for data catalogs, with a no-setup SQLite demo. |

---

## 🛠️ Tech

<p>
  <img src="https://skillicons.dev/icons?i=py,go,postgres,mysql,js,ts,dart,flutter,docker,githubactions,cloudflare,git,linux&perline=13" alt="Python, Go, PostgreSQL, MySQL, JavaScript, TypeScript, Dart, Flutter, Docker, GitHub Actions, Cloudflare, Git, Linux">
</p>

**AI** — LLM apps · RAG · LLM evaluation · Claude & Gemini APIs · local LLMs (Ollama) · Hugging Face<br>
**Data** — Snowflake · Databricks · Redshift · SQL Server · PostgreSQL · MySQL
