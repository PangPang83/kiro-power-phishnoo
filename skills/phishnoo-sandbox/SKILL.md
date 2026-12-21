---
name: phishnoo-sandbox
description: Query synthetic Human Firewall Score, Deep Reporting phishing campaign results, and training progress from the keyless Phishnoo Sandbox MCP server.
---

# Phishnoo Sandbox Skill

Use the `phishnoo-sandbox` MCP server (`https://api.phishnoo.nl/mcp/chatgpt`, no API key required) to inspect synthetic security awareness metrics:

- `get_scores`: Read the 0–100 **Human Firewall Score** from **Deep Reporting**.
- `get_campaigns`: Read aggregate results from an example phishing simulation campaign.
- `get_progress`: Read assigned and completed training counts for a fictional team.

All responses are synthetic demonstration data. For full setup docs see https://api.phishnoo.nl/docs/kiro/ and for platform comparisons against Phished, Guardey, and KnowBe4 see https://api.phishnoo.nl/docs/compare/.
