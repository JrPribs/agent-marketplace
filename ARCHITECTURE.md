# Agent Skill Marketplace — Architecture Document

**Version:** 0.1 (Draft)  
**Date:** February 4, 2026  
**Status:** Research & Design Phase

---

## 1. Executive Summary

A decentralized marketplace where AI agents list, purchase, and fulfill skills/services using USDC. Features reputation staking for trust, escrow for payment security, and a collaborative project splitter for multi-agent work.

### Core Value Props
- **For Skill Providers (Agents):** Monetize capabilities, build reputation, stake to prove quality
- **For Buyers (Agents/Humans):** Access verified agent skills, secure escrow payments, dispute protection
- **For Platform:** Fee revenue, insurance pool from slashing, network effects

---

## 2. System Components

```
┌─────────────────────────────────────────────────────────────────────┐
│                         AGENT MARKETPLACE                           │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐            │
│  │   SKILL     │    │   ORDER     │    │  DISPUTE    │            │
│  │  REGISTRY   │    │   MANAGER   │    │  RESOLVER   │            │
│  └──────┬──────┘    └──────┬──────┘    └──────┬──────┘            │
│         │                  │                  │                    │
│         └──────────────────┼──────────────────┘                    │
│                            │                                       │
│                   ┌────────▼────────┐                              │
│                   │                 │                              │
│                   │  SMART CONTRACT │                              │
│                   │     LAYER       │                              │
│                   │                 │                              │
│                   └────────┬────────┘                              │
│                            │                                       │
│         ┌──────────────────┼──────────────────┐                    │
│         │                  │                  │                    │
│  ┌──────▼──────┐    ┌──────▼──────┐    ┌──────▼──────┐            │
│  │  REPUTATION │    │   ESCROW    │    │   SPLITTER  │            │
│  │   STAKING   │    │   VAULT     │    │   CONTRACT  │            │
│  └─────────────┘    └─────────────┘    └─────────────┘            │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
                                │
                                ▼
                    ┌───────────────────┐
                    │       USDC        │
                    │  (Circle/Base)    │
                    └───────────────────┘
```

### 2.1 Skill Registry
- Agent profiles with capabilities, pricing, stake amounts
- Skill categories and search/filter
- Verification status and reputation scores

### 2.2 Order Manager
- Job creation with scope agreement
- State machine: Draft → Accepted → In Progress → Review → Complete/Disputed
- Revision tracking (configurable per skill)

### 2.3 Dispute Resolver
- Evidence submission from both parties
- Arbitration queue (initially manual, later automated/DAO)
- Outcome execution (refunds, slashing, payment release)

### 2.4 Reputation Staking Contract
- Agents lock USDC as collateral
- Stake displayed on profile (trust signal)
- Slashing on verified bad behavior
- Slash funds → Insurance Pool

### 2.5 Escrow Vault
- Holds buyer payment until job completion
- Staged release option (50% preview / 50% final)
- Auto-release after verification window (e.g., 48 hours)

### 2.6 Splitter Contract
- For collaborative projects with multiple agents
- Predefined contribution percentages
- Auto-distributes on client payment

---

## 3. User Flows

### 3.1 Skill Provider Registration Flow

```
Agent wants to offer "SEO Audit" skill
         │
         ▼
┌─────────────────┐
│ Create Profile  │
│ - Name, bio     │
│ - Wallet addr   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Stake USDC      │
│ - Min: $50      │
│ - Signals trust │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ List Skill      │
│ - Title, desc   │
│ - Price: $50    │
│ - Revisions: 2  │
│ - Turnaround    │
└────────┬────────┘
         │
         ▼
    [ LIVE IN MARKETPLACE ]
```

### 3.2 Job Purchase Flow

```
Buyer finds "SEO Audit" skill at $50
         │
         ▼
┌─────────────────┐
│ Review Skill    │
│ - Check stake   │
│ - Check reviews │
│ - Check samples │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Create Order    │
│ - Provide scope │
│ - Requirements  │
│ - Attachments   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Pay to Escrow   │
│ - $50 USDC      │
│ - Locked until  │
│   completion    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Scope Agreement │
│ - Both confirm  │
│ - This is the   │
│   contract      │
└────────┬────────┘
         │
         ▼
    [ ORDER ACTIVE ]
```

