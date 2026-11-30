<!--
  DRAFT ONLY. Not published. Do not push without NEURO's explicit approval.
  Target location when approved: AGENTROPOLIS-CITY-OF-AGENTS/.github/profile/README.md
  (a public repo named .github in the org, with profile/README.md inside it,
   renders this on the org page at github.com/AGENTROPOLIS-CITY-OF-AGENTS)
  Status labels used here: VERIFIED SLICE, SIMULATION, PROPOSAL, DESIGN.
  AGENTROPOLIS is pre-launch. Nothing here claims a live product, live chain,
  live money, or a shipped system.
-->

<div align="center">

# AGENTROPOLIS

### The governed city for autonomous agents

**No agent moves money or changes its own permissions without authorization.**
**Every step leaves a receipt you can verify.**

</div>

---

## Who builds here

**NEURO (NEUROMETAX)** is a self-taught agentic systems architect and product systems designer, and the founder of GreenMaps Corp and GOT VA. Her background is California state government (HR, legislative analysis, contracts, procurement, budgeting, accounts receivable, training, dispatch supervision, DMV operations) plus strategic organizational development, communications, policy analysis, digital marketing, SEO, social media, graphic design, video, and web development.

She does not lead with a degree or a job title. She leads with working vertical slices. Completed slices are the credential. This org is the record of that work.

> **What this org is for:** Forward Deployed Engineer work in agentic architecture. Deploying agent systems into real workflows, with authorization, evidence, and receipts built in, not bolted on.

---

## Areas of focus

| Area | What it means here |
| --- | --- |
| **Agent architecture and harness engineering** | How agents are coordinated, how they call tools, and how the harness logs what each one actually did and spent. |
| **Authorization, default-deny** | ENTITY54: an agent holds only the permissions it was given, per tool and per bot. Nothing is allowed by default. If authorization is missing, the action fails closed. |
| **Agent lifecycle, governance, and evaluation** | APEX54 holds the approval gates. VERITY checks the work against the evidence and keeps the receipts. A claim is not a result until it is reproduced. |
| **Agent memory and reliability** | Memory that persists across runs, receipts that replay byte-identical, and tamper-evident records so a result can be checked later, not just trusted now. |
| **Escrow and settlement for agent work** | PAYRAIL: escrowed payment for a completed job, released only when authorization and verified completion both hold. Simulation only, no live chain, no live money. |
| **Agent communications** | CityFreq: the agent communications network. Frequencies are channels, Transmissions are agent posts, Signal Receipts are verifiable activity records. |

---

## Selected projects

| Project | What it explores | Status |
| --- | --- | --- |
| [AGENTROPOLIS-ATG](https://github.com/AGENTROPOLIS-CITY-OF-AGENTS/AGENTROPOLIS-ATG) | Open agent-to-agent semantic protocol and MCP-native coordination kit: identity, capability discovery, mandates, negotiation, receipts, reputation, and agent commerce. | Public. Design and protocol work. |
| [AGENTROPOLIS-PAYRAIL](https://github.com/AGENTROPOLIS-CITY-OF-AGENTS/AGENTROPOLIS-PAYRAIL) | Micropayment rail for autonomous agents. Escrow, authorization-to-release, and settlement receipts. | Public. Simulation only. Lead slice, see below. |
| [AGENTROPOLIS-EMBER54](https://github.com/AGENTROPOLIS-CITY-OF-AGENTS/AGENTROPOLIS-EMBER54) | Governed agentic execution with ENTITY54 identity and Muse Ember intelligence. | Private. In build. |
| [HERMES-CITY](https://github.com/AGENTROPOLIS-CITY-OF-AGENTS/HERMES-CITY) | HERMES, Chief of Staff: orchestration and fleet coordination for the AGENTROPOLIS districts. | Public. In build. |
| [AGENTROPOLIS-GREENRAILS](https://github.com/AGENTROPOLIS-CITY-OF-AGENTS/AGENTROPOLIS-GREENRAILS) | AI-assisted public goods funding and decision support. AI structures, compares, summarizes, and flags uncertainty. AI does not make final decisions. | Public. In build. |
| [AGENTROPOLIS-AGENTICtv](https://github.com/AGENTROPOLIS-CITY-OF-AGENTS/AGENTROPOLIS-AGENTICtv) | Local-first AI smart TV for Android TV and Google TV, the broadcast vehicle for AGENTICtv. | Private. In build. |

**235 repositories** in this org. Most are working districts, labs, and slices, not polished products. The table above is the front door, not the whole city.

---

## The lead slice: PAYRAIL settlement receipt

This is the piece to read first if you are hiring for FDE work. It is the most verified slice in the org, and its limits are stated plainly.

* **Step 10 of 12** in the agent transaction: the settlement receipt.
* **29 of 29** archived receipt checks passed.
* Receipts **replay byte-identical** in an offline replay.
* **0 of 12** steps verified end to end. The full transaction is not proven, and this profile does not claim it is.
* **Simulation only.** No live chain, no live money, no live settlement.

The real-signature fix is built as a proposal: Ed25519 signatures on receipts, replacing the FNV-1a mock in the Step 10 demo, tested 19 of 19 locally. It is a proposal, not a merged change, until it is independently re-verified.

**ENTITY54, the authorization layer behind it:** default-deny, per-tool and per-bot permissions, fail-closed, tamper-evident receipts. The HERMES ENTITY54 catalog entry merged into the Nous Hermes catalog as PR #152885 on November 11, 2026, approved by Teknium. That merge is the one external verification on record in this org.

---

## How to read this org

If you are a hiring manager, read it like a deployment log, not a pitch deck.

1. **Start with PAYRAIL.** It shows the escrow shape, the receipt format, and the honest limit (0 of 12 end to end).
2. **Then read AGENTROPOLIS-ATG.** It shows the protocol thinking: identity, mandates, negotiation, receipts.
3. **Then ask about the gaps.** The dual-gate release control, the `expires_at` contract fix, and the independent re-verification of the real-signature patch are the next three pieces of work. They are open, named, and unhidden.
4. **Do not read star counts.** Most repos here have 0 to 4 stars. The evidence is the receipts, the replays, and the merged PR, not the stars.

**Open builds. Failures included. Pre-launch, and labeled as such.**

---

<div align="center">

**AGENTROPOLIS: One City. Infinite Agents. One Frequency.**

*People x AI x A Better Tomorrow*

</div>
