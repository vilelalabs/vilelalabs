# Hi, I'm Henrique Vilela

**Java Developer · AI Agent Engineering · Automation**

Computer Engineer from Brazil, working remotely for an international fintech. I build data connectors, and the AI agent systems that research, write, test and ship them.

🌐 [hvilela.com](https://hvilela.com) · 💼 [LinkedIn](https://www.linkedin.com/in/SEU-USUARIO)

---

## ⚡ Featured: autonomous ticket-to-PR pipeline

*Work project, private code. Described here, not linked.*

I give it a Jira ticket number. It takes the ticket to a pull request ready for human review, and only calls me when something is serious or changes the solution.

- **Preflight:** checks VPN, connections and access before starting, so runs don't die halfway.
- **Diagnosis:** subagents investigate production data, the codebase, Slack threads and documentation, then propose a root cause and a fix.
- **Implementation:** writes the fix on its own branch and validates the commits.
- **Verification:** runs the app locally and in a dynamic test environment, with screenshots attached as evidence.
- **PR loop:** opens the PR, watches for review comments, fixes simple change requests and re-runs the tests on its own.
- **Self-review:** checks the PR description, CI pipelines and SonarQube findings, and loops back until everything passes.
- **Operations:** resumable JSON state, a visual progress dashboard, hourly Slack status updates, and git worktrees to work on several tickets in parallel.

**Results:** ran up to **4 hours unattended** to solve a proof of concept, and has been adopted by teammates.

**Built with:** Claude Code · Agent Skills (composed skills) · subagents · hooks · MCP · git worktrees

**Next:** success rate, token cost and time per stage, used to pick the right model for each step.

---

## 🛠️ Side projects

- **Auto Affiliate:** a Python pipeline that collects Shopee listings, generates promo videos, uploads them to YouTube and updates a links site through GitHub Actions. Claude coordinates the runs, and a UI allows manual control.
- **Sega Master System stealth game:** a homebrew stealth game for 8-bit hardware, built with AI assistance. A playable demo ROM runs on real-hardware constraints.

---

## 🧰 Stack

| Area | Tools |
|---|---|
| Languages | Java · Python · JavaScript |
| AI & agents | Claude Code · Agent Skills · subagents · MCP · hooks · multi-agent orchestration · context engineering |
| Dev & CI/CD | Git (worktrees) · GitHub Actions · SonarQube · Jira · Slack integrations |
| Mobile & web | React Native · web development |
| Hardware | Arduino · ESP32 / ESP8266 |

---

## 📫 Get in touch

Open to conversations about **AI agent engineering**, **developer automation** and **Java backend** roles.