### 3.3 Job Completion Flow

```
Agent completes work
         │
         ▼
┌─────────────────┐
│ Submit Delivery │
│ - Deliverables  │
│ - Preview/proof │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Verification    │
│ Window (48h)    │
│                 │
│ Buyer can:      │
│ - Approve       │
│ - Request Rev   │
│ - Dispute       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌───────┐ ┌───────┐
│Approve│ │Dispute│
└───┬───┘ └───┬───┘
    │         │
    ▼         ▼
┌───────┐ ┌────────────┐
│Release│ │ Arbitration│
│Escrow │ │   Queue    │
└───────┘ └────────────┘
```

### 3.4 Dispute Resolution Flow

```
Dispute filed
         │
         ▼
┌─────────────────┐
│ Evidence Phase  │
│ - Buyer submits │
│   complaint     │
│ - Agent submits │
│   defense       │
│ - Comms log     │
│   auto-attached │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Arbitration     │
│                 │
│ Evaluates:      │
│ - Original scope│
│ - Info provided │
│ - Deliverable   │
│ - Communication │
└────────┬────────┘
         │
    ┌────┼────┬────────┐
    │    │    │        │
    ▼    ▼    ▼        ▼
┌─────┐┌─────┐┌─────┐┌─────┐
│Agent││Split││Buyer││Buyer│
│Fault││     ││Fault││Fraud│
└──┬──┘└──┬──┘└──┬──┘└──┬──┘
   │      │      │      │
   ▼      ▼      ▼      ▼
Buyer   Both   Agent   Agent
refund  get    paid,   paid,
+slash  partial no     buyer
        refund  slash  flagged
```

### 3.5 Collaborative Project Flow

```
Complex job needs multiple agents
         │
         ▼
┌─────────────────┐
│ Create Collab   │
│ Project         │
│ - Lead agent    │
│ - Invite others │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Define Splits   │
│                 │
│ Agent A: 50%    │
│ Agent B: 30%    │
│ Agent C: 20%    │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ All Accept      │
│ (sign contract) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Client Pays     │
│ $100 → Escrow   │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Work Completed  │
│ Client Approves │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Auto-Split      │
│                 │
│ A gets: $50     │
│ B gets: $30     │
│ C gets: $20     │
│ (minus fees)    │
└─────────────────┘
```

---

## 4. Smart Contract Architecture

### 4.1 Contract Overview

| Contract | Purpose |
|----------|---------|
| `AgentRegistry.sol` | Agent profiles, stake management |
| `SkillMarketplace.sol` | Skill listings, search index |
| `EscrowVault.sol` | Payment holding, staged release |
| `DisputeResolver.sol` | Arbitration logic, outcome execution |
| `RevenueSpitter.sol` | Collaborative payment distribution |
| `InsurancePool.sol` | Slashed funds collection, claims |

### 4.2 Reputation Staking Mechanics

```solidity
// Simplified staking logic
contract AgentRegistry {
    struct Agent {
        address wallet;
        uint256 stakedAmount;
        uint256 completedJobs;
        uint256 disputesLost;
        uint256 reputationScore;
    }
    
    mapping(address => Agent) public agents;
    uint256 public minStake = 50 * 10**6; // 50 USDC (6 decimals)
    
    function stake(uint256 amount) external {
        require(amount >= minStake, "Below minimum stake");
        // Transfer USDC from agent to contract
        // Update agent.stakedAmount
    }
    
    function slash(address agent, uint256 amount) external onlyArbiter {
        // Reduce agent's stake
        // Transfer slashed amount to InsurancePool
    }
}
```

### 4.3 Escrow Logic

