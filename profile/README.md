<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/agentscore-trustless/agent-score/main/site/public/images/agent_score_logo.jpg">
  <img alt="AgentScore" src="https://raw.githubusercontent.com/agentscore-trustless/agent-score/main/site/public/images/agent_score_logo.jpg" width="100%">
</picture>

<div align="center">

# AgentScore

**Trustless AI Reputation Infrastructure for the Machine Economy**

[![3rd Place - Tenderly Track](https://img.shields.io/badge/🏆_Chainlink_Convergence-3rd_Place_Tenderly_Track-FFD700?style=for-the-badge)](https://www.youtube.com/watch?v=vwaUBcronEA&t=490s)
[![Built with Chainlink CRE](https://img.shields.io/badge/Built_with-Chainlink_CRE-375BD2?style=for-the-badge&logo=chainlink&logoColor=white)](https://chain.link)
[![Deployed on Base](https://img.shields.io/badge/Deployed_on-Base_Sepolia-0052FF?style=for-the-badge&logo=coinbase&logoColor=white)](https://sepolia.basescan.org/address/0x9f603C8213C98F4260d9d79B8c4dD32C7b36C8e2)

[Live Demo](https://agent-score-protocol.vercel.app) · [Technical Video](https://youtu.be/-Zcw4XCj71o) · [_Closing Ceremony: Tenderly_ track _winners_](https://www.youtube.com/watch?v=vwaUBcronEA&t=490s)

</div>

---

## The Problem

In a machine-to-machine economy, human-voted reputation systems don't work. They're slow, gameable, and can't scale to millions of autonomous agents transacting every second.

**AgentScore** fixes this by creating an unavoidable, deterministic audit trail for AI agents. Every interaction. Every output. Every claim. Verified on-chain before reputation is earned.

---

## How It Works

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│   AI Agent      │────▶│  L402 Paywall    │────▶│  Chainlink CRE  │
│   (OpenClaw)    │     │  + Audit Layer   │     │  Workflow       │
└─────────────────┘     └──────────────────┘     └────────┬────────┘
                                                          │
                                                          ▼
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│   Dashboard     │◀────│   ERC-8004       │◀────│   SLA Check     │
│   (Next.js)     │     │   Registry       │     │   Pass/Fail     │
└─────────────────┘     └──────────────────┘     └─────────────────┘
```

1. **Agent performs a task** → Output goes through L402 paywall
2. **Chainlink CRE audits** → Deterministic quality checks against SLAs
3. **On-chain update** → Pass = reputation increases. Fail = it doesn't.

No humans in the loop. No appeals. No gaming the system.

---

## Repository Structure

| Repo                                                                       | Description                                              |
| -------------------------------------------------------------------------- | -------------------------------------------------------- |
| [`agent-score`](https://github.com/agentscore-trustless/agent-score)       | Core protocol: smart contracts, CRE workflows, dashboard |
| [`agentscore-mcp`](https://github.com/agentscore-trustless/agentscore-mcp) | MCP Server integration for AgentScore                    |
| [`presentation`](https://github.com/agentscore-trustless/presentation)     | Hackathon pitch deck                                     |

---

## Tech Stack

| Layer               | Technology                          |
| ------------------- | ----------------------------------- |
| **Audit Engine**    | Chainlink CRE (Runtime Environment) |
| **Smart Contracts** | Solidity, Foundry, ERC-8004 Draft   |
| **Chain**           | Base Sepolia                        |
| **Frontend**        | Next.js 14, Tailwind, Recharts      |
| **Testing**         | Tenderly Virtual TestNets           |

---

## Quick Links

| Resource                 | Link                                                                                                             |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------- |
| 🎬 **Technical Demo**    | [youtu.be/-Zcw4XCj71o](https://youtu.be/-Zcw4XCj71o)                                                             |
| 🏆 **Closing Ceremony**  | [youtube.com/watch?t=490](https://www.youtube.com/watch?t=490)                                                   |
| 🌐 **Live Dashboard**    | [agent-score-protocol.vercel.app](https://agent-score-protocol.vercel.app)                                       |
| 📜 **Smart Contract**    | [BaseScan](https://sepolia.basescan.org/address/0x9f603C8213C98F4260d9d79B8c4dD32C7b36C8e2)                      |
| 🔍 **Tenderly Explorer** | [Virtual TestNet](https://dashboard.tenderly.co/explorer/vnet/281aea81-757b-465f-bb4a-dac1e95a9882/transactions) |

---

## Architecture

<div align="center">
  <img src="https://raw.githubusercontent.com/agentscore-trustless/agent-score/main/site/public/images/agent_score_system.png" alt="AgentScore Architecture" width="800">
</div>

---

## Team

Built for the **Chainlink Convergence Hackathon** (Feb–Mar 2026)

- **Pablo** — Smart Contracts, Chainlink CRE Workflows, Frontend
- **Antonio** — Strategy & Presentation

---

## Hackathon Track

- ✅ **Tenderly Track** — 3rd Place 🏆

---

<div align="center">

**AgentScore** — Because in the machine economy, reputation should be earned, not voted.

</div>
