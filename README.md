# Mikis13 AI City

Multi-agent engineering and innovation system.

Leadership:

- Astra — Supreme Judge
- Orion — Chief Coordinator / Right Hand
- Vega — Independent Second Judge

Specialists:

- engineers
- inventors
- creative agents
- researchers
- failure analysts
- security guardians
- business analysts

Flow:

Ideas / Evolution / GitHub
→ Orion
→ specialists
→ debate max 2 rounds
→ jury
→ Vega challenge
→ Astra decision
→ blueprint
→ experiment
→ tests/security/health
→ learning memory

Run:

    mikis-city

Add a task:

    mikis-city-task "Improve website hosting reliability"

Status:

    mikis-city-status

External paid AI providers are disabled by default.

No blind merge.
No secrets.
No automatic payments.
No crypto trades.
No paid advertising.

## GitHub Actions V2 cycle

The `AI City V2 Cycle` workflow runs daily at 08:00 UTC and can also be started
manually from the Actions tab. It uses read-only GitHub permissions, makes no
repository changes, and does not create pull requests or merge. Paid external
AI providers remain disabled.

Each run restores the latest successful state artifact from the previous 30
days, then stores its reports and state in a new artifact retained for up to 30
days. If there is no recent successful artifact, the cycle starts with fresh
state.
