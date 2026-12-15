## Krishna Pandey

I build backend and data systems, and AI features that don't guess: models suggest, code checks, and anything uncertain goes to a person. I'm a computer science student at Temple University, Japan Campus (class of 2028), and a software engineer intern (backend / data platform) at Quollio Technologies. I work in English (native) and Japanese (JLPT N1, 180/180), and I'm a permanent resident of Japan.

[LinkedIn](https://www.linkedin.com/in/krishna-pandey-5b2205345/) · kp123pkl@gmail.com

### Start here

[**order-email-to-sheets**](https://github.com/krishna12572/order-email-to-sheets) turns Japanese and English order emails in Gmail into rows in Google Sheets, running entirely inside the customer's own Google account. Rules read the labeled emails. Only what the rules can't read goes to an LLM (Claude or Gemini), and the LLM copies values as written while tested code converts dates and checks that every product and quantity really appears in the email. PDF order forms are read by AI but always sent to a person for review. I benchmarked the design on 104 labeled emails with a local Japanese model (ELYZA, via Ollama): automation rose from 74% (rules only) to 93% (hybrid) with **0 silent errors**, calling the LLM on only 38 of the 104 emails. The benchmark also exposed a bug in my own rule parser that silently dropped items. 65 tests run in CI on every push.

[**おかえり (Okaeri)**](https://main.okaeri-3m3.pages.dev/) is a live AI travel concierge for Hakodate, built by a team of 4 at the Progate Hackathon and developed well past the MVP. I was the primary developer (31 of 58 commits) and owned the AI layer and backend integration: RAG chat whose Claude answers are grounded in real local spot, food and transit data, a move from remote RAG to local data for one feature after retrieval proved unreliable for it, and full localization of every screen and AI answer into English, Chinese and Korean.

### At work

At **Quollio Technologies** (data catalog SaaS), I work on the metadata scanner: Python connectors that connect to customer databases and collect schemas, tables and columns. I fixed 5 bugs in the PostgreSQL connector's schema filtering, then tested against live cloud databases and found 2 more that unit tests had missed; I added 12 unit tests and a verification report. I also ran an ML PoC classifying tables from metadata alone with a small local model: I designed a 21-class taxonomy and a labeled set of about 370 tables, and reached 75–80% accuracy on high-confidence predictions (vs. about 5% random), which led to a human-in-the-loop proposal.

### Also built

- [**auth-server**](https://github.com/krishna12572/auth-server): GraphQL authentication in Go with JWT access tokens and rotating refresh tokens (Postgres, Ent). The server refuses to start without a strong secret, and tests run in CI.
- [**OnTrack**](https://on-track-seven.vercel.app/): an AI academic planner that builds a 4-year course plan and career roadmap. 1st place at the alliz × Code Chrysalis Hackathon 2026.
- [**db-metadata-scanner**](https://github.com/krishna12572/db-metadata-scanner): scans PostgreSQL and MySQL schemas (tables, columns, keys) into JSON for data catalogs, with a no-setup SQLite demo.
- **TECH-BASE PHP internship**: sub-leader of a 6-person team, running stand-ups, reviews and reports in Japanese. 1st place as a team.
