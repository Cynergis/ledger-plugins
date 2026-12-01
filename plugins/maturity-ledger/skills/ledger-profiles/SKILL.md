---
name: ledger-profiles
description: This skill should be used when someone wants to create or change what a Maturity Ledger assessment measures: "create a new profile", "build a questionnaire for <subject>", "help me design a new assessment", "add a domain", "add a question", "reword question UO3", "change the level names", "add a gap", "link this question to a gap", "add a readiness control", "make a version of the profile for <client>", "copy the standard profile", "change the score model", or "set up the KPIs, plan or deliverables of a profile".
---

# ledger-profiles

The method for this work is served by the Maturity Ledger connector, behind the user's Ledger sign-in.

1. Call the connector's `get_ledger_guide` tool with topic `overview` if it has not been fetched in this conversation, then with topic `profiles`.
2. Follow that guide. It is the authority for this task.
3. If `get_ledger_guide` is not available, the Maturity Ledger connector is not connected or the user is not signed in. Say so in one line: the user connects "Maturity Ledger" and signs in with their Ledger account (in Claude Code, run `/mcp` and choose maturity-ledger). Then stop: do not improvise the method, use spreadsheets, or work from memory.
4. Agree the outline with the user in the conversation (level names, domains, two sample questions, score model) before writing anything to the Ledger.
5. Fetch the `tools` guide before the first write, and confirm before changing a profile that assessments already use.
