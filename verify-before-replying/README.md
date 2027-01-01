# Verify Before Replying

A rule that stops AI agents from recommending expired job postings, broken links, old prices, or outdated product versions from memory or search snippets.

## How it works

Whenever you ask about jobs, prices, availability, news, deadlines, or software versions, the agent must run a fresh search anchored to today's date, filter for recent results, open the actual destination page to confirm it is still active, and share direct links with observed dates. If a website blocks access or hides its date, the agent marks it clearly as unverified instead of guessing.

## Files

* `rules/AGENTS.md`: the main rule file you can copy into any AI agent.
* `plugin.json`: manifest file for Antigravity plugins.
