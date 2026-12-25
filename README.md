# theGoddo

<!-- markdownlint-disable MD033 MD013 -->
<div align="center">

<img src="https://raw.githubusercontent.com/thegoddo/thegoddo/main/assets/crew.png" alt="Strawhat crew art" width="25%" align="right" />
<img src="https://readme-typing-svg.demolab.com?font=Inconsolata&weight=600&size=30&duration=3500&pause=1000&color=A7A459&center=true&vCenter=true&width=760&height=60&lines=Hello+hello%2C+I%27m+theGoddo;Backend+%2B+AI+engineer;APIs%2C+pipelines%2C+agents%2C+interpreters;Tech+goblin+and+strawhat+crew+wannabe+%E2%9C%A9" alt="Hello hello, I'm theGoddo. Backend + AI engineer. APIs, pipelines, agents, interpreters. Tech goblin and strawhat crew wannabe." width="70%" />

<p>
  <a href="https://thegoddo.me/"><img src="https://img.shields.io/badge/Portfolio-thegoddo.me-A7A459?style=for-the-badge&logoColor=white" alt="Portfolio: thegoddo.me" /></a>
  <a href="https://www.linkedin.com/in/thegoddo"><img src="https://img.shields.io/badge/LinkedIn-thegoddo-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn: thegoddo" /></a>
  <a href="mailto:biswajitshaw220@gmail.com"><img src="https://img.shields.io/badge/Email-Say_hi-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

<pre>
    💼 SDE @ Figital Labs • Open to new roles
    💻 System programming languages • Web Dev
    📖 Software architecture • Cyber Security
    🎮 Music • Games • Anime • Code • Art • One Piece
    🐾 Sheru 🐶 • samosa & biryani & litti - chokha 😋🍴
</pre>

<br clear="right" />
</div>

I build backend services and the AI systems that run on them: log pipelines that find root causes, code search over real repos, gateways with rate limiting and circuit breaking. I also like knowing how things work all the way down, so I write the low-level pieces too (interpreters, emulators, servers). **I am open to backend and AI engineering roles. [Get in touch](mailto:biswajitshaw220@gmail.com).**

At work I built an MCP server for an HRMS app, so AI agents and tools can look up holidays, assigned tasks and more.

I also worked on LLM evals for a Gemini model upgrade: unit tests that checked the answers our prompts produced, and human review to refine the prompts.

---

## 🚀 Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### 🔎 [AI Incident Investigator](https://github.com/thegoddo/ai_incident_investigator)

Takes uploaded or streamed logs, spots misbehaving services, groups related errors into incidents and finds the likely root cause.

📈 Catches **80%** of subtle faults at a 0.1% false-alarm rate, beating z-scores (73%) and Isolation Forest (3%) on 280 injected faults

`FastAPI` `LangGraph` `Kafka` `PostgreSQL` `Redis` `Next.js`

<a href="https://ai-incident-investigator-rho.vercel.app"><img src="https://img.shields.io/badge/Live_demo-Vercel-000000?style=flat-square&logo=vercel&logoColor=white" alt="Live demo" /></a>

</td>
<td width="50%" valign="top">

### 🧠 [AI Code Intelligence](https://github.com/thegoddo/ai_code_intelligense)

Indexes a GitHub repo to answer questions about it, flag likely bugs and review pull requests.

🐛 Found **7 of 7** planted bugs with no false alarms; right code in the top 10 for 10 of 11 questions

