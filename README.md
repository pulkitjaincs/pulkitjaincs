<!-- HERO BANNER (ADAPTIVE DARK / LIGHT) -->
<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,55:132238,100:1F6FEB&height=210&section=header&text=Pulkit%20Jain&fontSize=56&fontColor=F0F6FC&fontAlignY=38&desc=Backend%20%26%20Full-Stack%20Engineer%20%E2%80%A2%20Systems%20%26%20Algorithms&descSize=16&descColor=8B949E&descAlignY=60&animation=fadeIn" />
    <source media="(prefers-color-scheme: light)" srcset="https://capsule-render.vercel.app/api?type=waving&color=0:0969DA,60:1F6FEB,100:54AEFF&height=210&section=header&text=Pulkit%20Jain&fontSize=56&fontColor=FFFFFF&fontAlignY=38&desc=Backend%20%26%20Full-Stack%20Engineer%20%E2%80%A2%20Systems%20%26%20Algorithms&descSize=16&descColor=DDF4FF&descAlignY=60&animation=fadeIn" />
    <img width="100%" alt="Pulkit Jain — Backend & Full-Stack Engineer" src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,55:132238,100:1F6FEB&height=210&section=header&text=Pulkit%20Jain&fontSize=56&fontColor=F0F6FC&fontAlignY=38&desc=Backend%20%26%20Full-Stack%20Engineer%20%E2%80%A2%20Systems%20%26%20Algorithms&descSize=16&descColor=8B949E&descAlignY=60&animation=fadeIn" />
  </picture>

  <p>
    <a href="https://linkedin.com/in/pulkitjaincs">
      <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge" alt="LinkedIn" />
    </a>
    <a href="https://leetcode.com/u/pulkitjaincse">
      <img src="https://img.shields.io/badge/LeetCode-Guardian_2336-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode Guardian 2336" />
    </a>
    <a href="https://codeforces.com/profile/pulkitjaincs">
      <img src="https://img.shields.io/badge/Codeforces-Expert_1682-1F8ACB?style=for-the-badge&logo=codeforces&logoColor=white" alt="Codeforces Expert 1682" />
    </a>
    <a href="mailto:pulkitjain.cse@gmail.com">
      <img src="https://img.shields.io/badge/Email-pulkitjain.cse%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
    </a>
  </p>

  <p>
    B.Tech CSE '27 @ <strong>JECRC University</strong> · Jaipur, India · Building <strong>type-safe APIs</strong>, <strong>async worker pipelines</strong>, and <strong>resilient web applications</strong>.
  </p>
</div>

<br/>

<!-- 4-COLUMN METRICS BENTO -->
<table width="100%">
  <tr>
    <td width="25%" align="center">
      <h2><code>2336</code></h2>
      <strong>LeetCode Guardian</strong><br/>
      <sub>Top 0.45% Global</sub>
    </td>
    <td width="25%" align="center">
      <h2><code>1682</code></h2>
      <strong>Codeforces Expert</strong><br/>
      <sub>Top 9% · Best #139</sub>
    </td>
    <td width="25%" align="center">
      <h2><code>800+</code></h2>
      <strong>DSA Solved</strong><br/>
      <sub>Graphs · DP · Trees · DSU</sub>
    </td>
    <td width="25%" align="center">
      <h2><code>SIH</code></h2>
      <strong>National Finalist</strong><br/>
      <sub>DevCrest.ju Lead (600+)</sub>
    </td>
  </tr>
</table>

<br/>

