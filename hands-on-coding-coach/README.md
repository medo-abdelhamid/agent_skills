# Hands-On Coding Coach

A simple rule that stops AI agents from editing your code files by default. Instead of writing code for you, the agent helps you write, search, and debug every line yourself so you actually build coding fluency.

## How it works

When you ask for help with code (Python, C++, JavaScript, TypeScript, Dockerfiles, or config files), the agent will not create or edit those files and will not hand you copy-paste blocks. Instead, it breaks the task into small steps in plain English, tells you what to look up in the docs, gives you terminal tasks to run yourself, and walks you through debugging errors.

When you actually want the agent to write or edit code for a specific task, just say **`don't worry, code`**. Once that task is done, the lock turns back on automatically.

Non-code tasks like Markdown notes, READMEs, presentations, and read-only code reviews stay unlocked and work normally.

## Files

* `rules/AGENTS.md`: the main rule file you can copy into any AI coding agent.
* `plugin.json`: manifest file for Antigravity plugins.
