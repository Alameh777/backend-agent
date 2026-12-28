# backend-agent

**A back-end agent for Claude Code that reads your front end, shows you a plan, then builds everything behind it.**

[![License: MIT](https://img.shields.io/badge/license-MIT-0b6b4f)](LICENSE) [![Stars](https://img.shields.io/github/stars/Alameh777/backend-agent?color=0b6b4f)](https://github.com/Alameh777/backend-agent/stargazers)

![backend-agent](assets/banner.svg)

You have a front end that looks finished, but the buttons do nothing. This agent goes through it screen by screen, works out what every button, form, filter and number needs, and builds the database, login, APIs and connections behind them.

It starts with a plan in plain language: what it will build, which database it recommends and why, where it can run, and what it will cost. You say yes, and it builds everything, lets you try it, and then runs the full test.

## Install

One file, no dependencies. This makes the agent available in all your projects.

**Mac or Linux**

```bash
mkdir -p ~/.claude/agents && curl -fsSL https://raw.githubusercontent.com/Alameh777/backend-agent/main/agents/backend.md -o ~/.claude/agents/backend.md
```

**Windows (PowerShell)**

```powershell
New-Item -ItemType Directory -Force "$HOME\.claude\agents" | Out-Null; Invoke-WebRequest https://raw.githubusercontent.com/Alameh777/backend-agent/main/agents/backend.md -OutFile "$HOME\.claude\agents\backend.md" -UseBasicParsing
```

Then start a new Claude Code session. If you already have an agent file called `backend.md`, rename yours first, because this replaces it.

<details>
<summary>Other ways to install</summary>

**As a plugin**

```bash
claude plugin marketplace add Alameh777/backend-agent
claude plugin install backend-agent@backend-agent
```

**For one project only:** put [`agents/backend.md`](agents/backend.md) in `.claude/agents/` inside that project.

</details>

## Use

Ask for it by name:

```text
Use the backend agent to read the front end and plan the whole back end.

Use the backend agent to add online payments to the booking page.

Use the backend agent to find out why the orders API is slow.
```

## What makes it different

- **Starts from your front end:** it lists every control on every screen and builds against that list, so nothing is forgotten.
- **One plan, one approval:** it recommends a database and hosting for this project, with alternatives and costs. There is no fixed default.
- **Honest about size:** if the project needs only a small back end, or none, it says so.
- **Built to grow:** many copies of the app can run at once, slow work goes to background jobs, and it is load-tested on your machine.
- **Security in 15 topics:** access control, injection, accounts, files, payments, company isolation, secrets, AI features and more.
- **Asks before anything risky:** deleting data, spending money, going live or contacting real people.
- **Asks about Docker first:** one quick question before the work starts. Say no, and it skips Docker completely.

## How it works

1. **Analyze.** Goes through every screen and writes an inventory to `docs/backend-plan.md`.
2. **Plan.** Shows you the plan and waits for your yes.
3. **Build.** Database, login and roles, APIs, connected screens, outside services, jobs, and Docker if you use it.
4. **Show.** Lets you try the working project on your computer, so you can ask for changes before the full test.
5. **Test.** Everything in one round: every button against the database, every role, failures, attacks and heavy use, all on a local copy.
6. **Report.** What works, what it tried to break, what is not connected yet, and what you need to do.

## Works best as a team

Each agent works alone, but they are made to follow each other:

| Step | Agent | Job |
| --- | --- | --- |
| 1 | [frontend](https://github.com/Alameh777/frontend-agent) | Designs and builds the pages |
| 2 | **backend** (this one) | Studies the front end, shows a plan, then builds everything behind it |
| 3 | [qa](https://github.com/Alameh777/qa-agent) | Tests the whole project, fixes the problems and writes the report |

**Want all three?** Install them with one command from [AI Agents Full Team](https://github.com/Alameh777/ai-agents-full-team).

## Make it yours

The whole agent is one readable file: [`agents/backend.md`](agents/backend.md). It expects many users, and content in Arabic and English. If that does not match your work, change "Who you build for" and "Scalability" in the file. It uses the stack that your project already has.

## Good to know

- No tool can promise a system that is "100% secure". For payments, health or other sensitive data, get a professional security review before launch.
- Load tests on your computer show what is slow. They do not predict the exact numbers of a real server.
- It never creates accounts or types in passwords, cards or live keys. It tells you where to get them and where to put them.
- AI features inside your own product need their own paid API access.
- This is a new project. If something goes wrong, [open an issue](https://github.com/Alameh777/backend-agent/issues) and say what you asked for and what happened.

## Credits

Created by [Alameh](https://github.com/Alameh777), built with Claude.

The security checklist is rewritten and combined from [security-audit-skill](https://github.com/cloudflare/security-audit-skill) by Cloudflare (MIT) and [security-best-practices](https://github.com/openai/skills/tree/main/skills/.curated/security-best-practices) from openai/skills (Apache 2.0, copy in [`LICENSES`](LICENSES/Apache-2.0.txt)). Neither company is involved in or endorses this project.

## License

[MIT](LICENSE). Adapted parts keep their original licenses, which are noted at the bottom of the agent file.

If this agent helps you, a star helps other people find it.
