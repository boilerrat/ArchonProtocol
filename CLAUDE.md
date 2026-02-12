# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

ArchonProtocol ("Sovereign Protocol") is a project building modular, on-chain constitutional governance for DAOs — cryptographically enforced separation of powers via smart contracts. The immediate target is **creator DAOs** as proposed by Vitalik Buterin (Feb 2026): small, niche-focused DAOs (≤200 members) that curate membership by subject area, paired with prediction markets for accountability.

The core thesis (from the companion article): most DAO governance replicates Meta's structural failure — collapsing all authority into a single proposal-vote-execute pipeline. Smart contracts can make separation of powers mechanically real, not socially aspirational.

## Current Status

**Phase: Pre-Research (Phase 1 not yet started)**

The project has a three-phase roadmap:
1. **Research** (4–6 weeks) — Validate architecture, map technical landscape, produce specifications
2. **Development** (8–12 weeks) — Build contracts, tests, and proof-of-concept frontend
3. **Product Release** (4–6 weeks) — Testnet deployment, community validation, mainnet prep

There is currently **no build system, no deployable source code, and no tests**. Solidity code exists only as illustrative examples within the governance article.

## Repository Structure

- `Docs/governancearticle.md` — The foundational article ("Facebook's Supreme Court and the Case for On-Chain Constitutionalism"). Theoretical framework, Meta governance analysis, and proof-of-concept Solidity sketches.
- `Docs/whitepaper.md` — The project whitepaper ("Sovereign Protocol: Constitutional Governance for Creator DAOs"). Full architecture, three-phase roadmap, Buterin alignment, research agenda, and open questions.

## Core Architecture: Three Branches Mapped to Buterin's Two Layers

The architecture maps Buterin's two-layer model (preference-setting + accountability) onto three cryptographically separated branches:

### Legislative Branch (Buterin's "inner layer")
- The creator DAO membership body — sets preferences, votes on admissions/expulsions
- Anonymous, collusion-resistant voting via MACI
- Non-tokenized, pluralistic, intrinsically motivated
- Can create rules but **cannot enforce them or override judicial vetoes**

### Executive Branch (Buterin's "outer layer")
- Enforcement layer — executes enacted proposals, handles token burns, manages treasury
- Prediction market integration for accountability
- **AI agents operate here** as automated executors, constrained by constitutional boundaries
- Cannot modify rules it enforces, cannot block judicial review

### Judicial Branch (our addition to Buterin's model)
- On-chain dispute resolution with queryable, executable precedent
- Adjudicates contested membership decisions, enforces constitutional constraints (e.g., ≤200 member cap)
- Can veto/strike down proposals but **cannot propose new rules**
- Functions as an oracle for the protocol's own internal consistency

**Key design principle:** each branch can **block** the others from overreach but cannot perform the others' functions. Separation is enforced at the contract level, not by social agreement.

## Planned Contract Architecture (Phase 2)

### Foundation Layer
- **ConstitutionRegistry** — Maps function selectors to authorized branches. Amendment requires ratification from all three branches. Bedrock constraint layer.
- **MembershipToken** — Non-transferable DAO membership credential (soulbound ERC-721 or Hats-based). Grants legislative voting rights. NOT the creator coin.
- **CreatorCoinInterface** — Interface for creator coin (ERC-20) burn mechanics upon DAO admission per Buterin's model.

### Branch Contracts
- **LegislativeBranch** — Proposal creation, MACI-integrated anonymous voting, membership admission/expulsion, content standards.
- **JudicialBranch** — Case filing, judicial voting, on-chain precedent (ruling hashes on-chain, full reasoning on IPFS/Arweave).
- **ExecutiveBranch** — Executes enacted legislation, prediction market interactions, token burns, treasury disbursements, AI agent operations.

### Integration Layer
- **HatsIntegration** — Custom Hats Protocol modules: judge eligibility (staking + slashing), legislator eligibility (election-based), executive agent eligibility (programmatic), Hats Signer Gate for branch treasury multisigs.
- **PredictionMarketAdapter** — Connects to prediction market protocol for creator admission markets.
- **MACIAdapter** — Connects MACI voting infrastructure to the legislative branch.

## Solidity Details

All proof-of-concept contracts target `pragma solidity ^0.8.19` and are explicitly **unaudited**. They reference interfaces (`IConstitutionRegistry`, `ILegislativeBranch`) that are not yet implemented.

## Key Integrations

- **Hats Protocol** — ERC-1155 role tokens for anti-capture role management across all three branches (judge selection via staking, legislative elections, automated agent role revocation)
- **MACI** — Minimum Anti-Collusion Infrastructure for anonymous, collusion-resistant legislative voting (required by Buterin's model)
- **Prediction Markets** — Executive accountability layer (Polymarket architecture, Gnosis Conditional Tokens, etc.) for creator admission markets
- **AI Agents** — Autonomous executors in the executive branch, constitutionally constrained by the ConstitutionRegistry
- **OpenZeppelin Governor** — Reference framework (identified as lacking structural separation)
- **MolochDAO v3 (Baal)** — Ragequit/exit rights (identified as a gap to integrate)
- **Aragon OSx** — Plugin architecture (evaluated as potential foundation)

## Key Open Questions (Phase 1 Research Targets)

- Gas economics of on-chain case law (hybrid on-chain/IPFS model likely necessary; L2 deployment may be essential)
- Oracle problem for judicial accountability (who judges the judges?)
- Ragequit integration with judicial review windows
- MACI production readiness for 200-member DAOs
- Prediction market resolution circular dependency (DAO resolving its own markets)
- AI agent containment under adversarial conditions
- DAO splitting mechanics at ~200 member threshold
- Bootstrapping problem (initial centralized configuration of branches)

## Primary Sources

- Vitalik Buterin, "How I would do creator coins" — February 1, 2026
- Vitalik Buterin, "[prediction market] → [capture-resistant preference-setting gadget]" — February 2, 2026
- Vitalik Buterin, "We need more DAOs — but different and better DAOs" — January 19, 2026
