<p align="center">
  <img src="./assets/icon.png" alt="Agent Skills Icon" width="96" />
</p>

<h1 align="center">Agent Skills</h1>

<p align="center">
  A small set of practical skills and rules to get better, more honest help from AI agents.
</p>

This repository collects general-purpose skills and rules that work with Antigravity, Claude Code, Cursor, Codex, and any agent that reads `SKILL.md` or `AGENTS.md` files. Everything here is meant to help you learn, think, and verify your work instead of letting AI blindly do everything for you.

## Skills and rules included

* [**hands-on-coding-coach**](./hands-on-coding-coach): Locks your code files by default so you write and debug every line yourself. The agent guides you with plain steps and search tips, and only edits code when you explicitly say `don't worry, code`.
* [**thesis-writing-coach**](./thesis-writing-coach): An interactive thesis writing coach based on Evans, Gruba, and Zobel (*How to Write a Better Thesis*). It helps you plan chapters, answer guiding questions, and tighten drafts without writing the thesis for you.
* [**presentation-coach**](./presentation-coach): A slide review, deck planning, and speaker coaching skill based on J. Paul Robinson's *Presentation 101* (Purdue University, non-commercial educational attribution).
* [**honest-advisor**](./honest-advisor): Keeps AI feedback direct and objective. It stops empty praise, blind agreement, and flip-flopping when you push back.
* [**verify-before-replying**](./verify-before-replying): Forces live web checks, recent date filtering, and direct source links whenever you ask about jobs, prices, product versions, or other changing information.

## How to use

**In Antigravity**
* Copy plugin folders (`hands-on-coding-coach`, `honest-advisor`, `verify-before-replying`) into `~/.gemini/config/plugins/`.
* Copy skill folders (`thesis-writing-coach`, `presentation-coach`) into `~/.gemini/config/skills/` for global use, or into `<your-project>/.agents/skills/` for one project.

**In Cursor, Claude Code, Codex, or other agents**
* For rules, copy the text inside `rules/AGENTS.md` into your `AGENTS.md`, `CLAUDE.md`, or `.cursor/rules/` file.
* For skills, copy the skill folder (`SKILL.md` and any `references/` folder) into your agent's skills directory (for example, `.claude/skills/` or `.agents/skills/`).

## License

MIT License (see [LICENSE](./LICENSE)).

Please note that `presentation-coach` adapts concepts from J. Paul Robinson's *Presentation 101 for Graduate Students* (Purdue University), which is free for non-commercial use with source attribution.