`FastAPI` `Gemini` `pgvector` `Tree-sitter`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🚚 [Dispatch Load Balancer](https://github.com/thegoddo/dispatch_load_balancer)

REST API that assigns delivery orders to vehicles: high priority first, never over capacity, nearest vehicle by Haversine distance.

⚡ Plans **20,000 orders across 200 vehicles** in under 5 seconds

`Java` `Spring Boot` `Docker`

</td>
<td width="50%" valign="top">

### 🛡️ [Reactive Gateway](https://github.com/thegoddo/reactive_gateway)

Non-blocking API gateway with Redis-backed rate limiting and circuit breaking in front of microservices.

🔌 Trips when half of the last 20 requests fail, then serves a fallback for 15 s instead of cascading

`Spring Cloud Gateway` `WebFlux` `Resilience4j` `Redis`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📑 [DocuTrace](https://github.com/thegoddo/DocuTrace)

Answers "what are the payment terms?" for a supplier, citing the exact source lines, from a document feed that sends duplicates, arrives out of order and withdraws documents.

🧾 Says `conflicting_evidence` instead of guessing; stale revisions never overwrite newer ones, and tenants and roles never see each other's data

`FastAPI` `SQLAlchemy` `Neon Postgres` `PyJWT` `Docker`

<a href="https://docutrace-758n.onrender.com/docs"><img src="https://img.shields.io/badge/Live_API-Swagger-85EA2D?style=flat-square&logo=swagger&logoColor=black" alt="Live API docs" /></a>

</td>
<td width="50%" valign="top">

### 🎭 [Shakespeare GPT](https://github.com/thegoddo/shakespeare-gpt)

A character-level GPT I built from scratch and trained on Tiny Shakespeare, served as a chat app. The model runs in your browser, in a Web Worker, from a TypeScript port of the PyTorch code.

🧪 Validation loss **1.657** nats/char; 3.3 MB of weights, no GPU or Python server needed ([training code](https://github.com/thegoddo/neetcode-gpt))

`PyTorch` `TypeScript` `Next.js` `Neon Postgres`

<a href="https://frontend-nu-eight-40.vercel.app"><img src="https://img.shields.io/badge/Live_demo-Vercel-000000?style=flat-square&logo=vercel&logoColor=white" alt="Live demo" /></a>

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### 🗣️ [Conversella](https://github.com/thegoddo/Conversella)

Practice English, job interviews or US pronunciation out loud with a Live2D character who answers and lip-syncs in real time, then get a written report. No backend: the browser talks to Gemini directly, on your own key.

🎯 Every mistake in a report must quote what you said; code checks the quote and drops the ones the model made up

`TypeScript` `Next.js` `Gemini Live` `WebSockets` `Web Audio` `Live2D`

<a href="https://conversella.thegoddo.workers.dev"><img src="https://img.shields.io/badge/Live_demo-Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Live demo" /></a>

</td>
</tr>
</table>

### 🌍 Open Source

- **[React Compiler](https://github.com/react/react/pull/38549)** (merged): fixed compiled components crashing when a file declares its own `Symbol`, in both the TypeScript and Rust compilers
- **[Model Context Protocol](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/3687)** (open, co-author): makes the draft JSON Schema accept decimals and `null` in `JSONValue`, and adds the missing `InvalidRequestError` example in the schema reference

### 🔧 Under the Hood

Things I build to learn how stuff actually works:

- **[clox](https://github.com/thegoddo/clox)**: bytecode VM interpreter in C, and **[jlox](https://github.com/thegoddo/jlox)**: tree-walk interpreter in Java (*Crafting Interpreters*)
- **[Chip-8](https://github.com/thegoddo/chip_8)**: CHIP-8 emulator in C++11 with SDL2
- **[http-server](https://github.com/thegoddo/http-server)**: HTTP server in pure C
- **[Mocker](https://github.com/thegoddo/mocker)**: tiny Docker-like container runtime in Bash
- **[rm](https://github.com/thegoddo/rm)**: `rm` written in pure assembly
- **[Download Manager](https://github.com/thegoddo/java-download-man-cli)**: multithreaded download manager CLI in Java

### 🧩 More Projects

- **[Pathfinding Visualizer](https://github.com/thegoddo/pathfinding-visualizer)** ([live](https://pathfinding-visualizer-nine-psi.vercel.app)): A\*, Dijkstra and SSSP animated on real OpenStreetMap roads of Bhopal
- **[NetWatch](https://github.com/thegoddo/NETWATCH)**: live 3D globe of DDoS attacks around the world, fed by Cloudflare Radar
- **BaatCheet** ([frontend](https://github.com/thegoddo/frontend) · [backend](https://github.com/thegoddo/backend)): real-time chat with typing indicators, OTP email verification, media and location sharing
- **[Finance Backend](https://github.com/thegoddo/finance_backend)**: financial records API with role-based access, dashboard analytics and Swagger docs
- **[ImageKit](https://github.com/thegoddo/imagekit)**: background removal and upscaling that run in the browser, so images never leave your machine

---

## 🛠️ Languages & Tools

<p align="center">
  <img src="https://skillicons.dev/icons?i=c,cpp,java,rust,js,ts,python,react,nextjs,nodejs,express&perline=11" alt="C, C++, Java, Rust, JavaScript, TypeScript, Python, React, Next.js, Node.js, Express" />
  <br>
  <img src="https://skillicons.dev/icons?i=spring,fastapi,postgres,mysql,mongodb,redis,prisma,docker,linux,bash,git&perline=11" alt="Spring, FastAPI, PostgreSQL, MySQL, MongoDB, Redis, Prisma, Docker, Linux, Bash, Git" />
</p>

---

## 🐍 Contribution Snake

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/thegoddo/thegoddo/output/github-contribution-grid-snake-dark.svg" />
    <img src="https://raw.githubusercontent.com/thegoddo/thegoddo/output/github-contribution-grid-snake.svg" alt="GitHub contribution snake animation" />
  </picture>
</p>

---

<div align="center">
<img src="https://raw.githubusercontent.com/thegoddo/thegoddo/main/assets/hat.png" alt="Straw hat icon" height="40" />
</div>
<!-- markdownlint-enable MD033 MD013 -->
