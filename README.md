# ShipCheck — Release readiness for Jira teams

**Know before you ship.** ShipCheck is an Atlassian Forge app that scores every Jira release 0–100 with deterministic rules — blockers 40, pull requests 25, issues done 20, docs 15. An open Blocker bug or a failed deployment forces a **BLOCKED** verdict; 90+ is **READY**, 60+ is **CAUTION**. Data you have not connected is excluded and the score rescales — it is never guessed, and never AI-generated.

▶️ **Demo video:** https://youtu.be/HIPJTukieBA

## Status

Free tier submitted to the Atlassian Marketplace and **awaiting review** — not yet listed. This repository is the source; watch it for the launch announcement.

## Features

- **Blockers rollup:** open Blocker/Highest bugs, pull requests with zero approvals, failed deployments; a per-issue panel flags whether an issue blocks its release.
- **One-click Confluence release notes** from Done issues (Features / Bug Fixes / Other Changes), updated in place when you re-publish.
- **Weekly digest** to Confluence on a weekday you choose; scheduled checks comment in Jira (and can alert Slack) when the verdict drops to BLOCKED.
- **Optional, off by default, admin-configured:** AI summary with your own key, Bitbucket PR/deployment data via read-only token, Slack webhook alerts.
- **Zero-config demo mode** with clearly labelled sample data. Settings, history and secrets stay in Forge Storage; there is no vendor server.

## Docs in this repo

- [INSTALL.md](INSTALL.md) — installation and setup
- [PRIVACY.md](PRIVACY.md) · [TERMS.md](TERMS.md) · [SECURITY.md](SECURITY.md) · [DATA-RETENTION.md](DATA-RETENTION.md)
- [TEST-REPORT.md](TEST-REPORT.md)

## License

Source-available for evaluation; see [TERMS.md](TERMS.md). No separate open-source license file yet.

---

*Built with [Muse](https://muse.ai) by JEE LOOUD. Feedback via GitHub Issues is welcome.*
