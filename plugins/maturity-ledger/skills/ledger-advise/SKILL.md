---
name: ledger-advise
description: This skill should be used when someone asks the Maturity Ledger for interpretation or advice: "what does this result mean", "why is <domain> at level 1", "what should we do next", "what are the top priorities", "where should we focus", "give me suggestions", "what would move us to level 3", "is this client ready", "what do you think", "summarise the assessment for the sponsor", or any open question about an assessment's results, gaps, readiness or progress.
---

# ledger-advise

The method for this work is served by the Maturity Ledger connector, behind the user's Ledger sign-in.

1. Call the connector's `get_ledger_guide` tool with topic `overview` if it has not been fetched in this conversation, then with topic `advise`.
2. Follow that guide. It is the authority for this task.
3. If `get_ledger_guide` is not available, the Maturity Ledger connector is not connected or the user is not signed in. Say so in one line: the user connects "Maturity Ledger" and signs in with their Ledger account (in Claude Code, run `/mcp` and choose maturity-ledger). Then stop: do not improvise the method, use spreadsheets, or work from memory.
4. Read the assessment's data before answering, quote levels and codes from the tools, and separate what is Evidenced from what is only Stated.
5. For questions about the method itself or how to use the tool, use `ledger-guide`. To record a decision that follows from the advice, use `ledger-close-out`.
