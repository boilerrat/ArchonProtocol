# Archon Protocol: Constitutional Governance for Creator DAOs

## Project Instructions

**Version:** 0.1 — Draft  
**Date:** February 11, 2026  
**Status:** Pre-Research

---

## 1. Executive Summary

This project builds a modular, on-chain governance framework — "Archon Protocol" — that implements cryptographically enforced separation of powers for DAOs. The immediate application target is Vitalik Buterin's recently proposed creator DAO architecture: small, niche-focused DAOs (≤200 members) that curate membership by subject area, paired with prediction markets that surface quality creators.

The core thesis, developed in the companion article *"Facebook's Supreme Court and the Case for On-Chain Constitutionalism,"* is that most DAO governance replicates the structural failure of Meta's platform governance — collapsing all authority into a single undifferentiated process. Smart contracts can make separation of powers cryptographically real, not merely social.

Buterin's February 2026 posts provide the use case and the philosophical alignment. His two-layer model — a "maximally open" prediction market layer for accountability (the "decentralized executive") feeding into a "capture-resistant, non-financialized preference-setting gadget" (the DAO itself) — maps cleanly onto the three-branch architecture proposed in the article:

- **Legislative Branch** → The creator DAO membership body. Sets preferences, votes on admissions/expulsions anonymously (ideally MACI'd). This is Buterin's "inner layer" — non-tokenized, pluralistic, intrinsically motivated.
- **Executive Branch** → The prediction market and enforcement layer. Executes membership decisions, handles token burns, manages treasury operations. This is Buterin's "outer layer" — maximally open, market-accountable. AI agents operate here as automated executors of enacted proposals, constrained by constitutional boundaries.
- **Judicial Branch** → The oracle and dispute resolution layer. Adjudicates contested membership decisions, enforces constitutional constraints (e.g., the ≤200 member cap, niche focus requirements), builds on-chain precedent. This is the layer Buterin's model implicitly requires but doesn't explicitly define.

The project proceeds in three phases: Research, Development, and Product Release.

---

## 2. Vision and Alignment

### 2.1 The Problem We're Solving

Current DAO governance frameworks (OpenZeppelin Governor, MolochDAO Baal, Aragon OSx) each solve real problems but none implement genuine separation of powers. All governance functions — rule creation, parameter changes, treasury management, constitutional amendments — flow through a single proposal-vote-execute pipeline. This makes them vulnerable to the same capture dynamics that plague Meta's governance: whoever controls the voting mechanism controls everything.

Buterin's January 19, 2026 post ("We need more DAOs — but different and better DAOs") diagnosed the same problem from a different angle. He identified two core failures in current DAOs: privacy deficits that turn governance into a social game, and decision fatigue that collapses participation over time. His proposed solutions — zero-knowledge proofs for privacy, AI for scaling human judgment, and the convex/concave framework for matching governance structures to problem types — are complementary to the constitutional separation framework.

### 2.2 Why Creator DAOs Are the Right First Target

Buterin's creator DAO proposal (February 1, 2026) is the ideal proving ground for several reasons:

**Scale is manageable.** Creator DAOs are capped at ~200 members. This makes the gas economics of on-chain constitutionalism viable and keeps the governance complexity tractable — you don't need a judiciary for a ten-person multisig, but a 200-person DAO with real treasury operations and membership disputes absolutely benefits from structured separation of powers.

**The governance problems are concrete.** Membership admission, membership expulsion, treasury allocation, content standards enforcement, and dispute resolution are all well-defined governance functions that map naturally to legislative, executive, and judicial branches. This isn't abstract — it's operational.

**The AI agent layer has a clear role.** Buterin explicitly called prediction markets "the correct way to do a 'decentralized executive'" because market accountability is the best primitive for permissionless accountability. AI agents operating at the executive layer — executing membership decisions, managing token burns, monitoring prediction market signals — are naturally constrained by constitutional boundaries. The separation of powers architecture makes it *easier* for agents to operate safely, because their permitted action space is cryptographically defined rather than socially negotiated.

**The market timing is right.** Buterin's posts have generated significant attention. Existing projects like Reppo claim to implement parts of this vision but none provide the full constitutional governance stack. There's a window to build the governance layer that makes creator DAOs structurally sound.

### 2.3 The Two-Layer Model Mapped to Three Branches

Buterin's framing is two layers. Our implementation is three branches. Here's how they reconcile:

Buterin's **preference-setting layer** (the DAO itself) maps to the **Legislative Branch**. This is where membership votes happen, content standards are defined, and niche focus is maintained. It must be non-tokenized, anonymous (MACI), and collusion-resistant. The legislative branch writes the rules but cannot enforce them.

Buterin's **accountability layer** (prediction markets) maps to the **Executive Branch**. This is where market participants bet on which creators will be admitted, where token burns are executed upon admission, and where treasury operations run. AI agents live here. The executive branch enforces enacted legislation but cannot write new rules or block judicial review.

The **Judicial Branch** is our addition to Buterin's model. It resolves the questions his proposal leaves implicit: What happens when a membership vote is contested? Who enforces the ≤200 member cap if the legislative body tries to exceed it? How do you handle precedent when similar admission disputes arise repeatedly? The judicial branch adjudicates disputes, strikes down proposals that violate constitutional constraints, and builds executable precedent. It functions as an oracle for the protocol's own internal consistency.

---

## 3. Phase 1: Research

**Duration:** 4–6 weeks  
**Objective:** Validate the architecture, map the technical landscape, identify gaps, and produce a specification document.

### 3.1 Governance Theory Research

The first research track establishes the theoretical foundation. The governance article provides a starting point, but several areas need deeper investigation before we write code.

**3.1.1 Constitutional Design Patterns**

Research the specific mechanisms that make separation of powers work in practice, not just in theory. The key question isn't whether branches should be independent — it's how each branch *blocks* the others from overreach. Specific areas to investigate:

- Veto mechanics: How should the judicial veto function work? The article's sketch has the judiciary calling `vetoProposal` on the legislative contract, but the conditions for triggering a veto and the appeals process need formal specification.
- Amendment thresholds: The article requires all three branches to ratify constitutional amendments. Research whether this is too rigid (gridlock risk) or too permissive (capture via collusion between two branches). Look at how real constitutions handle amendment processes and what the on-chain equivalents would be.
- Emergency governance: The article explicitly flags this as an unsolved problem. Research circuit-breaker patterns, emergency powers with automatic sunset clauses, and how to prevent emergency mechanisms from becoming permanent capture vectors.
- Buterin's convex/concave framework: Map which creator DAO governance decisions are convex (need decisive action, benefit from accountability markets) vs. concave (need compromise, benefit from collusion-resistant voting). This determines which branch handles which decisions.

**3.1.2 Buterin's DAO Reform Vision — Deep Dive**

Go beyond the Decrypt coverage and analyze the primary sources:

- The January 19, 2026 post on DAO reform: Extract the specific technical requirements (ZK proofs for privacy, AI for decision scaling, communication layer integration). Map each requirement to a component in our architecture.
- The February 1, 2026 creator coin post: Formalize the economic model. How exactly do token burns work upon DAO admission? What portion of DAO proceeds funds the burns? How does the prediction market resolve?
- The February 2, 2026 follow-up: The "[prediction market] → [capture-resistant preference-setting gadget]" pattern is our design template. Research existing implementations of this pattern (Reppo claims to implement it — verify).
- Buterin's convex/concave distinction: Concave problems (where compromise is optimal) should be handled by the collusion-resistant legislative layer. Convex problems (where decisive action is optimal) should be handled by the market-accountable executive layer. Map creator DAO governance functions to this framework.

**3.1.3 Meta's Governance as Negative Case Study**

The article maps Meta's governance stack but several claims need verification and deepening:

- Verify the $310M irrevocable trust figure and trace the funding commitments (initial $130M in 2019, subsequent commitments in 2022 and 2024).
- Research the specific cases where the Oversight Board's decisions were overridden or ignored by Meta, and what structural mechanisms allowed this.
- Investigate the December 2012 user democracy vote in more detail — the 0.065% turnout figure and the conditions that led Facebook to kill the process.
- Research the dual-class share structure (61% voting power from 13% economic interest) as a case study in how governance capture persists even when formal structures exist.

### 3.2 Technical Landscape Research

The second research track maps existing tools, protocols, and infrastructure that we'll build on or integrate with.

**3.2.1 Existing Governance Frameworks — Gap Analysis**

For each framework, produce a structured assessment: what it provides, what it lacks relative to our architecture, and how it could be integrated or extended.

- **OpenZeppelin Governor:** Analyze the modular extension system (voting, counting, timelock). Can the Governor contract be refactored into three constrained branches, or does the architecture require a ground-up build? Specific focus on TimelockController — this is the closest existing analog to an executive branch but lacks constitutional constraints.
- **MolochDAO v3 (Baal):** Deep dive on ragequit mechanics. The article identifies the absence of exit rights as a gap in the three-branch architecture. Research how to integrate ragequit into a system where dissenting members can exit before a proposal that survived judicial review takes effect. Also investigate the Shaman pattern for programmatic share management.
- **Aragon OSx:** Analyze the plugin architecture as a potential foundation. Can constitutional branches be implemented as Aragon plugins that check each other's permissions? Focus on the permission manager and how it enforces access control.
- **Compound Governor Bravo / Alpha:** Review for historical context and deployment patterns.
- **Nouns DAO fork patterns:** Research how Nouns-style governance handles proposal vetoes and whether the Nouns veto mechanism maps to judicial review.

**3.2.2 Hats Protocol — Integration Specification**

Hats Protocol is identified in the article as the primary tool for role-based accountability. Research needs to go from conceptual to implementation-ready:

- Map each role in the three-branch architecture to a specific hat configuration: Judge hats, Legislator hats, Executive Agent hats.
- Research eligibility modules: staking eligibility for judges, JokeRace election eligibility for legislators, programmatic eligibility for executive agents.
- Research toggle modules for activation/deactivation criteria.
- Investigate Hats Signer Gate for tying Gnosis Safe multisig authority to hat ownership.
- Identify any gaps in Hats' current module ecosystem that would require custom development.

**3.2.3 MACI and Anonymous Voting**

Buterin explicitly requires anonymous, collusion-resistant voting for the preference-setting layer. Research:

- Current state of MACI (Minimum Anti-Collusion Infrastructure) implementations.
- Integration patterns: How does MACI integrate with a legislative branch contract? Can MACI results feed directly into an on-chain proposal system?
- Limitations: What are the current constraints on MACI deployments (key management, coordinator trust assumptions, gas costs)?
- Alternatives: Are there other ZK-based voting systems that might be more suitable for a 200-member DAO?

**3.2.4 Prediction Markets as Executive Infrastructure**

Research prediction markets as the accountability mechanism for the executive layer:

- Existing prediction market protocols (Polymarket architecture, Augur v2, Gnosis Conditional Tokens). Which, if any, can be adapted as the executor layer?
- How prediction markets can function as membership admission signals: Market participants bet on which creators will be admitted; DAO members observe market signals when making admission decisions.
- Resolution mechanisms: Who resolves the prediction market when a creator is admitted or rejected? This is itself a judicial function.
- Buterin's specific economic model: How token burns funded by DAO proceeds create a feedback loop between prediction markets and DAO membership.

**3.2.5 AI Agent Infrastructure**

Research the current state of AI agents operating on-chain, specifically for the executive layer:

- Existing agent frameworks: Autonomous World protocols, AI agent wallets, agent-to-agent transaction patterns.
- Buterin's guidance: AI should "augment rather than replace human judgment" and "scale human intention through individual-level assistants or platform-level consensus mechanisms." How do we constrain agents to this role?
- Constitutional boundaries for agents: How the separation of powers architecture naturally constrains agent action space. An executive agent can only call functions assigned to the executive branch in the Constitution Registry. This is a verifiable, on-chain constraint, not a prompt-engineering hope.
- Agent accountability: How Hats Protocol eligibility modules can monitor agent behavior and automatically revoke agent hats when behavior deviates from enacted legislation.

### 3.3 Research Deliverables

At the end of Phase 1, produce:

1. **Architecture Specification Document** — A formal specification of the three-branch architecture as applied to creator DAOs, including contract interfaces, branch boundaries, amendment processes, and emergency governance mechanisms.
2. **Technical Landscape Report** — A gap analysis of existing frameworks, protocols, and tools, with recommendations on build-vs-integrate decisions for each component.
3. **Economic Model** — A formalized version of Buterin's token burn / prediction market / DAO membership economic loop, with parameter analysis.
4. **Governance Theory Paper** — An extended version of the article's thesis, incorporating the Buterin alignment and the results of the constitutional design patterns research. This paper serves double duty as thought leadership content and as the theoretical foundation for grant applications.

---

## 4. Phase 2: Development

**Duration:** 8–12 weeks  
**Objective:** Build a working proof of concept, test it, and prepare for deployment.

### 4.1 Contract Architecture

Development proceeds bottom-up: foundational contracts first, then branch contracts, then integration and role management.

**4.1.1 Foundation Layer**

- **ConstitutionRegistry** — The bedrock contract from the article sketch, refined based on Phase 1 research. Stores power assignments (function selectors → branches), enforces branch boundaries, manages the amendment process. All three branch contracts reference this registry to verify authorization before executing any governance function.
- **MembershipToken** — The non-transferable membership credential for DAO members (likely a soulbound ERC-721 or a Hats-based role token). This is NOT the creator coin — it's the DAO membership credential that grants legislative voting rights.
- **CreatorCoinInterface** — The interface for interacting with creator coins (ERC-20). The executive branch burns these upon DAO admission per Buterin's model. The contract doesn't issue creator coins — creators launch their own — but it defines the burn mechanics.

**4.1.2 Branch Contracts**

- **LegislativeBranch** — Handles proposal creation, MACI-integrated anonymous voting, membership admission/expulsion votes, and content standards definition. Proposals are enacted only after surviving the voting period and judicial review window. The legislative branch can create rules but cannot enforce them or override judicial vetoes.
- **JudicialBranch** — The on-chain judiciary from the article sketch, refined. Judges file cases challenging proposals, vote on rulings, and build precedent stored as structured data (ruling hashes on-chain, full reasoning on IPFS/Arweave). The judiciary can strike down proposals that violate constitutional constraints (e.g., exceeding the member cap, deviating from niche focus) but cannot propose new rules.
- **ExecutiveBranch** — The enforcement layer. Executes enacted proposals that have survived judicial review. Manages prediction market interactions, token burn operations, and treasury disbursements. AI agents operate through this contract. The executive branch cannot modify the rules it enforces and cannot block judicial review.

**4.1.3 Integration Layer**

- **HatsIntegration** — Custom Hats Protocol modules for the three-branch architecture:
  - Judge eligibility module (staking-based with slashing for overturned rulings)
  - Legislator eligibility module (election-based or admission-based)
  - Executive agent eligibility module (programmatic, monitors enforcement behavior)
  - Hats Signer Gate integration for branch treasury multisigs
- **PredictionMarketAdapter** — Adapter contract connecting to an existing prediction market protocol (determined in Phase 1) for creator admission markets.
- **MACIAdapter** — Integration layer connecting MACI voting infrastructure to the legislative branch contract.

### 4.2 Development Workflow

Each contract is developed in this sequence:

1. **Interface definition** — Define the contract interface (function signatures, events, errors) based on the Architecture Specification from Phase 1. These interfaces are the constitutional boundaries themselves.
2. **Implementation** — Write the contract with comprehensive NatSpec documentation. Follow the article's approach: every function checks authorization against the ConstitutionRegistry before executing.
3. **Unit testing** — Test each contract in isolation. Focus on boundary conditions: What happens when an unauthorized branch tries to call a restricted function? What happens when a judicial veto is issued mid-execution?
4. **Integration testing** — Test cross-branch interactions. The critical test scenario is the full lifecycle: proposal created → voted on → judicial review window → execution → post-execution dispute.
5. **Invariant testing** — Formal verification of the core invariant: no single branch can modify its own authority or bypass the constraints imposed by other branches without cross-branch consensus.

### 4.3 Frontend / Interface

A minimal interface is needed for the proof of concept. This is not a production frontend — it's a demonstration tool.

- Dashboard showing the three branches, their current members (hat holders), and active proposals/cases.
- Proposal creation and voting interface (integrated with MACI for anonymous voting).
- Judicial case filing and voting interface with precedent browser.
- Executive action log showing enforcement actions and their constitutional authorization.
- Prediction market view showing current admission markets and their signals.

### 4.4 Development Deliverables

1. **Smart contract suite** — All contracts listed above, with full test coverage.
2. **Deployment scripts** — Automated deployment for testnet (Sepolia or Base Sepolia).
3. **Integration tests** — Full lifecycle tests demonstrating separation of powers in action.
4. **Technical documentation** — Contract-level documentation, deployment guide, and architecture diagram.
5. **Proof-of-concept frontend** — Minimal interface demonstrating the governance flow.

---

## 5. Phase 3: Product Release

**Duration:** 4–6 weeks post-development  
**Objective:** Testnet deployment, community validation, and preparation for mainnet.

### 5.1 Testnet Deployment

Deploy the full contract suite to a testnet. Run a simulated creator DAO with test participants walking through the full governance lifecycle:

- Founding: Deploy the constitution, appoint initial judges and legislators, configure Hats.
- Legislation: Propose and pass content standards and membership criteria.
- Admission: Simulate the prediction market → membership vote → token burn cycle.
- Dispute: File a judicial case challenging a membership decision. Test the veto mechanism.
- Amendment: Propose and ratify a constitutional amendment requiring all three branches.
- Agent execution: Demonstrate an AI agent operating within executive branch constraints.

### 5.2 Documentation and Content

- **Developer documentation** — Complete guide for deploying and configuring a Sovereign Protocol DAO.
- **Governance guide** — Non-technical explanation of how the three branches work, targeted at potential DAO founders and members.
- **Article series** — Publish the governance theory paper and development retrospective. The original article is the first piece; the research findings and development learnings become follow-up pieces.
- **Grant applications** — Target Ethereum Foundation grants, Protocol Guild, and ecosystem-specific funding (Optimism RetroPGF, Arbitrum grants, Base ecosystem fund).

### 5.3 Community and Launch

- Identify 2–3 existing or forming creator communities that would be willing to pilot the governance framework.
- Engage with the Hats Protocol community for integration feedback.
- Present the architecture at governance-focused events or forums (DAOstar, ETHGlobal governance tracks).
- Open-source the contract suite with a permissive license.

### 5.4 Product Release Deliverables

1. **Testnet deployment** — Live, functional deployment with documented test scenarios.
2. **Audit preparation** — Codebase ready for professional audit (clean, documented, tested).
3. **Documentation suite** — Developer docs, governance guide, and deployment templates.
4. **Launch content** — Article series, grant applications, and community engagement materials.

---

## 6. Open Questions and Risks

These are the hard problems identified across the research and flagged for resolution during Phase 1:

**6.1 Gas Economics.** Storing full case law on-chain is expensive. The hybrid model (on-chain ruling hashes, IPFS/Arweave reasoning, on-chain precedent indices) is likely necessary. What happens when off-chain reasoning disappears? Layer 2 deployment may be essential for cost viability.

**6.2 Oracle Problem for Judicial Accountability.** Who determines that a judge has violated constitutional precedent? The article proposes nested accountability (judges → constitutional council → token holders via supermajority). This needs formal specification and game-theoretic analysis.

**6.3 Ragequit Integration.** Exit rights are absent from the three-branch architecture. How do you integrate Moloch-style ragequit into a system with judicial review? Can members exit during the judicial review window, or only after?

**6.4 MACI Maturity.** Is MACI production-ready for a 200-member DAO? What are the coordinator trust assumptions, and do they undermine the collusion resistance Buterin requires?

**6.5 Prediction Market Resolution.** Who resolves creator admission prediction markets? If the DAO itself resolves them, there's a circular dependency. If an external oracle resolves them, we've introduced a centralization point. This is fundamentally a judicial function.

**6.6 Agent Containment.** How do we ensure AI agents operating in the executive branch don't find adversarial paths around constitutional constraints? The separation of powers provides structural containment, but the robustness of that containment under adversarial conditions needs formal analysis.

**6.7 Scale Thresholds.** Buterin suggests splitting DAOs at ~200 members. What governance mechanisms handle the split? Is there a "constitutional convention" process for founding new DAOs from splits?

**6.8 Bootstrapping Problem.** The three-branch system requires an initial configuration: who are the first judges, legislators, and executive agents? The founding moment is inherently centralized (same problem as Meta's Oversight Board). How do we minimize the trust surface at genesis?

---

## 7. Reference Materials

### Primary Sources

- *Facebook's Supreme Court and the Case for On-Chain Constitutionalism* — The companion article (governancearticle.md)
- Vitalik Buterin, "How I would do creator coins" — February 1, 2026 ([@VitalikButerin](https://x.com/VitalikButerin/status/2017956762347835488))
- Vitalik Buterin, "[prediction market] → [capture-resistant preference-setting gadget]" — February 2, 2026 ([@VitalikButerin](https://x.com/VitalikButerin/status/2018208031201190294))
- Vitalik Buterin, "We need more DAOs — but different and better DAOs" — January 19, 2026

### Frameworks and Protocols

- [OpenZeppelin Governor](https://docs.openzeppelin.com/contracts/4.x/governance)
- [MolochDAO v3 (Baal)](https://moloch.daohaus.fun/)
- [Aragon OSx](https://devs.aragon.org/docs/osx/how-it-works/core/)
- [Hats Protocol](https://www.hatsprotocol.xyz/)
- [MACI (Minimum Anti-Collusion Infrastructure)](https://maci.pse.dev/)

### Further Reading

- [Meta's Mandate-Free Governance](https://www.newamerica.org/planetary-politics/blog/metas-mandate-free-governance-how-to-think-about-facebook-and-the-oversight-board/) — New America
- [We Need Network Societies, Not Network States](https://www.cip.org/blog/network-societies) — Collective Intelligence Project
- [Shareholder Democracy and Dual-Class Structures](https://corpgov.law.harvard.edu/2025/02/11/shareholder-democracy-and-the-challenge-of-dual-class-share-structures/) — Harvard Law
- [DAO Governance Framework Wiki](https://daogovernanceframework.com/wiki/Governance)
