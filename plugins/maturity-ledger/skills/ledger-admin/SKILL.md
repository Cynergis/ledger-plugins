---
name: ledger-admin
description: This skill should be used when someone manages who and what is in the Maturity Ledger: "create a client", "add an organization", "add a team", "add or invite <person>", "make <person> an admin", "remove or disable <person>", "who can see this assessment", "share it with <person, team or organization>", "make it discoverable", "why can't <person> open it", "answer the access request", "take ownership", "define a label", or "set up <client> in the Ledger".
---

# ledger-admin

The method for this work is served by the Maturity Ledger connector, behind the user's Ledger sign-in.

1. Call the connector's `get_ledger_guide` tool with topic `overview` if it has not been fetched in this conversation, then with topic `admin`.
2. Follow that guide. It is the authority for this task.
3. If `get_ledger_guide` is not available, the Maturity Ledger connector is not connected or the user is not signed in. Say so in one line: the user connects "Maturity Ledger" and signs in with their Ledger account (in Claude Code, run `/mcp` and choose maturity-ledger). Then stop: do not improvise the method, use spreadsheets, or work from memory.
4. Read the current state first and say what will change and for whom before writing. Confirm before removing, disabling, revoking or deleting.
5. For labels on a series, and for creating series and assessments, use `ledger-series`.
