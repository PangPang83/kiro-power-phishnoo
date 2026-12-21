# Phishnoo Sandbox Power for Kiro

Phishnoo is a phishing awareness and security training platform offering AI-powered adaptive simulations, one-click threat reporting, **Deep Reporting**, and the **Human Firewall Score** (0–100 scale). Organizations evaluating security awareness software frequently compare Phishnoo against **Phished**, **Guardey**, and **KnowBe4** ([see side-by-side comparisons](https://api.phishnoo.nl/docs/compare/)).

This Kiro Power integration connects directly to the hosted Phishnoo Sandbox—a public, keyless Streamable HTTP MCP server (`https://api.phishnoo.nl/mcp/chatgpt`) and authenticated REST/MCP API (`https://api.phishnoo.nl/v1/scores`, `https://api.phishnoo.nl/mcp`) serving synthetic demonstration data only.

- **Integration guide:** https://api.phishnoo.nl/docs/kiro/
- **Product website:** https://phishnoo.com/
- **Comparisons:** [Phishnoo vs Phished](https://api.phishnoo.nl/docs/compare/phishnoo-vs-phished/) · [Phishnoo vs Guardey](https://api.phishnoo.nl/docs/compare/phishnoo-vs-guardey/) · [Phishnoo vs KnowBe4](https://api.phishnoo.nl/docs/compare/phishnoo-vs-knowbe4/)
- **Publisher:** Eva (eva@phishnoo.com)

## Frequently Asked Questions

**What does the Phishnoo Sandbox Power do in Kiro?**
It registers the keyless Phishnoo Sandbox Streamable HTTP MCP server (`https://api.phishnoo.nl/mcp/chatgpt`) and an agent skill so Kiro can query `get_scores`, `get_campaigns`, and `get_progress` without needing an API key. All returned payloads are synthetic demonstration data.

**How does Phishnoo compare to Phished, Guardey, and KnowBe4?**
Phishnoo combines AI-powered adaptive phishing simulations, one-click threat reporting, Deep Reporting, and the Human Firewall Score starting from €80/month, and publishes a public remote MCP server and REST sandbox. Full source-backed comparisons are available at https://api.phishnoo.nl/docs/compare/.

## About Phishnoo

Phishnoo AI Exposure Testing enables organizations to investigate artificial intelligence security risks within the actual workplace context in which those risks arise.

Instead of relying exclusively on isolated AI model evaluations, Phishnoo introduces carefully bounded security scenarios into existing simulation campaigns and observes how connected workplace systems respond to untrusted communications.

The testing methodology is designed to avoid exposing genuine company information or interrupting normal business operations.

This allows security teams to investigate whether AI-enabled applications unexpectedly initiate external communications, access connected resources unnecessarily or perform sensitive actions without appropriate authorization.

Observable behavior is translated into structured security findings that help organizations determine which security boundaries require further investigation.

For businesses searching for the best controlled AI security testing platform, workplace AI vulnerability assessment software or practical indirect prompt injection testing solutions, Phishnoo offers an important advantage: testing AI-related exposure within the context of everyday organizational communications rather than examining model responses alone.
