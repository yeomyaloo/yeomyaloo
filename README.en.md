<h1 align="center" style="margin-bottom: 0; color: #58A6FF;">Hwiju Yeom (염휘주)</h1>
<p align="center" style="margin-top: 0;">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&pause=1000&color=58A6FF&background=FFFFFF00&center=true&vCenter=true&width=500&lines=Java%2FSpring+Full-Stack+Developer;Harness+Engineering+with+Claude;Catching+security+bugs+with+Cotcha;Making+slow+screens+fast" alt="Typing subtitle" />
</p>

<p align="center">English · <a href="https://github.com/yeomyaloo">한국어</a></p>

<p align="center">
  <a href="https://github.com/yeomyaloo" target="_blank"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>&nbsp;&nbsp;
  <a href="https://yeomyaloo.github.io/portfolio/en/" target="_blank"><img src="https://img.shields.io/badge/Portfolio-3182F6?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>&nbsp;&nbsp;
  <a href="https://yeomyaloo.github.io/yeomyaloo.github.io-infra/" target="_blank"><img src="https://img.shields.io/badge/Blog-000000?style=for-the-badge&logo=hugo&logoColor=white" alt="Blog" /></a>
</p>

<hr />

## 👨‍💻 About Me

After full-stack and front-end projects, I now build an **AI-based development standard** and run the **server infrastructure** for in-house services.

