---
name: ledger-series
description: This skill should be used when someone works with assessment series in the Maturity Ledger: "create a series", "start a baseline for <subject>", "start the follow-up", "reassess <team>", "new assessment in the same series", "bring the same people", "show the progress of the series", "how did we move since the baseline", "set the labels", "find the series for product X", "archive this series", "archive or restore an assessment", or "delete this assessment".
---

# ledger-series

The method for this work is served by the Maturity Ledger connector, behind the user's Ledger sign-in.

1. Call the connector's `get_ledger_guide` tool with topic `overview` if it has not been fetched in this conversation, then with topic `series`.
2. Follow that guide. It is the authority for this task.
3. If `get_ledger_guide` is not available, the Maturity Ledger connector is not connected or the user is not signed in. Say so in one line: the user connects "Maturity Ledger" and signs in with their Ledger account (in Claude Code, run `/mcp` and choose maturity-ledger). Then stop: do not improvise the method, use spreadsheets, or work from memory.
4. Once the assessment exists, continue with `ledger-start` (charter, context, stakeholders) or `ledger-journey` (next step).
5. Offer to archive before deleting, and delete only on an explicit request from an owner.
