<p align="center">
  <img src="https://img.shields.io/badge/status-pre--research-orange" alt="Status: Pre-Research" />
  <img src="https://img.shields.io/badge/solidity-%5E0.8.19-363636" alt="Solidity ^0.8.19" />
  <img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT" />
</p>

# Archon Protocol

**Constitutional governance for DAOs — separation of powers, enforced by smart contracts.**

Archon Protocol is a modular on-chain governance framework that implements cryptographically enforced separation of powers. Instead of routing every governance decision through a single proposal-vote-execute pipeline, Archon splits authority across three constrained branches — legislative, executive, and judicial — where each branch can block the others from overreach, and no single branch can modify its own authority without cross-branch consensus.

The immediate application target is [Vitalik Buterin’s creator DAO model](https://x.com/VitalikButerin/status/2017956762347835488): small, niche-focused DAOs (≤200 members) that curate membership by subject area, paired with prediction markets that surface quality creators.

-----

## The Problem

Current DAO governance frameworks — OpenZeppelin Governor, MolochDAO Baal, Aragon OSx — each solve real problems, but none implement genuine separation of powers. All governance functions (rule creation, parameter changes, treasury management, constitutional amendments) flow through a single undifferentiated process. Whoever controls the voting mechanism controls everything.

This is the same structural failure that plagues Meta’s platform governance. Meta has assembled the full architecture of a sovereign state — a legislature (Community Standards), a judiciary (the Oversight Board), an executive (automated enforcement processing a billion actions per quarter), and a foreign policy apparatus — but every branch ultimately collapses into a single point of authority. The formal structures exist; the constitutional constraints that would make them meaningful do not.

Smart contracts can fix this. An EVM contract is, by its nature, a constraint engine. It can enforce rules that even its deployer can’t break. This makes smart contracts uniquely suited to implementing separation of powers not as a social agreement that participants honour voluntarily, but as a cryptographic guarantee that one governance organ literally cannot execute functions reserved for another.

The theoretical foundation is developed in the companion article: [**“Facebook’s Supreme Court and the Case for On-Chain Constitutionalism.”**](Docs/governancearticle.md)

-----

## Architecture

Archon Protocol implements a three-branch governance system governed by a **ConstitutionRegistry** — a bedrock contract that maps function selectors to authorized branches. The only way to reassign a power is through a constitutional amendment that all three branches ratify. No single branch can expand its own authority.

### The Three Branches

**Legislative Branch** — The DAO membership body. Members set preferences, vote on admissions and expulsions via anonymous [MACI](https://maci.pse.dev/) voting, and define content standards and community norms. The legislative branch writes the rules but cannot enforce them, and cannot override a judicial veto. In Buterin’s framing, this is the “capture-resistant, non-financialized preference-setting gadget” — the inner layer where governance is non-tokenized, pluralistic, and intrinsically motivated.

**Executive Branch** — The prediction market and enforcement layer. Executes enacted proposals that have survived judicial review. Handles token burns upon DAO admission, manages treasury operations, and interfaces with prediction markets that signal creator quality. AI agents operate at this layer as automated executors, constrained to functions assigned to the executive branch in the ConstitutionRegistry. In Buterin’s framing, this is the “maximally open” accountability layer — the decentralized executive where market mechanisms provide permissionless accountability.

**Judicial Branch** — The dispute resolution and constitutional enforcement oracle. Adjudicates contested membership decisions, enforces constitutional constraints (the ≤200 member cap, niche focus requirements), and builds on-chain precedent with ruling hashes stored on-chain and full written reasoning stored on IPFS with Arweave permanence backup. The judiciary can strike down legislative proposals that violate constitutional constraints but cannot propose new rules. This is Archon’s addition to Buterin’s two-layer model — it resolves the questions his architecture implicitly requires but doesn’t explicitly define.

### ConstitutionRegistry

The ConstitutionRegistry sits beneath all three branches. It stores which governance functions belong to which branch, and constitutional amendments require ratification from all three branches before taking effect. This is the constraint that centralized platform governance lacks: no individual, no token whale, and no single branch can unilaterally rewrite the rules of the system.

```
┌─────────────────────────────────────────────────────┐
│                ConstitutionRegistry                  │
│  function selector → authorized branch mapping       │
│  amendments require 3/3 branch ratification          │
└────────────┬──────────────┬──────────────┬──────────┘
             │              │              │
     ┌───────▼──────┐ ┌────▼─────┐ ┌──────▼───────┐
     │  Legislative  │ │Executive │ │   Judicial    │
     │    Branch     │ │  Branch  │ │    Branch     │
     ├──────────────┤ ├──────────┤ ├──────────────┤
     │ MACI voting   │ │ Enforce  │ │ File cases    │
     │ Proposals     │ │ Execute  │ │ Build         │
     │ Membership    │ │ Token    │ │  precedent    │
     │  standards    │ │  burns   │ │ Veto          │
     │              │ │ Treasury │ │  proposals    │
     │ Cannot       │ │ AI agents│ │              │
     │  enforce     │ │          │ │ Cannot       │
     │ Cannot       │ │ Cannot   │ │  legislate   │
     │  override    │ │  modify  │ │              │
     │  vetoes      │ │  rules   │ │              │
     └──────────────┘ └──────────┘ └──────────────┘
```

### Role Management with Hats Protocol

[Hats Protocol](https://www.hatsprotocol.xyz/) manages role assignment and accountability across all three branches. Each governance role is represented as a programmable, revocable hat token with automated eligibility and accountability criteria:

**Judge hats** use staking eligibility modules — candidates stake governance tokens as a bond, and stakes are slashed (with automatic hat revocation) if rulings are overturned by supermajority or found to violate constitutional principles.

**Legislator hats** use election eligibility modules — periodic on-chain contests (via JokeRace or similar) determine who holds legislative power.

**Executive agent hats** use programmatic eligibility modules that monitor enforcement behavior against enacted legislation and automatically revoke hats when behavior deviates.

[Hats Signer Gate](https://docs.hatsprotocol.xyz/for-developers/hats-signer-gate-v2) ties Gnosis Safe multisig signing authority directly to hat ownership, so losing a hat simultaneously removes transaction signing capability for that branch.

-----

## Buterin Alignment

Archon Protocol directly responds to three Vitalik Buterin posts from early 2026:

**“We need more DAOs — but different and better DAOs”** (January 19, 2026) diagnosed two core failures in current DAOs: privacy deficits that turn governance into a social game, and decision fatigue that collapses participation over time. His proposed solutions — zero-knowledge proofs for privacy, AI for scaling human judgment, and the convex/concave framework for matching governance structures to problem types — are complementary to Archon’s constitutional separation framework.

**“How I would do creator coins”** (February 1, 2026) proposed creator DAOs capped at ~200 members, with prediction markets for admission and token burns on membership. This is Archon’s target use case — the governance problems are concrete (membership admission, expulsion, treasury allocation, content standards, dispute resolution) and map naturally to the three-branch architecture.

**The two-layer design pattern** (February 2, 2026): “[prediction market] → [capture-resistant preference-setting gadget].” Buterin’s two layers map to Archon’s three branches — the preference layer is the legislative branch, the accountability layer is the executive branch, and the judicial branch resolves the implicit questions about contested decisions, constitutional enforcement, and precedent.

-----

## Project Status

Archon Protocol is in **Phase 1: Research**. The project proceeds in three phases:

**Phase 1 — Research** (current, 4–6 weeks): Governance theory deep-dive, technical landscape gap analysis across existing frameworks (Governor, Moloch, Aragon, Hats, MACI, prediction market protocols), economic model formalization, and architecture specification document.

**Phase 2 — Development** (8–12 weeks): Smart contract suite (ConstitutionRegistry, three branch contracts, Hats integration modules, MACI adapter, prediction market adapter), comprehensive testing (unit, integration, invariant), and a minimal proof-of-concept frontend.

**Phase 3 — Product Release** (4–6 weeks): Testnet deployment, simulated creator DAO pilot with test participants walking through the full governance lifecycle, developer documentation, audit preparation, grant applications, and open-source release.

-----

## Open Research Questions

Several hard problems are under active investigation during Phase 1:

**Prediction market resolution circularity.** If the DAO itself is the outcome that the prediction market resolves against, there’s a circular dependency. If an external oracle resolves it, that’s a centralization point. This is fundamentally a judicial function and needs formal specification.

**Bootstrapping.** The three-branch system requires an initial configuration — first judges, first legislators, first executive agents. The founding moment is inherently centralized. The goal is to minimize the trust surface at genesis and define a path toward decentralized steady-state.

**Ragequit integration.** Exit rights (Moloch-style ragequit) are absent from the three-branch architecture. Integrating a mechanism where dissenting members can exit with their capital before a proposal that survived judicial review takes effect would strengthen anti-tyranny properties considerably.

**AI agent containment.** AI agents operating in the executive branch are structurally constrained to functions assigned in the ConstitutionRegistry — a verifiable, on-chain constraint rather than a prompt-engineering hope. But the robustness of that containment under adversarial conditions needs formal analysis.

**MACI maturity.** Anonymous, collusion-resistant voting is essential for the legislative layer. Current MACI implementations need assessment for production-readiness in a 200-member DAO context, particularly around coordinator trust assumptions.

**Gas economics.** Storing full case law on-chain is prohibitively expensive. The hybrid model (on-chain ruling hashes + IPFS/Arweave reasoning + on-chain precedent indices) needs specification, along with analysis of what happens when off-chain reasoning disappears. L2 deployment is likely essential.

**Judicial accountability oracle.** Determining that a judge has “violated constitutional precedent” requires some off-chain judgment feeding into an on-chain oracle. The proposed nested accountability model (judges → constitutional council → token holders via supermajority) needs game-theoretic analysis.

**DAO splitting.** Buterin suggests splitting DAOs at ~200 members. The governance mechanics for founding new DAOs from splits — a “constitutional convention” process — remain undefined.

-----

## Technical Stack

|Component           |Technology                                                           |Status          |
|--------------------|---------------------------------------------------------------------|----------------|
|Smart contracts     |Solidity ^0.8.19                                                     |Phase 2         |
|Role management     |[Hats Protocol](https://www.hatsprotocol.xyz/)                       |Confirmed       |
|Anonymous voting    |[MACI](https://maci.pse.dev/)                                        |Under evaluation|
|Prediction markets  |TBD (Polymarket architecture, Gnosis Conditional Tokens under review)|Phase 1 research|
|Chain               |L2 — likely Base, Optimism, or Arbitrum                              |Phase 1 decision|
|Off-chain storage   |IPFS + Arweave permanence backup                                     |Planned         |
|Multisig integration|Gnosis Safe via Hats Signer Gate                                     |Planned         |

-----

## Repository Structure

```
archon-protocol/
├── Docs/
│   └── governancearticle.md    # Theoretical foundation article
├── whitepaper.md               # Full project instructions and specification
├── README.md                   # This file
├── contracts/                  # (Phase 2) Smart contract suite
│   ├── core/
│   │   └── ConstitutionRegistry.sol
│   ├── branches/
│   │   ├── LegislativeBranch.sol
│   │   ├── ExecutiveBranch.sol
│   │   └── JudicialBranch.sol
│   └── integration/
│       ├── HatsIntegration.sol
│       ├── MACIAdapter.sol
│       └── PredictionMarketAdapter.sol
├── test/                       # (Phase 2) Test suite
└── docs/                       # (Phase 3) Developer documentation
```

-----

## Contributing

Archon Protocol is in pre-research stage. The best way to contribute right now is to engage with the ideas — read the [governance article](Docs/governancearticle.md) and the [project whitepaper](whitepaper.md), and open an issue if you see a gap in the architecture, a relevant precedent we’ve missed, or an integration opportunity.

Once development begins in Phase 2, contribution guidelines will be formalized. The project will be released under a permissive open-source license.

-----

## Further Reading

**Primary Sources**

- [Facebook’s Supreme Court and the Case for On-Chain Constitutionalism](Docs/governancearticle.md) — The companion article developing the theoretical foundation
- [Archon Protocol Whitepaper](whitepaper.md) — Full project specification and research plan

**Buterin’s DAO Reform Vision**

- [How I would do creator coins](https://x.com/VitalikButerin/status/2017956762347835488) — February 1, 2026
- [Prediction market → capture-resistant preference-setting gadget](https://x.com/VitalikButerin/status/2018208031201190294) — February 2, 2026
- “We need more DAOs — but different and better DAOs” — January 19, 2026

**Frameworks and Protocols**

- [Hats Protocol](https://www.hatsprotocol.xyz/) — Programmable, revocable on-chain roles
- [OpenZeppelin Governor](https://docs.openzeppelin.com/contracts/4.x/governance) — Standard token voting framework
- [MolochDAO v3 (Baal)](https://moloch.daohaus.fun/) — Ragequit and minority exit rights
- [Aragon OSx](https://devs.aragon.org/docs/osx/how-it-works/core/) — Modular plugin governance
- [MACI](https://maci.pse.dev/) — Minimum Anti-Collusion Infrastructure

**Governance Theory**

- [Meta’s Mandate-Free Governance](https://www.newamerica.org/planetary-politics/blog/metas-mandate-free-governance-how-to-think-about-facebook-and-the-oversight-board/) — New America
- [We Need Network Societies, Not Network States](https://www.cip.org/blog/network-societies) — Collective Intelligence Project
- [Shareholder Democracy and Dual-Class Structures](https://corpgov.law.harvard.edu/2025/02/11/shareholder-democracy-and-the-challenge-of-dual-class-share-structures/) — Harvard Law
- [DAO Governance Framework Wiki](https://daogovernanceframework.com/wiki/Governance)

-----

<p align="center">
  <em>Facebook built a country by accident. We're building one on purpose — with a constitution that actually binds.</em>
</p>