---
name: ledger-close-out
description: This skill should be used when a consultant is closing a Maturity Ledger assessment or reporting on it: "review the gaps", "decide the gaps", "check readiness", "MVR note", "set the recommendations", "build the roadmap", "set the KPI baselines", "calibrate the scores", "write the assessment report", "prepare the readout", "clean gap export", or "compare with the last assessment".
---

# ledger-close-out

The method for this work is served by the Maturity Ledger connector, behind the user's Ledger sign-in.

1. Call the connector's `get_ledger_guide` tool with topic `overview` if it has not been fetched in this conversation, then with topic `close-out`.
2. Follow that guide. It is the authority for this task.
3. If `get_ledger_guide` is not available, the Maturity Ledger connector is not connected or the user is not signed in. Say so in one line: the user connects "Maturity Ledger" and signs in with their Ledger account (in Claude Code, run `/mcp` and choose maturity-ledger). Then stop: do not improvise the method, use spreadsheets, or work from memory.
4. For emails and meeting invites to stakeholders, use this plugin's `ledger-outlook` skill.