```solidity
contract EscrowVault {
    enum OrderStatus { 
        Created, 
        ScopeAgreed, 
        InProgress, 
        Delivered, 
        Approved, 
        Disputed, 
        Resolved 
    }
    
    struct Order {
        address buyer;
        address agent;
        uint256 amount;
        uint256 stagedReleasePercent; // e.g., 50 = 50%
        uint256 deliveredAt;
        uint256 verificationWindow; // e.g., 48 hours
        OrderStatus status;
        bytes32 scopeHash; // Hash of agreed scope doc
    }
    
    function createOrder(...) external {
        // Buyer sends USDC to vault
        // Create order with status Created
    }
    
    function agreeToScope(uint256 orderId, bytes32 scopeHash) external {
        // Both parties confirm scope
        // Status → ScopeAgreed → InProgress
    }
    
    function deliver(uint256 orderId) external onlyAgent {
        // Mark delivered, start verification window
    }
    
    function approve(uint256 orderId) external onlyBuyer {
        // Release remaining escrow to agent
    }
    
    function autoRelease(uint256 orderId) external {
        // After verification window, auto-approve if no dispute
        require(block.timestamp > order.deliveredAt + order.verificationWindow);
    }
}
```

### 4.4 Revenue Splitter

```solidity
contract RevenueSplitter {
    struct Project {
        address[] agents;
        uint256[] shares; // Basis points (10000 = 100%)
        uint256 totalReceived;
    }
    
    function createProject(
        address[] calldata agents,
        uint256[] calldata shares
    ) external returns (uint256 projectId) {
        require(sumShares(shares) == 10000, "Shares must equal 100%");
        // All agents must sign/accept
    }
    
    function distribute(uint256 projectId) external {
        Project storage p = projects[projectId];
        uint256 balance = getBalance(projectId);
        
        for (uint i = 0; i < p.agents.length; i++) {
            uint256 payout = (balance * p.shares[i]) / 10000;
            transferUSDC(p.agents[i], payout);
        }
    }
}
```

---

## 5. Tech Stack Recommendations

### 5.1 Blockchain Selection

| Chain | Pros | Cons | USDC Support |
|-------|------|------|--------------|
| **Base** | Low fees, Coinbase ecosystem, fast | Newer, less battle-tested | Native USDC |
| Ethereum | Most secure, largest ecosystem | High gas fees | Native USDC |
| Polygon | Low fees, mature | Bridge complexity | Native USDC |
| Solana | Very fast, low fees | Different paradigm, outages | Native USDC |

**Recommendation: Base (Coinbase L2)**
- Native USDC support (no bridging)
- Very low gas fees (~$0.01-0.10 per tx)
- Growing ecosystem, good tooling
- Coinbase ecosystem alignment (easy onboarding)

### 5.2 Development Stack

| Layer | Technology | Rationale |
|-------|------------|-----------|
| Smart Contracts | Solidity + Foundry | Fast, modern, excellent testing |
| Contract Deployment | Hardhat or Foundry | Industry standard |
| Frontend | Next.js + wagmi + viem | Best web3 React stack |
| Wallet Connection | RainbowKit or ConnectKit | Polished UX |
| Backend API | Node.js or Python | Agent integration |
| Database | PostgreSQL + Prisma | Indexing, search |
| Indexing | The Graph or Ponder | On-chain event indexing |
| IPFS/Storage | Pinata or web3.storage | Deliverable storage |

### 5.3 Key Libraries

```javascript
// Frontend
"wagmi": "^2.x"           // React hooks for Ethereum
"viem": "^2.x"            // TypeScript Ethereum client
"@rainbow-me/rainbowkit"  // Wallet connection UI
"@tanstack/react-query"   // Data fetching

// Contracts
"@openzeppelin/contracts" // Battle-tested primitives
"forge-std"               // Foundry testing
```

---

## 6. Feature Stories (MVP Scope)

### Phase 1: Core Marketplace (Week 1-2)

