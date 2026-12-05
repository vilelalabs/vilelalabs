> Esta página em português: [README-ptbr.md](https://github.com/vilelalabs/vilelalabs/blob/main/README-ptbr.md)

# Henrique Vilela

**Java Developer · AI Agent Engineering · Automation**

Computer Engineer from Brazil, working remotely for an international fintech. I build data connectors, and the AI agent systems that research, write, test and ship them. My background mixes computing, electronics and music.

[hvilela.com](https://hvilela.com) · [hvilelaeng@gmail.com](mailto:hvilelaeng@gmail.com) · [LinkedIn](https://www.linkedin.com/in/henrvilela)

---

## Featured work: autonomous ticket-to-PR pipeline

*Work project. The code is private, so it is described here, not linked.*

Given a Jira ticket number, the pipeline takes the ticket to a pull request ready for human review. It calls me only when a problem is serious or changes the solution.

- **Preflight:** checks VPN, connections and access before starting, so runs don't fail halfway.
- **Diagnosis:** subagents investigate production data, the codebase, Slack threads and documentation, then propose a root cause and a fix.
- **Implementation:** writes the fix on its own branch and validates the commits.
- **Verification:** runs the application locally and in a dynamic test environment, with screenshots attached as evidence.
- **Review loop:** opens the PR, watches for review comments, fixes simple change requests and re-runs the tests.
- **Self-review:** checks the PR description, CI pipelines and SonarQube findings, and loops back until everything passes.
- **Operations:** resumable JSON state, a progress dashboard, hourly Slack status updates, and git worktrees to work on several tickets in parallel.

It has run up to four hours unattended to solve a proof of concept, and teammates have started using it.

Built with Claude Code, Agent Skills, subagents, hooks, MCP and git worktrees. Next step: tracking success rate, token cost and time per stage, and choosing the model for each stage from those numbers.

---

## Selected projects

| Project | Description | Stack |
|---|---|---|
| [webpmagix](https://github.com/vilelalabs/webpmagix) | Web app that converts PNG, JPEG and TIFF images to WebP on the server, with LGPD-compliant file handling. | Next.js 16 · React 19 · TypeScript |
| [kanplan](https://github.com/vilelalabs/kanplan) | Kanban planning app with English and Portuguese interfaces. | Next.js · Prisma |
| [project-time-tracker](https://github.com/vilelalabs/project-time-tracker) | Time tracking per project, with Google sign-in. | Next.js · TypeScript · Prisma · MongoDB |
| [audio-music-divider](https://github.com/vilelalabs/audio-music-divider) | Splits long MP3 recordings into separate tracks by detecting silence. CLI and GUI. | Python |
| [AmostradorAutomatico](https://github.com/vilelalabs/AmostradorAutomatico) | Configurable controller for a gas sampling lab: temperature-driven relay bank and timed cycles. | Embedded C++ |
| [vlhome](https://github.com/vilelalabs/vlhome) | Mobile app that controls my home automation devices. | React Native · Firebase · IoT |

Also in progress, outside this account: a Python pipeline that turns Shopee listings into YouTube videos and updates a links site through GitHub Actions, and a homebrew stealth game for the Sega Master System, both built with AI agents.

---

## Stack

| Area | Tools |
|---|---|
| Main | Java · Python · TypeScript · JavaScript |
| AI and agents | Claude Code · Agent Skills · subagents · MCP · hooks · multi-agent orchestration |
| Web and mobile | Next.js · React · React Native · Vue.js |
| DevOps | AWS · Terraform · Docker · Jenkins · GitHub Actions · SonarQube |
| Data | PostgreSQL · MongoDB · Prisma · Firebase |
| Embedded | C · C++ for Arduino · ESP32 / ESP8266 · Assembly for PIC |

---

## Education

- **B.Sc. Computer Engineering**, Uninter, Curitiba, 2017–2022
- **Industrial IT Technician**, ETE Presidente Vargas, Mogi das Cruzes, 2004–2005
- **Licentiate in Piano**, Unincor, Três Corações, 2011–2013
- **Classical Piano (technical course)**, Conservatório JKO, Pouso Alegre, 2010–2016

---

## GitHub stats

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=vilelalabs&show_icons=true&hide_border=true&theme=github_dark">
  <img alt="GitHub stats" src="https://github-readme-stats.vercel.app/api?username=vilelalabs&show_icons=true&hide_border=true&theme=default">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=vilelalabs&layout=compact&langs_count=6&hide_border=true&theme=github_dark">
  <img alt="Top languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=vilelalabs&layout=compact&langs_count=6&hide_border=true&theme=default">
</picture>
