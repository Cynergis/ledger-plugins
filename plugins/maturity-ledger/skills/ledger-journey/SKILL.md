---
name: ledger-journey
description: This skill should be used when a consultant asks where a Maturity Ledger assessment stands or what to do next: "where are we on the assessment", "what's next", "guide me through the engagement", "status of <client>", "who haven't we talked to", "plan the interviews", "schedule the sessions", "prepare session S03", "chase the evidence", "which follow-ups are open", "write the weekly status note", or "walk me through the Ledger".
---

# ledger-journey

The method for this work is served by the Maturity Ledger connector, behind the user's Ledger sign-in.

1. Call the connector's `get_ledger_guide` tool with topic `overview` if it has not been fetched in this conversation, then with topic `navigate`.
2. Follow that guide. It is the authority for this task.
3. If `get_ledger_guide` is not available, the Maturity Ledger connector is not connected or the user is not signed in. Say so in one line: the user connects "Maturity Ledger" and signs in with their Ledger account (in Claude Code, run `/mcp` and choose maturity-ledger). Then stop: do not improvise the method, use spreadsheets, or work from memory.
4. For emails and meeting invites to stakeholders, use this plugin's `ledger-outlook` skill.