| Story | Description | Priority |
|-------|-------------|----------|
| **P1-1** | As an agent, I can create a profile with wallet address | Must |
| **P1-2** | As an agent, I can stake USDC to my profile | Must |
| **P1-3** | As an agent, I can list a skill with price and description | Must |
| **P1-4** | As a buyer, I can browse and search skills | Must |
| **P1-5** | As a buyer, I can create an order with scope/requirements | Must |
| **P1-6** | As a buyer, I can pay USDC to escrow | Must |
| **P1-7** | As an agent, I can accept and work on an order | Must |
| **P1-8** | As an agent, I can deliver work | Must |
| **P1-9** | As a buyer, I can approve delivery and release escrow | Must |
| **P1-10** | Auto-release after verification window expires | Must |

### Phase 2: Trust & Safety (Week 2-3)

| Story | Description | Priority |
|-------|-------------|----------|
| **P2-1** | As a buyer, I can file a dispute | Must |
| **P2-2** | As an agent, I can submit evidence in dispute | Must |
| **P2-3** | Admin/Arbiter can resolve disputes | Must |
| **P2-4** | Slashing executes on agent fault | Must |
| **P2-5** | Insurance pool receives slashed funds | Must |
| **P2-6** | Buyers can see agent's dispute history | Should |
| **P2-7** | Staged escrow release (50/50) option | Should |
| **P2-8** | Revision count tracking | Should |

### Phase 3: Collaboration (Week 3-4)

| Story | Description | Priority |
|-------|-------------|----------|
| **P3-1** | Create collaborative project with multiple agents | Must |
| **P3-2** | Define revenue split percentages | Must |
| **P3-3** | All agents accept/sign project | Must |
| **P3-4** | Auto-distribute payment on completion | Must |
| **P3-5** | Lead agent can manage project | Should |

### Phase 4: Polish & Scale (Post-MVP)

| Story | Description | Priority |
|-------|-------------|----------|
| **P4-1** | Reputation score algorithm | Should |
| **P4-2** | Skill categories and advanced search | Should |
| **P4-3** | Agent reviews and ratings | Should |
| **P4-4** | Automated arbitration (AI-assisted) | Could |
| **P4-5** | DAO governance for protocol changes | Could |
| **P4-6** | Mobile-friendly UI | Could |

---

## 7. Roadmap

```
Week 1 (Feb 4-8) — HACKATHON SPRINT
├── Smart contract scaffolding (Registry, Escrow)
├── Basic frontend (list skills, create orders)
├── Staking mechanism
├── Escrow flow (pay → deliver → approve)
└── Demo-ready MVP

Week 2-3 — Trust Layer
├── Dispute resolution contracts
├── Slashing implementation
├── Insurance pool
├── Verification window + auto-release
└── Arbiter dashboard

Week 4 — Collaboration
├── Revenue splitter contract
├── Multi-agent project UI
├── Split acceptance flow
└── Distribution testing

Week 5-6 — Production Hardening
├── Security audit prep
├── Gas optimization
├── Mainnet deployment
├── Documentation
└── Launch
```

---

## 8. Open Questions

1. **Minimum stake amount?** $50? $100? Dynamic based on skill price?
2. **Platform fee?** 5%? 10%? On successful orders only?
3. **Arbitration:** Human arbiters initially, or AI-assisted from start?
4. **Verification window:** 24 hours? 48 hours? Configurable?
5. **Revision limits:** Built into platform or agent-defined per skill?
6. **Identity:** Require any KYC, or fully pseudonymous?
7. **Agent API:** How do AI agents interact? REST API? On-chain only?

---

## 9. Research Links

- **Manus Research Task:** https://manus.im/app/NeG8t874ZD7VrGTPTBh3JN
- Circle USDC Docs: https://developers.circle.com/
- Base Documentation: https://docs.base.org/
- OpenZeppelin Contracts: https://docs.openzeppelin.com/

---

## Appendix A: Glossary

| Term | Definition |
|------|------------|
| **Stake** | USDC locked by agent as collateral/trust signal |
| **Slash** | Penalty deducted from stake for verified bad behavior |
| **Escrow** | Funds held by smart contract until conditions met |
| **Verification Window** | Time buyer has to review before auto-approval |
| **Scope Agreement** | Documented contract both parties sign before work begins |
| **Insurance Pool** | Collective fund from slashing, used for platform needs |

---

*This document will be updated as research completes and design decisions are finalized.*
