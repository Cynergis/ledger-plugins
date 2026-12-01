# Maturity Ledger plugin

Lets Claude run maturity assessments held in the **Maturity Ledger by Cynergis**, from setting up a client and designing a profile to the readout and the follow-up. Say **"Hi Ledger"** to start.

The plugin is a thin shell. The method (scoring rules, readiness controls, the eight-week journey, profile design, the workflows) is served by the Ledger's connector, `get_ledger_guide`, and is only readable after signing in with a Ledger account. Assessment data is read and written the same way, under the user's own Ledger roles.

## Install

**Claude Code** (terminal or IDE), inside Claude Code:

```
/plugin marketplace add Cynergis/ledger-plugins
/plugin install maturity-ledger@ledger-plugins
```

**Claude Desktop or Cowork:** download the `.plugin` file from the Ledger's "Use with Claude" page and open it to install.

## First use

Type **"Hi Ledger"**. The first time, the browser opens the Ledger sign-in; sign in with your Ledger account. Claude then shows your clients, where each active assessment stands, and the next actions.

In Claude Code, if the sign-in does not open by itself, run `/mcp`, choose `maturity-ledger` and sign in.

## Skills

| Skill | Use it for |
|---|---|
| `ledger` | Entry point: "Hi Ledger". Activates the plugin for the conversation, orients, routes |
| `ledger-guide` | Questions about the method and how to use the Ledger |
| `ledger-series` | Assessment series: baseline, follow-ups with the same people, labels, progress over time, archive and delete |
| `ledger-start` | Set up an assessment: charter, outcomes, context, stakeholders, evidence request |
| `ledger-journey` | Where things stand, next step, guided mode, interview planning, chasing evidence and follow-ups, status note |
| `ledger-process-session` | Transcript or notes → proposed levels, follow-ups, evidence; consultant confirmation |
| `ledger-close-out` | Gaps, readiness, recommendations, baselines, report, readout, comparison |
| `ledger-advise` | What a result means, priorities, suggestions and next steps, grounded in the assessment's data |
| `ledger-profiles` | Design or change a profile: domains, questions and level descriptions, level names, score model, gaps, readiness controls, KPIs, plan, deliverables |
| `ledger-admin` | Clients, organizations, teams, people and roles, sharing and discoverability, access requests, label definitions |
| `ledger-outlook` | Interview and workshop invites, pre-reads, evidence and follow-up emails as links that open in Outlook to review and send; never sends |

## Requirements

- A Maturity Ledger account with access to at least one client (assessments.cynergis.com).
- For Outlook links: Outlook for Mac for emails; a Microsoft 365 work account for meeting invites.
