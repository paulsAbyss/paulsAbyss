## Hi, I'm Paul (Oak Soe Si Thu)

Software Systems student at Simon Fraser University (graduating 2028). I build full-stack web apps and developer tooling, mostly in TypeScript, Java and Python. Looking for co-op roles.

### What I've been working on

**Analog Explorer, NASA Space Apps 2026.** [nasa-sfu](https://github.com/filBraga/nasa-sfu) ranks Canadian sites by how closely their terrain matches Moon and Mars targets. It uses real elevation data (Copernicus 30 m for Earth, HRSC-MOLA for Mars, LRO LOLA for the Moon) and shows the matches on three.js globes. As a check, known analogs have to outrank control sites: for Jezero crater, Haughton scores 0.68 and the best control 0.41. I added the Mars target data, changed the scoring for Mars, wrote the script that syncs the shared dataset through Supabase Storage, and polished the matches panel and globes.

**GitHub CI/CD Bot, SFU Open Source Development Club.** [github-ci-cd-bot](https://github.com/sfuosdev/github-ci-cd-bot) is a GitHub Action that posts LLM-written pull request summaries and review comments, and explains failed CI runs. I wrote three merged PRs: the LLM client and its tests ([#49](https://github.com/sfuosdev/github-ci-cd-bot/pull/49)), the prompt files plus a fake LLM for testing without API calls ([#44](https://github.com/sfuosdev/github-ci-cd-bot/pull/44)), and the PR summarizer ([#53](https://github.com/sfuosdev/github-ci-cd-bot/pull/53)). The summarizer asks the model for `{ overview, changes, reviewAreas }`, checks the shape, and retries once before giving up.

**StudBuds, CMPT 276 team project.** [276-project](https://github.com/waz604/276-project) is a study platform with flashcards, quizzes and group chat. Built with Java 21, Spring Boot, PostgreSQL and Thymeleaf, and run in Docker.

**Dream Journal, SystemsHacks 2025.** [Dream_Journal](https://github.com/Derpycat306/Dream_Journal) is an app for recording dreams, built in a weekend with HTML, CSS and JavaScript. It won the "Lucid Dreamer" category ([Devpost](https://devpost.com/software/dream-journal-tcbdre)).

### Tools

TypeScript, JavaScript, Java, Python, SQL · Node.js, GitHub Actions, Jest, Spring Boot, React, Next.js · PostgreSQL, Supabase, Docker, Git

### Contact

[sithuoaksoe24@gmail.com](mailto:sithuoaksoe24@gmail.com) · [LinkedIn](https://www.linkedin.com/in/oak-soe-si-thu-46a5a0344)
