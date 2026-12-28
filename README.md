<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)"  srcset="tomo/pet.svg">
    <source media="(prefers-color-scheme: light)" srcset="tomo/pet-light.svg">
    <img src="tomo/pet.svg" alt="My GitHub pet cat, reacting to my activity" width="100%">
  </picture>
</p>

<h1 align="center">Aditya Raj</h1>

<p align="center">
  <a href="https://github.com/me-adityaraj8"><img src="https://readme-typing-svg.demolab.com/?font=JetBrains+Mono&weight=500&size=21&duration=3200&pause=700&color=39D353&center=true&vCenter=true&width=620&height=48&lines=CS%20undergrad%20at%20IIIT%20Bhagalpur%3BFull-stack%20Engineer.%20Problem%20Solver%20in%20C%2B%2B.%3B700%2B%20problems%20solved.%206%20products%20shipped.%3BOpen%20to%20SDE%20internships." alt="CS undergrad at IIIT Bhagalpur - full-stack engineer, problem solver in C++, 700+ problems solved, open to SDE internships" /></a>
</p>

<p align="center">
  <a href="https://me-adityaraj8.vercel.app"><img src="https://img.shields.io/badge/Portfolio-me--adityaraj8.vercel.app-0d1117?style=flat-square&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="mailto:me.adityaraj8@gmail.com"><img src="https://img.shields.io/badge/Email-me.adityaraj8%40gmail.com-0d1117?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://linkedin.com/in/aditya-raj-kumar-dora-44145b322"><img src="https://img.shields.io/badge/LinkedIn-Aditya%20Raj-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <img src="https://img.shields.io/badge/Open%20to-SDE%20Internships-16a34a?style=flat-square" alt="Open to SDE internships" />
</p>

---

Third-year B.Tech CSE at **IIIT Bhagalpur**.

