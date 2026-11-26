---
name: ledger-process-session
description: This skill should be used when a consultant has interview material to turn into scores in the Maturity Ledger: "process the interview", "process session S03", "the transcript is in", "score the session", "propose levels from these notes", "confirm the proposed levels", "review the evidence we received", or "log the follow-ups from the interview". Accepts a transcript, notes, a recording summary or an evidence document.
---

# ledger-process-session

The method for this work is served by the Maturity Ledger connector, behind the user's Ledger sign-in.

1. Call the connector's `get_ledger_guide` tool with topic `overview` if it has not been fetched in this conversation, then with topic `process-session`.
2. Follow that guide. It is the authority for this task.
3. If `get_ledger_guide` is not available, the Maturity Ledger connector is not connected or the user is not signed in. Say so in one line: the user connects "Maturity Ledger" and signs in with their Ledger account (in Claude Code, run `/mcp` and choose maturity-ledger). Then stop: do not improvise the method, use spreadsheets, or work from memory.
4. For emails and meeting invites to stakeholders, use this plugin's `ledger-outlook` skill.
