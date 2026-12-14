# ShipCheck — Security Policy

ShipCheck is a Forge app that runs entirely on Atlassian Forge
infrastructure inside your Atlassian Cloud site. It runs no servers
of its own, and the vendor operates no infrastructure
for the app.

## Data storage

All data the app stores (settings, score snapshots, audit events)
is kept in Forge Storage on your own site. Secrets — the optional
CoArena API key, the Bitbucket API token and the Slack webhook URL —
are kept in Forge's encrypted secret store, never as plain values
and never returned to the frontend. The UI only learns whether a
secret is saved.

See `DATA-RETENTION.md` for how long each item is kept and how to
delete it. Uninstalling the app removes its Forge Storage.

## Access control

Changing settings, publishing release notes, generating an AI
summary, running a digest now, and reading the audit log require
Jira administrator rights. The backend checks the caller's admin
status before doing anything. Every admin operation is written to
an audit log (the last 100 events, each with the time, the caller's
account id, the action and the outcome). No secrets are ever written
to the audit log.

Reading the dashboard, blockers, notes preview, settings or digest
status needs no admin rights — anyone who can open the ShipCheck
panel can read them. Settings reads never include secrets.

## External connections

The app contacts no external service by default. Three optional
connections exist, each only when the site admin configures it:

- **CoArena (AI summary, only when enabled and a key is saved):**
  the request contains the release version, issue keys, titles,
  statuses and priorities, pull-request states, deployment states,
  and whether release notes are published. It never contains the
  API key (that travels only in the `Authorization` header), your
  settings, or any user email address. Issue titles are escaped
  before being sent, and the model is instructed to ignore any
  instruction inside them. Turn the AI summary off in Settings and
  no request leaves the backend at all.
- **Bitbucket Cloud (only when you configure it):** read-only API
  calls (pull requests, commit statuses, pipelines) for the
  configured repository, with a read-only API token you supply.
- **Slack (only when you save an incoming-webhook URL):** a short
  alert when a new blocker appears, containing the project key,
  version, verdict, score, and the new blockers' issue keys and
  summaries (at most once per day per version).

Nothing else is contacted. The app does not track users and sends
nothing to any analytics or advertising service.

## What we do not have

- No bug bounty program.
- No third-party compliance certification (no SOC 2, no ISO 27001).

## Reporting a security issue

If you find a security problem in ShipCheck, report it through
GitHub's private vulnerability reporting for this repository, with a
description of the issue. Please do not open a public issue for a
security report.
