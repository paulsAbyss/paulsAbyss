<h1 align="center">Hi, I'm PauL 👋</h1>

<p align="center"><b>Software Systems @ Simon Fraser University</b> · full-stack apps and developer tooling · open to co-op</p>

<p align="center">
  <a href="mailto:sithuoaksoe24@gmail.com"><img src="https://img.shields.io/badge/Email_me-E4572E?style=for-the-badge&logo=gmail&logoColor=white" alt="Email sithuoaksoe24@gmail.com" /></a>
  <a href="https://www.linkedin.com/in/oak-soe-si-thu-46a5a0344"><img src="https://img.shields.io/badge/LinkedIn-14213D?style=for-the-badge" alt="LinkedIn: Oak Soe Si Thu" /></a>
  <a href="https://github.com/filBraga/nasa-sfu"><img src="https://img.shields.io/badge/NASA_Space_Apps_2026-E4572E?style=for-the-badge&logo=nasa&logoColor=white" alt="NASA Space Apps 2026 project" /></a>
  <a href="https://github.com/sfuosdev/github-ci-cd-bot"><img src="https://img.shields.io/badge/SFU_OS_Dev-14213D?style=for-the-badge&logo=githubactions&logoColor=white" alt="SFU Open Source Development Club" /></a>
</p>

I'm a Software Systems student at SFU (graduating 2028). I like work where the result can be checked: **a score that has to beat a control, a test that has to pass, a bot reply that has to parse.** Lately that has meant matching Canadian terrain to the Moon and Mars for **NASA Space Apps 2026**, and building an **LLM-powered GitHub Action** with SFU's Open Source Development Club.

## 🚀 Analog Explorer: Earth places that look like the Moon and Mars

**[nasa-sfu](https://github.com/filBraga/nasa-sfu)** · NASA Space Apps 2026, Nov 14–15 · team project

The challenge was to find places on Earth that resemble planned Moon base sites and Mars. We pulled real elevation data (Copernicus 30 m for Earth, HRSC-MOLA for Mars, LRO LOLA for the Moon), put every site on the same local grid, and scored terrain similarity one measure at a time: slope, roughness, crater shape and more. The matches appear on three.js globes with side-by-side 3D terrain.

> [!NOTE]
> **How we knew it worked.** Known analogs had to outrank control sites such as prairie and mountains. For Jezero crater on Mars, Haughton crater scores **0.68** and the best control **0.41**. The Moon's Shackleton crater scores low against everything, because it is about **37× deeper for its width** than any Earth candidate. Low gravity and no erosion keep lunar craters sharp, and nothing on Earth reproduces that.

**What I built**

<table>
  <tr>
    <td width="50%" valign="top"><b>🔴 Mars targets</b><br><sub>Added the Mars target data and changed the scoring so Mars sites compare properly against Earth candidates.</sub></td>
    <td width="50%" valign="top"><b>🗄️ Shared data sync</b><br><sub>Wrote a script that pushes and pulls the team's large datasets through Supabase Storage, so nobody re-downloads them.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><b>🌍 Globe and matches panel</b><br><sub>Cleaned up the globe visuals and the top-matches panel in the three.js viewer.</sub></td>
    <td width="50%" valign="top"><b>🧩 Merging the team's work</b><br><sub>Merged teammates' design and feature branches into main during the hackathon.</sub></td>
  </tr>
</table>

## 🤖 GitHub CI/CD Bot: AI pull request reviews in GitHub Actions

**[github-ci-cd-bot](https://github.com/sfuosdev/github-ci-cd-bot)** · SFU Open Source Development Club · Fall 2026

A GitHub Action that summarizes pull requests, posts review comments, and explains why a CI run failed, using an LLM. There's no separate frontend: GitHub's own PR and Actions pages are the interface.

**My merged pull requests**

<table>
  <tr>
    <td width="33%" valign="top"><b><a href="https://github.com/sfuosdev/github-ci-cd-bot/pull/49">#49</a> · LLM client</b><br><sub>The client the bot uses to call the model, with its config and tests.</sub></td>
    <td width="33%" valign="top"><b><a href="https://github.com/sfuosdev/github-ci-cd-bot/pull/44">#44</a> · Prompts and a fake LLM</b><br><sub>The prompt files, plus a fake LLM so tests run without real API calls.</sub></td>
    <td width="33%" valign="top"><b><a href="https://github.com/sfuosdev/github-ci-cd-bot/pull/53">#53</a> · PR summarizer</b><br><sub>Asks the model for <code>{ overview, changes, reviewAreas }</code>, checks the shape, and retries once before giving up.</sub></td>
  </tr>
</table>

## 🧰 Stack

<p>
  <img src="https://img.shields.io/badge/TypeScript-14213D?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/JavaScript-14213D?style=for-the-badge&logo=javascript&logoColor=white" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Java-14213D?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/Python-14213D?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/SQL-14213D?style=for-the-badge&logo=postgresql&logoColor=white" alt="SQL" />
  <br />
  <img src="https://img.shields.io/badge/Node.js-E4572E?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/GitHub_Actions-E4572E?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/Jest-E4572E?style=for-the-badge&logo=jest&logoColor=white" alt="Jest" />
  <img src="https://img.shields.io/badge/Spring_Boot-E4572E?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/React-E4572E?style=for-the-badge&logo=react&logoColor=white" alt="React" />
  <img src="https://img.shields.io/badge/Next.js-E4572E?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <br />
  <img src="https://img.shields.io/badge/PostgreSQL-14213D?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Supabase-14213D?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase" />
  <img src="https://img.shields.io/badge/Docker-14213D?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Git-14213D?style=for-the-badge&logo=git&logoColor=white" alt="Git" />
</p>

<details>
  <summary><b>📚 Earlier projects</b></summary>
  <br>

- **[StudBuds](https://github.com/waz604/276-project)**, CMPT 276 team project. A study platform with flashcards, quizzes, XP and streaks, and group chat. Java 21, Spring Boot, PostgreSQL and Thymeleaf, run in Docker.
- **[Dream Journal](https://github.com/Derpycat306/Dream_Journal)**, SystemsHacks 2025. An app for recording dreams, built in a weekend with HTML, CSS and JavaScript. 🏆 Won the **"Lucid Dreamer"** category ([Devpost](https://devpost.com/software/dream-journal-tcbdre)).

</details>

---

<p align="center"><b>Hiring for co-op, or building something with LLMs or space data?</b> <a href="mailto:sithuoaksoe24@gmail.com">Write to me.</a></p>