<!-- FLAGSHIP ENGINEERING SHOWCASE (2-COL GRID + SPOTLIGHT ROW) -->
<h2>Selected Systems</h2>

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h3>⚙️ AlgoForge</h3>
      <p>
        <em>DSA Interview Prep &amp; Spaced-Repetition Studio</em><br/>
        <a href="https://algoforge-gules.vercel.app/"><strong>Live Demo ↗</strong></a> &nbsp;·&nbsp;
        <a href="https://github.com/pulkitjaincs/AlgoForge"><strong>GitHub ↗</strong></a>
      </p>
      <p>
        <code>TypeScript</code> <code>React 19</code> <code>Express 5</code> <code>PostgreSQL 16</code> <code>Prisma 7</code> <code>Redis 7</code> <code>BullMQ</code> <code>Docker</code>
      </p>
      <ul>
        <li><strong>Contracts:</strong> Turborepo (<code>pnpm</code>) monorepo sharing <code>Zod v4</code> schemas across Express 5 and React 19 + Vite 7.</li>
        <li><strong>SQL Engine:</strong> PostgreSQL CTE analytics, <code>DATE_TRUNC</code> heatmaps, and partial <code>deletedAt IS NULL</code> indexes (<code>0.056 ms</code> indexed review plan on <code>2,000</code> seeded rows).</li>
        <li><strong>Async &amp; SSE:</strong> Redis tag-invalidated cache-aside, 2 BullMQ queues (<code>sync-queue</code>, <code>jobs-queue</code>), and Redis Pub/Sub SSE with <code>Last-Event-ID</code> 5m replay.</li>
        <li><strong>Security &amp; QA:</strong> Token family replay detection (<code>$transaction</code>), <code>csrf-csrf</code>, <code>Idempotency-Key</code>, <code>409</code> OCC; <code>24</code> Vitest suites (<code>129</code> tests), live PG/Redis integration tests (<code>3/3</code>), Playwright CI.</li>
      </ul>
      <details>
        <summary>Architecture &amp; Resilience Notes</summary>
        <ul>
          <li><strong>Free-Tier Resilience:</strong> Vercel same-origin <code>/api</code> rewrite proxy, hover/focus backend prewarming, single-flight Axios <code>401</code>/CSRF mutexes, and in-memory fallbacks when Redis is offline.</li>
          <li><strong>Practice &amp; Sync:</strong> Virtualized sheet (<code>@tanstack/react-virtual</code>), SM-2 scheduler + 14-day forecast, LeetCode/Codeforces/AtCoder/GitHub sync, and Gemini JSON pipelines (<code>CODE_LEAK_REGEX</code> guard) with deterministic fallbacks.</li>
        </ul>
      </details>
    </td>
    <td width="50%" valign="top">
      <h3>⚓ SkillAnchor</h3>
      <p>
        <em>Blue-Collar Workforce Recruitment Marketplace</em><br/>
        <a href="https://skillanchor-frontend-one.vercel.app/"><strong>Live Demo ↗</strong></a> &nbsp;·&nbsp;
        <a href="https://github.com/pulkitjaincs/SkillAnchor"><strong>GitHub ↗</strong></a>
      </p>
      <p>
        <code>Next.js 16</code> <code>TypeScript</code> <code>Express 5</code> <code>MongoDB</code> <code>Mongoose 9</code> <code>Redis 7</code> <code>BullMQ</code> <code>AWS S3</code> <code>Docker</code>
      </p>
      <ul>
        <li><strong>Decoupled Stack:</strong> Next.js 16 App Router (React Compiler, same-origin <code>/api/v1</code> proxy, <code>proxy.ts</code> guard) backed by an Express 5 ESM API.</li>
        <li><strong>Auth &amp; Security:</strong> Email/password + Redis 6-digit OTP (5-attempt lockout), <code>HttpOnly</code> / <code>SameSite=strict</code> JWT cookies, <code>Zod v4</code> validation, and Redis rate limiting.</li>
        <li><strong>ACID Hiring:</strong> MongoDB Replica Set transactions for apply/withdraw plus a standalone BullMQ <code>hired-worker</code> creating immutable employer-verified <code>WorkExperience</code> records.</li>
        <li><strong>Search &amp; QA:</strong> 7-field <code>$text</code> + compound indexes, <code>.lean()</code> cursor pagination, <code>react-virtuoso</code> lists, S3 pre-signed URLs (<code>0.5 MB</code> / MIME whitelist), and <code>28</code> Vitest suites (<code>14</code> <code>MongoMemoryReplSet</code> + <code>14</code> RTL).</li>
      </ul>
      <details>
        <summary>Architecture &amp; Caching Notes</summary>
        <ul>
          <li><strong>Caching &amp; Media:</strong> Redis cache-aside with Set-based tag invalidation across job listings, applicants, profiles, and private S3 avatar keys resolved to short-lived read URLs outside cache.</li>
          <li><strong>UI &amp; CI:</strong> TanStack Query <code>onMutate</code> optimistic rollbacks, multi-stage Docker Compose (<code>client</code>, <code>server</code>, <code>worker</code>), and GitHub Actions CI with <code>mongo:7</code> + <code>redis:7</code> services.</li>
        </ul>
      </details>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <strong>🏨 StayZa — Full-Stack Hotel Booking Engine</strong> &nbsp;·&nbsp;
      <a href="https://stayza-phi-pearl.vercel.app/"><strong>Live Demo ↗</strong></a> &nbsp;·&nbsp;
      <a href="https://github.com/pulkitjaincs/Stayza"><strong>GitHub ↗</strong></a> &nbsp;·&nbsp;
      <code>React</code> <code>Express</code> <code>MongoDB</code> <code>Vite</code><br/>
      <sub>Full-stack hotel search and booking platform featuring a custom glassmorphism interface, compound database indexing, gzip compression, and dark mode support.</sub>
    </td>
  </tr>
</table>

<br/>

