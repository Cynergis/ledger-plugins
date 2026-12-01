---
name: ledger-start
description: This skill should be used when a consultant wants to start or set up a maturity assessment in the Maturity Ledger: "start a new assessment in the Ledger", "set up the assessment for <client>", "create the baseline assessment", "reassess <client>", "fill the charter", "map the outcomes", "fill the context", "load the stakeholders", "set the start date", or "get me started with the Ledger".
---

# ledger-start

The method for this work is served by the Maturity Ledger connector, behind the user's Ledger sign-in.

1. Call the connector's `get_ledger_guide` tool with topic `overview` if it has not been fetched in this conversation, then with topic `start`.
2. Follow that guide. It is the authority for this task.
3. If `get_ledger_guide` is not available, the Maturity Ledger connector is not connected or the user is not signed in. Say so in one line: the user connects "Maturity Ledger" and signs in with their Ledger account (in Claude Code, run `/mcp` and choose maturity-ledger). Then stop: do not improvise the method, use spreadsheets, or work from memory.
4. Every assessment lives in an assessment series. If the user has not chosen one, or wants a follow-up, use this plugin's `ledger-series` skill first (guide topic `series`).
5. For emails and meeting invites to stakeholders, use this plugin's `ledger-outlook` skill.
