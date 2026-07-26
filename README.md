<h1 align="center">Hi 👋, I'm Harsh Raj</h1>

<h2>👨‍🎓 About Me</h2>

<p>
🎓 <b>B.Tech in Computer Science Engineering</b> — IIIT Sri City<br/>
🏫 Bengaluru, India
</p>

<p>
I build reliable backend systems and the data models behind them, with a focus on correctness,
performance, and maintainability. My work spans <b>production backend engineering</b> and
<b>computer architecture research</b> — from APIs and databases down to caches and memory systems.
</p>

<ul>
  <li>First-author paper under review at <b>HiPC 2026</b> on coherence-aware cache replacement</li>
  <li>Production backend work on payments, ordering, and data integrity</li>
  <li>Interested in low-latency systems, performance engineering, and infrastructure</li>
</ul>

<hr/>

<p align="center">
  <img src="assets/Screenshot%202026-02-01%20224758.png" alt="Hello, nice to meet you" width="900"/>
</p>

<h2>💼 Experience</h2>

<h3>Software Engineering Intern — Caterworld <sub>(Apr 2026 – Aug 2026)</sub></h3>

<p>
B2B/B2C catering marketplace — NestJS/PostgreSQL API, React web client, internal admin console.
</p>

<ul>
  <li>Built a new B2B bulk-order vertical end to end — catalogue, order lifecycle with stage-based
      refunds, and multi-caterer quoting — now live with <b>15 national brand caterers</b></li>
  <li>Abstracted two payment gateways (Razorpay, Pine Labs) behind a single <code>IPaymentGateway</code>
      interface with adapter and factory, so callers select a provider per transaction</li>
  <li>Closed a coupon double-spend path by moving redemption to payment-success, and replaced live
      <code>COUNT</code> queries with a partially-indexed audit table as the source of truth</li>
  <li>Converted bulk import from row-by-row inserts to batched upserts and fixed an OOM from
      preloading entire lookup tables</li>
</ul>

<hr/>

<h2>📌 Featured Projects</h2>

<h3>🧠 <a href="https://github.com/HarshRaj797864/COALESCE-Hashed-Perceptron-Cache-Replacement-Policy">
COALESCE — Coherence-Aware Perceptron Cache Replacement
</a> <sub>· first author · under review, HiPC 2026</sub></h3>

<p>
Learned last-level-cache replacement policies are evaluated almost entirely on workloads where cores
share capacity but never share data. I extended <b>ChampSim</b> with a shared-virtual-memory overlay to
remove that limitation, then tested whether the state of the art survives genuine multithreaded sharing.
</p>

<ul>
  <li><b>The state of the art does not transfer:</b> Mockingjay finishes last on three of four
      PARSEC/SPLASH-3 workloads (up to 48% behind SRRIP); Hawkeye falls behind plain LRU on two</li>
  <li><b>COALESCE</b> — a hashed-perceptron policy over program counter, MESI coherence state, and
      sharer count: <b>9.7% geomean speedup over LRU</b>, roughly halving LLC MPKI on canneal
      (12.9 vs 24.1–30.9), within a ~44 KB budget (~2% of a 2 MB LLC)</li>
  <li>Ablation and bias sweep show the gain comes from coherence-state retention rather than the
      perceptron itself — and characterise the three workload conditions where it doesn't help</li>
</ul>

<h3>📈 <a href="https://github.com/HarshRaj797864/stockTicker">StockTicker</a></h3>

<p>
A stock watchlist platform built as a study in service boundaries: three independent processes, a
message bus between them, and a container setup that runs the same shape locally and in production.
</p>

<ul>
  <li>Auth, main API, and a market-data worker as separate services over shared Postgres via Prisma;
      the polling worker is isolated so feed latency never blocks the request path</li>
  <li>Redis Pub/Sub fanned into per-symbol Socket.io rooms — fire-and-forget chosen over a durable
      queue because a stale tick is superseded rather than retried</li>
  <li>Multi-stage, non-root Docker images with migration-gated startup, deployed to Azure Container Apps</li>
</ul>

<h3>🗂️ <a href="https://github.com/IIIT-Sricity-FSD-2024-2028/39_endur">Endur</a> <sub>· team project</sub></h3>

<p>
A continuous feedback and performance review system for academic institutions, replacing
end-of-semester forms that stall around 30% participation and get distorted by grades already being out.
</p>

<ul>
  <li>Short feedback cycles through the semester so faculty can act on feedback from the batch that gave it</li>
  <li>Five roles with conflict rules enforced — faculty self-reflect before seeing feedback; heads of
      department can't review their own performance</li>
  <li>Anonymity, immutability of finalised reports, and dean-readable audit logs that never expose identity</li>
</ul>

<hr/>

<h2>🛠️ Technical Skillset</h2>

<h3>💻 Programming Languages</h3>
<p>
  <img src="https://skillicons.dev/icons?i=cpp,c,python,ts,js,bash" />
</p>

<h3>🌐 Backend</h3>
<p>
  <img src="https://skillicons.dev/icons?i=nodejs,nestjs,express,react,tailwind" />
</p>

<h3>🗄️ Databases & Messaging</h3>
<p>
  <img src="https://skillicons.dev/icons?i=postgresql,mysql,redis,prisma" />
</p>

<h3>🧰 Systems, Cloud & DevOps</h3>
<p>
  <img src="https://skillicons.dev/icons?i=linux,docker,aws,azure,git,github" />
</p>

<p><i>Also: ChampSim, Intel Pin, GDB, TypeORM, BullMQ, Socket.io, GitHub Actions, Vitest, Jest</i></p>

<hr/>

<h2>🌱 Currently Learning</h2>

<ul>
  <li>Distributed systems and microservices architecture</li>
  <li>Kubernetes and infrastructure-as-code</li>
  <li>Performance engineering — profiling, benchmarking methodology, low-latency design</li>
</ul>

<hr/>

<h2>🌐 Connect With Me</h2>

<p align="center">
  <a href="https://harshrajx.netlify.app/">
    <img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=google-chrome&logoColor=white" />
  </a>
  <a href="https://linkedin.com/in/harshrajx">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin" />
  </a>
  <a href="mailto:rajharsh797864@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" />
  </a>
  <a href="https://leetcode.com/u/harshrajx/">
    <img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" />
  </a>
  <a href="https://codeforces.com/profile/itsHarsh2006">
    <img src="https://img.shields.io/badge/Codeforces-1F8ACB?style=for-the-badge&logo=codeforces&logoColor=white" />
  </a>
</p>

<hr/>

<p align="center">
  <img src="assets/mario.gif" alt="Mario Animation" width="600"/>
</p>

<hr/>

<p align="center">
  <i>Focused on building systems where performance, correctness, and clarity come first.</i>
</p>