<!-- TECH STACK ICON DOCK (ADAPTIVE DARK / LIGHT) -->
<h2>Tech Stack</h2>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=ts,js,cpp,java,py,postgres,mongodb,redis,prisma,nodejs,express,react,nextjs,tailwind,vite,docker,aws,gcp,vitest,githubactions&perline=10&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=ts,js,cpp,java,py,postgres,mongodb,redis,prisma,nodejs,express,react,nextjs,tailwind,vite,docker,aws,gcp,vitest,githubactions&perline=10&theme=light" />
    <img src="https://skillicons.dev/icons?i=ts,js,cpp,java,py,postgres,mongodb,redis,prisma,nodejs,express,react,nextjs,tailwind,vite,docker,aws,gcp,vitest,githubactions&perline=10&theme=dark" alt="Tech Stack Icons" />
  </picture>
  <p>
    <sub>
      <code>C++</code> · <code>Java</code> · <code>Python</code> · <code>TypeScript</code> · <code>SQL</code> · <code>React 19</code> · <code>Next.js 16</code> · <code>Express 5</code> · <code>Zod</code> · <code>PostgreSQL</code> · <code>MongoDB</code> · <code>Redis</code> · <code>Prisma</code> · <code>Mongoose</code> · <code>BullMQ</code> · <code>SSE</code> · <code>AWS S3</code> · <code>Docker</code> · <code>GCP</code> · <code>Vitest</code> · <code>Playwright</code>
    </sub>
  </p>
</div>

<br/>

<!-- BACKGROUND, EXPERIENCE & CREDENTIALS -->
<h2>Background &amp; Recognition</h2>

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <strong>Experience &amp; Education</strong>
      <ul>
        <li><strong>Freelance Full-Stack Developer</strong> (<code>Mar 2026 – Present</code>) — Built and shipped production Next.js web platforms with ISR, custom domain routing, and automated GitHub Actions CI/CD.</li>
        <li><strong>JECRC University, Jaipur</strong> (<code>2023 – 2027</code>) — B.Tech in Computer Science &amp; Engineering.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <strong>Leadership &amp; Certifications</strong>
      <ul>
        <li><strong>Smart India Hackathon National Finalist</strong> — Led a 6-member engineering team (top 4 in campus qualifiers) to deliver a full-stack prototype under a 36-hour constraint.</li>
        <li><strong>DevCrest.ju Community Lead</strong> — Scaled a <code>600+</code> member community across <code>15+</code> DSA and full-stack workshops, mentoring <code>400+</code> students.</li>
        <li><strong>Google Cloud (2025)</strong> — <a href="https://www.credly.com/badges/df44d129-b96c-417d-b740-826d8b0fbf4e/">Cloud Engineering Certificate</a> · <a href="https://www.credly.com/badges/30d4db11-0a03-40cb-a7ec-bcd4b1fef055/">Cloud Computing Foundations</a></li>
      </ul>
    </td>
  </tr>
</table>

<br/>

<!-- LIVE TELEMETRY (ALL VERIFIED ENDPOINTS, ADAPTIVE DARK / LIGHT) -->
<h2>Live Telemetry</h2>

<div align="center">
  <a href="https://leetcode.com/u/pulkitjaincse/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://leetcard.jacoblin.cool/pulkitjaincse?theme=dark&font=Fira+Code&ext=contest" />
      <source media="(prefers-color-scheme: light)" srcset="https://leetcard.jacoblin.cool/pulkitjaincse?theme=light&font=Fira+Code&ext=contest" />
      <img height="205" src="https://leetcard.jacoblin.cool/pulkitjaincse?theme=dark&font=Fira+Code&ext=contest" alt="LeetCode Stats" />
    </picture>
  </a>
  &nbsp;&nbsp;
  <a href="https://codeforces.com/profile/pulkitjaincs">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://codeforces-readme-stats.vercel.app/api/card?username=pulkitjaincs&theme=github_dark" />
      <source media="(prefers-color-scheme: light)" srcset="https://codeforces-readme-stats.vercel.app/api/card?username=pulkitjaincs&theme=default" />
      <img height="205" src="https://codeforces-readme-stats.vercel.app/api/card?username=pulkitjaincs&theme=github_dark" alt="Codeforces Stats" />
    </picture>
  </a>
</div>

<br/>

<div align="center">
  <a href="https://github.com/pulkitjaincs">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=pulkitjaincs&theme=github_dark" />
      <source media="(prefers-color-scheme: light)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=pulkitjaincs&theme=default" />
      <img width="92%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=pulkitjaincs&theme=github_dark" alt="GitHub Contribution Summary" />
    </picture>
  </a>
</div>

<br/>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/pulkitjaincs/pulkitjaincs/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/pulkitjaincs/pulkitjaincs/output/github-contribution-grid-snake.svg" />
    <img width="95%" src="https://raw.githubusercontent.com/pulkitjaincs/pulkitjaincs/output/github-contribution-grid-snake.svg" alt="Contribution Snake" />
  </picture>
</div>

<!-- FOOTER WAVE -->
<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,55:132238,100:1F6FEB&height=100&section=footer" />
    <source media="(prefers-color-scheme: light)" srcset="https://capsule-render.vercel.app/api?type=waving&color=0:0969DA,60:1F6FEB,100:54AEFF&height=100&section=footer" />
    <img width="100%" alt="" src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,55:132238,100:1F6FEB&height=100&section=footer" />
  </picture>
</div>
