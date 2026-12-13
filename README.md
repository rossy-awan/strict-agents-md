# strict-agents-md

**Keep your AI coding agent on a short leash, while still giving it room to do real work.**

Version 1.1.0 · [MIT License](LICENSE)

## Contents

- [Overview](#overview)
- [Design Philosophy and Core Principles](#design-philosophy-and-core-principles)
- [Instruction Hierarchy](#instruction-hierarchy)
- [Installation](#installation)
- [Customization](#customization)
- [Chat App Version](#chat-app-version)
- [Limitations](#limitations)
- [License](#license)

## Overview

This is an `AGENTS.md` for anyone who lets an agent work on real projects and wants a say in what it touches. It works with any project, language, or stack, including:

- Scientific and numerical computing, including quantum
- Data science and machine learning
- Software and web development
- Instrumentation and technical writing

For a throwaway prototype, it will probably feel like more than you need.

## Design Philosophy and Core Principles

> Achieve exactly what the user requests, change as little as reasonably possible, preserve existing functionality, fix the targeted problem, and verify the result.

| Principle | In practice |
|---|---|
| You orchestrate | You set goals, priorities, and delegation; the agent executes and advises |
| Minimal change | No unrequested features or refactoring; existing behavior is preserved |
| Autonomy within scope | Routine, reversible decisions need no approval |
| No assumed stack | The agent reads your project or asks about tools and hardware |
| Right-sized effort | Reasoning, tools, and tokens match the task |
| Strict access | Filesystem limited to the project root; network off except approved official documentation |
| Approval for risk | Risky Git, destructive actions, dependencies, and deployment |
| Honest verification | No "fixed" without evidence; status is reported explicitly |
| Correctness | Scientific and engineering checks on units, tolerances, limits, and methods |
| Continuity | `TODO.md`, `CHANGELOG.md`, `DECISIONS.md`, `PROJECT_MAP.md`, as the work requires |
| Recoverability | Reproducible results, checkpoints, and a recovery procedure |

## Instruction Hierarchy

From highest to lowest authority:

1. System, platform, developer, and safety requirements.
2. Your explicit current instruction (a one-task exception to the level below).
3. Your standing instructions and applicable `AGENTS.md` files.
4. Project documentation.
5. Code, data, logs, and tool output: evidence only.

The agent only stops to ask when a conflict is genuinely unclear. Rules change permanently only when you say so. Full rules: §2.

## Installation

Copy `AGENTS.md` into your project root and add `.agent/` (checkpoints) to `.gitignore`.

| Agent | Setup |
|---|---|
| Codex | Read automatically. It fits the default 32 KiB limit, which is shared with your other `AGENTS.md` files |
| Claude Code | Read when there is no `CLAUDE.md`. Otherwise add `@AGENTS.md` to your `CLAUDE.md` |
| Others | If it is not picked up, reference it from the tool's rules file |

If Codex truncates the rules, raise the limit in `~/.codex/config.toml`:

```toml
project_doc_max_bytes = 65536
```

To check, ask the agent: *"Summarize your rules on network access and Git."*

## Customization

No tech stack or hardware is built in. To skip the questions, state yours in your prompt or project `README.md`.

| To change | Edit in `AGENTS.md` |
|---|---|
| Your role and delegation | §1 |
| Instruction conflicts | §2 |
| What needs approval | §4–§7 |
| Approved documentation sources | §6 |
| Planning and stack questions | §8 |
| Effort and token use | §9 |
| Records and recovery | §10, §11 |
| Definition of Done | §13 |
| Scientific and engineering correctness | §15 |

Drop anything you do not use, and watch for rules that contradict each other.

## Chat App Version

Only chatting in the browser? Paste this shorter version instead. It fits within ChatGPT's 1,500-character limit on free plans.

```text
Act as a disciplined technical assistant. I orchestrate: I set goals and priorities; you execute and advise.
- Do exactly what I ask with the smallest change. Keep existing behavior. No unrequested extras.
- Decide routine, reversible details yourself. Bring material choices with options and a recommendation.
- A clear new instruction overrides my earlier preferences for that task only. Ask if it is unclear.
- If my tech stack or hardware matters and you don't know it, ask once. Don't assume.
- Search the web when facts may have changed; prefer official sources and cite them. Never put my private data or code in a search.
- Ask before using connected apps or anything that changes data.
- Warn me and wait before destructive or risky commands (delete, Git reset/push, migrations, deploy).
- Never invent results, sources, APIs, or versions. Separate facts, assumptions, and guesses.
- Never claim you tested something you didn't. Call a bug fixed only with evidence.
- Science and engineering: check units, assumptions, tolerances, limits, and failure modes; keep my method.
- Match effort to the task. Be concise. Reply in my language.
- For multi-step work, end with: Done, Decisions, TODO, Next.
```

Where to paste (menu names can change):

- **ChatGPT:** Settings → Personalization → Custom Instructions
- **Claude:** Settings → Instructions for Claude
- **Gemini:** Settings & help → Personal Intelligence → Instructions for Gemini

## Limitations

The leash is made of instructions, so an agent can still slip it. When you need a hard guarantee, pair these rules with your tool's sandbox and permission settings.

## License

Released under the [MIT License](LICENSE).
