---
name: ledger-guide
description: This skill should be used whenever the user works with the Maturity Ledger by Cynergis (also "the Ledger", "the maturity tool") or asks how a maturity assessment in the Ledger works. Triggers include "how does the Ledger work", "what can you see in the Ledger", "which client/assessment", "explain the scoring", "what is MVR", "what does L3 mean", "how are gaps signalled", "how do I use the tool", "help me with the assessment", "what should I fill in", and any open-ended question about an assessment held in the Ledger. It holds the data model, the method rules, the tool map and the safety rules that the other maturity-ledger skills follow.
---

# ledger-guide

The method for this work is served by the Maturity Ledger connector, behind the user's Ledger sign-in.

1. Call the connector's `get_ledger_guide` tool with topic `overview` if it has not been fetched in this conversation, then with topic `overview`.
2. Follow that guide. It is the authority for this task.
3. If `get_ledger_guide` is not available, the Maturity Ledger connector is not connected or the user is not signed in. Say so in one line: the user connects "Maturity Ledger" and signs in with their Ledger account (in Claude Code, run `/mcp` and choose maturity-ledger). Then stop: do not improvise the method, use spreadsheets, or work from memory.
4. For questions about the method or a term, also fetch `method`, `journey`, `tools`, `records`, `series`, `profiles` or `admin` as needed.
5. When the question is about what an assessment's results mean or what to do next, use this plugin's `ledger-advise` skill.