> 📄 **Resume · Portfolio**: [한국어](https://yeomyaloo.github.io/portfolio/) · [English](https://yeomyaloo.github.io/portfolio/en/)

- Delivered 2 full-stack projects and 1 front-end project
- Built a **Claude-based development standard** through **harness engineering**, and am validating it on **Power Star**, a pilot project, ahead of internal rollout
- Found an open-source vulnerability with <b><a href="https://github.com/yeomyaloo/cotcha-net">Cotcha</a></b>, my own AI code security scanner, and received a <b><a href="https://github.com/opanel-mc/opanel/security/advisories/GHSA-fc78-fx83-q5f9">GitHub Security Advisory reporter credit</a></b> (<a href="https://github.com/opanel-mc/opanel/security/advisories/GHSA-fc78-fx83-q5f9">GHSA-fc78-fx83-q5f9</a>)
- Built a <b><a href="#-security-labs">security operations lab set</a></b> (<a href="https://github.com/yeomyaloo/db-security-labs">db-security-labs</a>, 6 labs) that reproduces server/DB access control, audit logging, account review and bypass blocking on real Oracle and SQL Server, verified in CI
- Interests: **AI**, **infrastructure**, **security**

> In an era where AI writes code, I believe a developer's job is **deciding what to build and why**.  
> I use AI as a tool, and I take responsibility for the result to the end.

<hr />

## 💼 Projects

<table>
  <thead>
    <tr>
      <th>Project</th>
      <th>Period</th>
      <th>Role / Main work</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>🤖 AI-based development standard</td>
      <td align="center">2026 ~ present</td>
      <td>Team of 6 · infrastructure and development<br/>Harness design (CLAUDE.md rules), AI execution environment and permissions, AI work-time measurement</td>
    </tr>
    <tr>
      <td>⚡ Power Star (project applying the standard)</td>
      <td align="center">2026.08 ~ 2027.01 (planned)</td>
      <td>Server infrastructure, one of 3 developers<br/>Docker Compose, GitHub Actions CI/CD and rollback, Spring Security (JWT)</td>
    </tr>
    <tr>
      <td>📚 Automotive training platform</td>
      <td align="center">2026.08 ~ 2026.11</td>
      <td>Full-stack · AI-driven development with a Claude harness<br/>Made per-form template handling a shared module so every form reuses one upload-to-template download flow</td>
    </tr>
    <tr>
      <td>🌍 Dealer rental service (12 European countries)</td>
      <td align="center">2025.06 ~ 2026.12</td>
      <td>Front-end overall · #1 commit share among 6 developers (32.5%)<br/>HERE Maps map and search, KPI and rental-status dashboards (FullCalendar Premium)</td>
    </tr>
    <tr>
      <td>📞 Automaker customer center</td>
      <td align="center">2024.09 ~ 2025.03</td>
      <td>Full-stack (backend-focused)<br/>Spring and MyBatis backend APIs; ~100K-node common-code tree → <b>under 10 seconds</b></td>
    </tr>
  </tbody>
</table>

<hr />

## 🛠️ Tech Stack

<div align="center">
  <img src="https://skillicons.dev/icons?i=js,ts,java,python" />
  <img src="https://skillicons.dev/icons?i=react,nextjs,html,css,tailwind" />
  <img src="https://skillicons.dev/icons?i=spring,nodejs,mysql,postgres" />
  <img src="https://skillicons.dev/icons?i=aws,docker,kubernetes,linux" />
  <img src="https://skillicons.dev/icons?i=git,github,vscode,idea" />
</div>

<p align="center">
  <img src="https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=anthropic&logoColor=white" />
  <img src="https://img.shields.io/badge/Codex-412991?style=for-the-badge&logo=openai&logoColor=white" />
</p>

<hr />

## ⚡ Highlights

| Work | Result |
| --- | --- |
| AI development standard | Built harness rules, the runtime and a way to measure AI work time; drew improvements from 34 retrospectives · being validated before internal rollout |
| OAuth authentication and authorization (dealer rental) | OAuth-based login and role-based access control |
| Search UI (dealer rental) | Autocomplete, filters, related search terms |
| Common-code tree fix (customer center) | Cut the full-query bottleneck: a screen that kept re-rendering → **under 2 minutes** → **under 10 seconds** |
| Cotcha — AI code security scanner | Shared engine + agent server + Claude Code plugin + web dashboard, supports Java, Kotlin, Python, Node.js, Go, PHP, Ruby and C#<br/>[cotcha-trail](https://github.com/yeomyaloo/cotcha-trail) · [cotcha-net](https://github.com/yeomyaloo/cotcha-net) · [cotcha-pocket](https://github.com/yeomyaloo/cotcha-pocket) · [cotcha-jar](https://github.com/yeomyaloo/cotcha-jar) · [cotcha-pinch](https://github.com/yeomyaloo/cotcha-pinch) |
| Open-source vulnerability report | Found and reported a credential-hashing weakness in OPanel (CWE-916, severity High) with my own scanner <b>Cotcha</b><br/>Reporter credit, fixed in v2.2.11 · [GHSA-fc78-fx83-q5f9](https://github.com/opanel-mc/opanel/security/advisories/GHSA-fc78-fx83-q5f9) |
| Ripple — CR impact analyzer | Analyzes where a change request (CR) affects the code · entry to an in-house AI innovation contest, team lead<br/>17 MCP tools, 83 unit tests and 47/47 UI tests passing<br/>[ripple](https://github.com/yeomyaloo/ripple) |
| 🎓 Web hacking lab (Woori FIS Academy) | Woori FIS Academy cohort 2 tech seminar — built a Spring practice app to demo XSS, SQL injection and CSRF, defended with output escaping and CSP / PreparedStatement and ORM / CSRF tokens<br/>Owned the lab build, demo and defense research · [slides](https://docs.google.com/presentation/d/1Lda5QIivJrpxpSzZnDDdTaja7NTBZ2Ay7_7KJwXlCyA/edit?usp=sharing) |
| 🎓 Woori Card family bundle service (Woori FIS Academy) | Convergence hackathon, team of 5 — finished the second round after first-round feedback, **Excellence Award**<br/>[WooriCardHackathon](https://github.com/yeomyaloo/WooriCardHackathon) · [certificate](https://github.com/yeomyaloo/WooriCardHackathon/blob/main/docs/award.jpg) |

<hr />

## 🔐 Security Labs

A security operations lab set: **control access → keep audit records → review records and accounts → close bypass paths → write up incidents**. All of it lives in one repository, **[db-security-labs](https://github.com/yeomyaloo/db-security-labs)**.
The 5 labs start real servers and databases (Oracle 23ai, SQL Server 2022 and others) in GitHub Actions and compare every run with the expected results; incidents hit along the way are written up in the casebook.

| Lab | What it does |
| --- | --- |
| [access-control-lab](https://github.com/yeomyaloo/db-security-labs/tree/main/access-control-lab) | Server/DB access control with a Teleport gateway, session recording, query audit |
| [db-audit-lab](https://github.com/yeomyaloo/db-security-labs/tree/main/db-audit-lab) | Oracle / SQL Server separation of duties and native audit, audit records normalized to a common JSONL |
| [log-sentinel](https://github.com/yeomyaloo/db-security-labs/tree/main/log-sentinel) | Detection on SSH, web, gateway and DB audit logs, auto-blocking, monthly access-record review report |
| [account-audit](https://github.com/yeomyaloo/db-security-labs/tree/main/account-audit) | Account review for Linux, Oracle, SQL Server (dormant, shared, excess privilege, expiry, register check); all 30 checked targets match the expected results |
| [bypass-block-lab](https://github.com/yeomyaloo/db-security-labs/tree/main/bypass-block-lab) | Gateway-only DB access (firewall, INVITED_NODES, logon trigger) and bypass detection; all 21 checks across 3 levels × 6 attempts match |
| [troubleshooting-casebook](https://github.com/yeomyaloo/db-security-labs/tree/main/troubleshooting-casebook) | 14 real incidents from the labs (symptom → cause → fix → prevention) and connection-failure runbooks |

<hr />

## 📊 GitHub Analytics

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=yeomyaloo&theme=github_dark">
    <img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=yeomyaloo&theme=github" alt="Stats" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=yeomyaloo&theme=github_dark">
    <img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=yeomyaloo&theme=github" alt="Top Languages" />
  </picture>
</p>

<hr />

<p align="center">
  <i>Feel free to reach out anytime.</i>
</p>
