<a id="english"></a>

<h1 align="center">Krishna Pandey</h1>

<p align="center"><b>English</b> | <a href="#japanese">日本語</a></p>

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
  CS @ <b>Temple University, Japan Campus</b> ('28) &nbsp;·&nbsp; Software Engineer Intern (long-term, Backend / Data Platform) @ <b>Quollio Technologies</b>
</p>

<br>

<table align="center">
  <tr>
    <td align="center" width="20%"><h2>93%</h2><sub>orders automated<br>(74% with rules alone)</sub></td>
    <td align="center" width="20%"><h2>0</h2><sub>silent errors<br>on a 104-email benchmark</sub></td>
    <td align="center" width="20%"><h2>288</h2><sub>popular npm packages<br>scanned, 0 false blocks</sub></td>
    <td align="center" width="20%"><h2>🥇 1st</h2><sub>alliz × Code Chrysalis<br>Hackathon 2026</sub></td>
    <td align="center" width="20%"><h2>3</h2><sub>engineering<br>internships</sub></td>
  </tr>
</table>

---

## 🚀 Featured work

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="https://github.com/krishna12572/order-email-to-sheets-demo"><img src="https://raw.githubusercontent.com/krishna12572/order-email-to-sheets-demo/main/docs/dashboard.png" alt="Order dashboard"></a>
      <h3>📨 <a href="https://github.com/krishna12572/order-email-to-sheets-demo">order-email-to-sheets</a></h3>
      Order emails → spreadsheet rows, with AI only where rules fail, and every AI answer checked by code.<br>
      ▶ <a href="https://youtu.be/w7d6C7DBz3E"><b>Watch the 1:39 demo</b></a><br><br>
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
Reads Japanese and English order emails and writes them to Google Sheets, running entirely inside the customer's own Google account. ▶ [Demo video (1:39)](https://youtu.be/w7d6C7DBz3E)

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

**Quollio Technologies** (data catalog SaaS), *Software Engineer Intern (long-term), Backend / Data Platform*, Aug 2026 – present

- Build the **metadata scanner**: Python connectors that collect schemas, tables and columns from customer databases (PostgreSQL, Snowflake, SQL Server, Databricks…)
- Fixed 5 bugs in PostgreSQL schema filtering, then tested on live cloud databases and found **2 more that unit tests had missed**; added 12 tests and a verification report
- ML PoC: tested whether a small local model can classify tables from metadata alone (zero-shot, ~20 categories). Found that the score gap between the top two predictions separates reliable from uncertain ones, which led to a human-in-the-loop design

**TECH-BASE**, *PHP Engineer Intern & Sub-leader*, May – Jun 2026: led stand-ups, reviews and reports for a 6-person team, all in Japanese. **🥇 1st place as a team.**

**Humongous Win**, *AI Development Intern*, May – Aug 2025: AI characters, generative music and AI game prototypes.

---

## 🧩 More projects

| Project | What it is |
|---|---|
| 🛡️ [**pkgsentry**](https://github.com/krishna12572/pkgsentry) | Catches malicious npm packages before install: install-hook tracing, release diffing and attack-chain correlation, as a CLI and GitHub Action. 0 false blocks on 288 popular packages. |
| 🔐 [**auth-server**](https://github.com/krishna12572/auth-server) | GraphQL auth in Go: JWT access + rotating refresh tokens, Postgres/Ent. Refuses to start without a strong secret; tests in CI. |
| 🗄️ [**db-metadata-scanner**](https://github.com/krishna12572/db-metadata-scanner) | Scans PostgreSQL/MySQL schemas (tables, columns, keys) into JSON for data catalogs, with a no-setup SQLite demo. |

---

## 🛠️ Tech

<p>
  <img src="https://skillicons.dev/icons?i=py,go,postgres,mysql,js,ts,dart,flutter,docker,githubactions,cloudflare,git,linux&perline=13" alt="Python, Go, PostgreSQL, MySQL, JavaScript, TypeScript, Dart, Flutter, Docker, GitHub Actions, Cloudflare, Git, Linux">
</p>

**AI** — LLM apps · RAG · LLM evaluation · Claude & Gemini APIs · local LLMs (Ollama) · Hugging Face<br>
**Data** — Snowflake · Databricks · Redshift · SQL Server · PostgreSQL · MySQL<br>
**Security** — npm supply-chain scanning · static analysis · SARIF / GitHub code scanning

---

<a id="japanese"></a>

<h1 align="center">日本語</h1>

<p align="center"><a href="#english">English</a> | <b>日本語</b></p>

<p align="center">
  <a href="https://www.linkedin.com/in/krishna-pandey-5b2205345/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:kp123pkl@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <img src="https://img.shields.io/badge/%E6%9D%B1%E4%BA%AC-%E6%B0%B8%E4%BD%8F%E8%80%85-BC002D?style=for-the-badge" alt="東京・永住者">
  <img src="https://img.shields.io/badge/%E8%8B%B1%E8%AA%9E-%E3%83%8D%E3%82%A4%E3%83%86%E3%82%A3%E3%83%96-1f6feb?style=for-the-badge" alt="英語：ネイティブ">
  <img src="https://img.shields.io/badge/%E6%97%A5%E6%9C%AC%E8%AA%9E-JLPT%20N1%20180%2F180-2ea043?style=for-the-badge" alt="日本語：JLPT N1 180/180">
</p>

<p align="center">
  <b>バックエンド · データ · AI活用</b><br>
  推測に頼らないAI機能を開発しています。<br><i>提案はAI、検証はコード、最終判断は人。</i>
</p>


<p align="center">
  <b>テンプル大学ジャパンキャンパス</b> コンピュータサイエンス専攻（2028年卒業見込み）&nbsp;·&nbsp; <b>株式会社Quollio Technologies</b> ソフトウェアエンジニア長期インターン（バックエンド／データ基盤）
</p>

<br>

<table align="center">
  <tr>
    <td align="center" width="20%"><h2>93%</h2><sub>注文の自動処理率<br>（ルールのみでは74%）</sub></td>
    <td align="center" width="20%"><h2>0件</h2><sub>誤登録<br>（104通の評価データ）</sub></td>
    <td align="center" width="20%"><h2>288件</h2><sub>人気npmパッケージで<br>誤ブロック0件</sub></td>
    <td align="center" width="20%"><h2>🥇 1位</h2><sub>alliz × Code Chrysalis<br>Hackathon 2026（チーム）</sub></td>
    <td align="center" width="20%"><h2>3社</h2><sub>エンジニア<br>インターン経験</sub></td>
  </tr>
</table>

---

## 🚀 主な制作物

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>📨 <a href="https://github.com/krishna12572/order-email-to-sheets-demo">受注メール自動転記ツール</a></h3>
      注文メールをスプレッドシートへ自動転記。ルールで読めないメールだけAIが読み取り、AIの答えはすべてコードが照合。<br>
      ▶ <a href="https://youtu.be/w7d6C7DBz3E"><b>デモ動画（1:39）</b></a><br><br>
      <code>Apps Script</code> <code>Claude</code> <code>Gemini</code> <code>Python</code>
    </td>
    <td width="33%" valign="top">
      <h3>🗾 <a href="https://main.okaeri-3m3.pages.dev/">おかえり · 旅友</a></h3>
      公開中の函館AI旅行コンシェルジュ。4人チームの主担当開発者。<br><br>
      <code>Flutter</code> <code>Cloudflare Workers</code> <code>RAG</code> <code>Claude API</code>
    </td>
    <td width="33%" valign="top">
      <h3>🎓 <a href="https://on-track-seven.vercel.app/">OnTrack</a></h3>
      チームプロジェクト：AI履修計画アシスタント（4年間のロードマップ、時間割、キャリア相談）。alliz × Code Chrysalis Hackathon 2026でチームとして<b>🥇 1位</b>を獲得。<br><br>
      <code>LLM</code> <code>Web</code>
    </td>
  </tr>
</table>

### 📨 受注メール自動転記ツール：AIが「気づかれない誤登録」をしない仕組み
日本語・英語の注文メールを読み取り、Googleスプレッドシートへ登録します。お客様自身のGoogleアカウント内だけで動作します。▶ [デモ動画（1:39）](https://youtu.be/w7d6C7DBz3E)

- **まずルール、次にAI：** LLM（Claude または Gemini）はルールで読めないメールだけに使用。AIは値を原文どおり書き出すだけで、日付の変換や「商品名・数量が本文に本当に書いてあるか」の照合はテスト済みのコードが行います。
- **効果を測定：** ラベル付きの104通で、ローカルの日本語モデル（ELYZA、Ollama経由）を使い、**自動処理率を74%から93%に改善、誤登録は0件**。LLMを呼んだのは38通だけ。評価の過程で、自分のルール側の気づかれないバグも発見しました。
- **製品として完成：** PDF注文書の読み取り（必ず人が確認）、商品マスタとの照合（商品コード・単価・金額）、通知、確認用ダッシュボード。**CIで65件のテスト。**

### 🗾 おかえり · 旅友：帰ったあとも続く旅
Progateハッカソンで始まり、MVP以降も開発を継続。主担当開発者として（58コミット中31件）、AI部分とバックエンド連携を担当しました。

- 函館の観光スポット・グルメ・交通の実データに基づいて回答するRAGチャット（Claude）。検索が不安定だった機能は、RAGからローカルデータに切り替え
- 音声入力・カメラ入力に対応し、全画面とAIの回答を**英語・中国語・韓国語**にも多言語化
- 旅行者の写真とメモから季節の手紙が届く「思い出ノート」、オフラインキャッシュ、多言語の緊急サポート機能

---

## 💼 職歴

**株式会社Quollio Technologies**（データカタログSaaS）、*ソフトウェアエンジニア長期インターン（バックエンド／データ基盤）*、2026年8月〜現在

- **メタデータスキャナー**の開発：お客様のデータベース（PostgreSQL、Snowflake、SQL Server、Databricks等）からスキーマ・テーブル・カラム情報を収集するPythonコネクタ
- PostgreSQLのスキーマ絞り込みで5件のバグを修正。さらに実際のクラウドDBで検証し、**単体テストでは見つからなかった2件**を追加で発見。テスト12件と検証レポートを追加
- 機械学習のPoC：メタデータだけからテーブルの種類を小型のローカルモデルで分類できるかを検証（ゼロショット、約20分類）。上位2候補のスコア差で信頼できる予測を見分けられることを示し、人の確認と組み合わせた設計を提案

**TECH-BASE**、*PHPエンジニアインターン・サブリーダー*、2026年5月〜6月：6人チームの朝会・レビュー・報告をすべて日本語で担当。**チームで🥇 1位を獲得。**

**Humongous Win**、*AI開発インターン*、2025年5月〜8月：AIキャラクター、生成音楽、AIゲームのプロトタイプ開発。

---

## 🧩 その他のプロジェクト

| プロジェクト | 内容 |
|---|---|
| 🛡️ [**pkgsentry**](https://github.com/krishna12572/pkgsentry) | インストール前に悪意のあるnpmパッケージを検出。インストールフックの追跡、リリース差分、攻撃パターンの相関分析を使用し、CLIとGitHub Actionで動作。人気パッケージ288件で誤ブロック0件。 |
| 🔐 [**auth-server**](https://github.com/krishna12572/auth-server) | Go製のGraphQL認証サーバー：JWTアクセストークン＋ローテーションするリフレッシュトークン、Postgres/Ent。安全な秘密鍵がないと起動しない設計、CIでテスト。 |
| 🗄️ [**db-metadata-scanner**](https://github.com/krishna12572/db-metadata-scanner) | PostgreSQL/MySQLのスキーマ（テーブル・カラム・キー）をデータカタログ用のJSONに変換。セットアップ不要のSQLiteデモ付き。 |

---

## 🛠️ 技術

<p>
  <img src="https://skillicons.dev/icons?i=py,go,postgres,mysql,js,ts,dart,flutter,docker,githubactions,cloudflare,git,linux&perline=13" alt="Python, Go, PostgreSQL, MySQL, JavaScript, TypeScript, Dart, Flutter, Docker, GitHub Actions, Cloudflare, Git, Linux">
</p>

**AI** — LLMアプリ · RAG · AIの精度評価 · Claude / Gemini API · ローカルLLM（Ollama） · Hugging Face<br>
**データ** — Snowflake · Databricks · Redshift · SQL Server · PostgreSQL · MySQL<br>
**セキュリティ** — npmサプライチェーンの検査 · 静的解析 · SARIF / GitHubコードスキャン