Co-founder of **[Kalaa SkillTech](https://kalaa-website.vercel.app)** — vocational training for rural youth, **₹10 lakh seed funding under Startup Bihar**, selected from 1,200+ applicants.

Every project links to its source, and each web app to a live demo.

## Selected work

| Project | What's interesting | Stack |
| :--- | :--- | :--- |
| **[Tipoff](https://github.com/me-adityaraj8/tipoff)**<br/>[live ↗](https://me-adityaraj8.github.io/tipoff/) | AI agent that watches prices and alerts you only when a deal is real. Code checks price, stock and version; the AI judges the rest. **36 of 36 right on my test set**, against 13 for comparing prices alone. | `AI Agents` `LangGraph` `LangChain` `MCP` `LLM Evals` `Python` `FastAPI` `PostgreSQL` `Docker` `CI/CD` |
| **[Gitlas](https://github.com/me-adityaraj8/Gitlas)**<br/>[live ↗](https://gitlas.com) | Maps any public GitHub repo, writes its wiki and answers questions about it. **Every citation is checked against the code**, and it shows what a pull request could break. | `RAG` `Vector Search` `pgvector` `Python` `FastAPI` `TypeScript` `React` `Docker` `GitHub Actions` |
| **[Velora](https://github.com/me-adityaraj8/crunchweek-cit-scheduler)**<br/>[live ↗](https://velora-campus.vercel.app) | Campus timetable, exam and venue scheduler, built by our team for the final of TechZephyr 4.0 at IIT Bhubaneswar (**top 10 of 500+ teams**). I wrote the **CP-SAT solver and rule checker**: 0 hard violations on the hackathon's validator, and disruptions repaired with the fewest moves. 500+ tests. | `Python` `FastAPI` `OR-Tools` `React` `TypeScript` `PostgreSQL` `REST API` |
| **[Rys](https://github.com/me-adityaraj8/Rys)**<br/>[live ↗](https://rys-eight.vercel.app) | Job-search workspace. Kanban drag-and-drop that persists atomically, and AI behind a provider-agnostic gateway with a deterministic mock mode. | `LLM APIs` `TypeScript` `React` `Node.js` `Express` `PostgreSQL` `REST API` `Docker` |
| **[Parley](https://github.com/me-adityaraj8/parley)**<br/>[live ↗](https://parley-taupe-phi.vercel.app) | P2P video calling — **media never touches a server**. WebRTC mesh, Perfect Negotiation, Durable Objects signalling. 56 tests. | `Next.js 15` `TypeScript` `WebRTC` `WebSockets` `Cloudflare Workers` `Serverless` |
| **[Kairo](https://github.com/me-adityaraj8/kairo)**<br/>[live ↗](https://kairo-olive-beta.vercel.app) | Gamified task tracker. XP, gold and streaks all computed **server-side**, so the client can't cheat them. | `Next.js 14` `TypeScript` `PostgreSQL` `Prisma` `NextAuth` `REST API` `Tailwind CSS` |
| **[QRGen](https://github.com/me-adityaraj8/qrgen)**<br/>[live ↗](https://qrgen-eight-tau.vercel.app) | QR generator for links, Wi-Fi, contacts and more, on the web and as an offline Chrome extension. **Every visual style is decode-tested** so styled codes still scan, and nothing leaves the browser. | `React` `TypeScript` `Vite` `Manifest V3` `Vitest` `E2E Testing` |

## Contributions

| PR | Status | What I fixed |
| :--- | :--- | :--- |
| **[nanocoder #1898](https://github.com/Nano-Collective/nanocoder/pull/1898)** | Merged | Open-source terminal coding agent with 2.6k stars. A mistyped flag like `nanocoder acp` now suggests *Did you mean "--acp"?* instead of failing with a bare error. Added unit and CLI integration tests, plus an Xcode setup guide for the Agent Client Protocol. |
| **[nanocoder #1989](https://github.com/Nano-Collective/nanocoder/pull/1989)** | Merged | Closed two bug reports in the agent's tool-call handling: showed the first no longer happens on current main, removed the unused XML-validation marker, and made `processToolUse` return errors instead of throwing. Reported two broken-XML cases outside its scope as [#2003](https://github.com/Nano-Collective/nanocoder/issues/2003). |
| **[nanocoder #2162](https://github.com/Nano-Collective/nanocoder/pull/2162)** | Merged | Fixed #2003: a tool call with an unclosed XML tag used to end the turn or run with empty arguments. Now nothing runs, and the model is told which tag is broken so it can retry. |
| **[nanocoder #2226](https://github.com/Nano-Collective/nanocoder/pull/2226)** | Merged | Follow-up from the maintainer's review: a tag named after the tool inside its own call now parses correctly, by pairing opening and closing tags the way brackets pair. |
| **[freeCodeCamp #71332](https://github.com/freeCodeCamp/freeCodeCamp/pull/71332)** | Merged | First contribution to freeCodeCamp: fixed a sentence fragment in a Python curriculum test hint, verified against the repo's curriculum test suite. |

## Problem solving

**700+ problems solved** across Codeforces and LeetCode, over **370+ active days** with an
**82-day peak streak on Codolio** and **40+ rated contests**. The consistency matters more to me than
any single rating.

<p align="left">
  <a href="https://codeforces.com/profile/FierceSpartan"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fcodeforces.com%2Fapi%2Fuser.info%3Fhandles%3DFierceSpartan&query=%24.result%5B0%5D.rating&label=Codeforces&color=1F8ACB&style=for-the-badge&logo=codeforces&logoColor=white" alt="Codeforces rating" /></a>
  <img src="https://img.shields.io/badge/LeetCode-1580-FFA116?style=for-the-badge&logo=leetcode&logoColor=white" alt="LeetCode contest rating 1580" />
  <br/>
  <a href="https://codeforces.com/profile/FierceSpartan"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fcodeforces.com%2Fapi%2Fuser.info%3Fhandles%3DFierceSpartan&query=%24.result%5B0%5D.maxRank&label=peak&color=03A89E&style=for-the-badge&logo=codeforces&logoColor=white" alt="Codeforces peak rank" /></a>
</p>

## What I build with

<table>
  <tr>
    <td valign="top" width="50%">

**💻 Languages**
<br/>
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Swift](https://img.shields.io/badge/Swift-F05138?style=for-the-badge&logo=swift&logoColor=white)

<br/>

**⚙️ Backend & Data**
<br/>
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![OR-Tools](https://img.shields.io/badge/OR--Tools-4285F4?style=for-the-badge&logo=google&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langgraph&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare%20Workers-F38020?style=for-the-badge&logo=cloudflareworkers&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3E67B1?style=for-the-badge&logo=zod&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)

</td>
<td valign="top" width="50%">

**🎨 Frontend**
<br/>
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Radix UI](https://img.shields.io/badge/Radix%20UI-161618?style=for-the-badge&logo=radixui&logoColor=white)
![GSAP](https://img.shields.io/badge/GSAP-88CE02?style=for-the-badge&logo=greensock&logoColor=black)
![Framer Motion](https://img.shields.io/badge/Framer%20Motion-0055FF?style=for-the-badge&logo=framer&logoColor=white)
![TanStack Query](https://img.shields.io/badge/TanStack%20Query-FF4154?style=for-the-badge&logo=reactquery&logoColor=white)

<br/>

**🔧 Infra & Tools**
<br/>
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=black)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

</td>
  </tr>
</table>

## Currently

Exploring **open-source agentic AI**: contributing to [nanocoder](https://github.com/Nano-Collective/nanocoder), a community-built coding agent for the terminal, where four of my PRs have been merged. Alongside that, I'm building **Tipoff** and **Gitlas**, and practising on Codeforces and LeetCode.

I'm open to **SDE internship opportunities**. The quickest way to reach me is [email](mailto:me.adityaraj8@gmail.com).

## GitHub

<p align="center">
  <img src="snake.svg" alt="My GitHub contribution graph, played as a game of Snake" width="100%">
</p>

<p align="center">
  <br/>
  <img src="https://gitcard-studio.creativecode.com.co/api/languages?username=me-adityaraj8&theme=dark&locale=en" alt="Most used languages" height="180" />
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=me-adityaraj8&theme=darcula&hide_border=true&background=00000000">
    <img src="https://streak-stats.demolab.com?user=me-adityaraj8&theme=graywhite&hide_border=true&background=00000000" alt="GitHub commit streak">
  </picture>
</p>

<p align="center">
  <img src="https://visitor-badge.laobi.icu/badge?page_id=me-adityaraj8.me-adityaraj8&left_text=Profile%20views&left_color=%230d1117&right_color=%2339d353" alt="Profile views" width="165" />
</p>

## Reach me

[Portfolio](https://me-adityaraj8.vercel.app) &nbsp;·&nbsp; [me.adityaraj8@gmail.com](mailto:me.adityaraj8@gmail.com) &nbsp;·&nbsp; [LinkedIn](https://linkedin.com/in/aditya-raj-kumar-dora-44145b322) &nbsp;·&nbsp; [github.com/me-adityaraj8](https://github.com/me-adityaraj8)
