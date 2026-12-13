# Runbooks

How to check, deploy and repair the portfolio **by hand, without an AI assistant and, where
possible, without network**. Structure, tests and editing rules are in the
[README](../../README.md); content rules in [AGENTS.md](../../AGENTS.md).

| Runbook | Use it when |
|---|---|
| [operations.md](operations.md) | Setting up a machine, the everyday flow, deploying, the scheduled checks, governance |
| [troubleshooting.md](troubleshooting.md) | The site is down or wrong, a check is red, a link broke |
| [recovery.md](recovery.md) | Roll back a bad deploy, something private got published |

## Thirty-second triage

| Symptom | Go to |
|---|---|
| The live site is down or shows an old version | [troubleshooting › The live site](troubleshooting.md#the-live-site) |
| A PR cannot be merged (`test` red) | [troubleshooting › Checks](troubleshooting.md#checks) |
| The weekly `external-links` job is red | [troubleshooting › Checks](troubleshooting.md#checks) |
| Personal data or a private document was published | [recovery › Something private was published](recovery.md#something-private-was-published) |
| A bad change is live | [recovery › Roll back](recovery.md#roll-back-a-bad-deploy) |
