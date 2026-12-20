<p align="center"><a href="https://rpcnode.ir"><img src="assets/omega.svg" width="112" alt="OmegaShell"/></a></p>
<h1 align="center">Ω — OmegaShell</h1>
<p align="center"><b>Multi-Blockchain RPC &amp; MCP Platform</b><br/>Connecting Blockchains, Applications and AI Agents.<br/><a href="https://rpcnode.ir">rpcnode.ir</a> · <a href="https://github.com/OmegaShell/OmegaShell">Source &amp; installer</a></p>

## About Omega

OmegaShell is an open, self-hostable infrastructure platform designed to connect applications, users and AI agents to public blockchain networks.

At its foundation, Omega combines multi-blockchain RPC infrastructure with the Model Context Protocol (MCP), creating a unified environment for blockchain access, data retrieval, analysis and interaction.

Around this foundation, Omega develops a family of interoperable products covering blockchain exploration, analytics, wallets, tokenization, payments, accounting, identity, messaging and decentralized storage.

Each product is independently developed and can be integrated into the wider Omega ecosystem.

## Our Vision

To make public blockchain infrastructure accessible to both humans and AI agents through a unified, modular and self-hostable platform.

## Architecture

```mermaid
flowchart TD
    H["Humans & Applications"] --> A["Ω — Omega Agent"]
    E["External AI Agents"] --> M["MCP"]
    A --> R["Ω — Multi-Blockchain RPC"]
    M --> R
    R --> P["Public Blockchain Networks"]
    classDef omega fill:#d90c05,stroke:#d90c05,color:#ffffff;
    class A,M,R omega;
```

Omega Agent is the intelligent service interface for humans and applications. External AI agents access blockchain services through MCP. Both paths use the shared multi-blockchain RPC foundation. This is the target architecture; network coverage and product integrations require validation.

## Products

Omega AI provides the intelligent interaction layer, while nine specialized products provide underlying blockchain services and application capabilities.


<p align="center"><a href="https://github.com/OmegaShell/Omega"><img src="assets/omega-ai.svg" width="96" alt="Omega AI"/><br/><b>Ω — Omega AI</b></a><br/>AI Agent &amp; Multi-Blockchain MCP</p>

<table align="center">
<tr><td align="center" width="33%"><a href="https://github.com/OmegaShell/OmegaPi"><img src="assets/omega-pi.svg" width="80" alt="Ω.Π"/><br/><b>Ω.Π — Pi</b></a><br/><sub>Multi-chain RPC</sub></td><td align="center" width="33%"><a href="https://github.com/OmegaShell/OmegaXi"><img src="assets/omega-xi.svg" width="80" alt="Ω.Ξ"/><br/><b>Ω.Ξ — Xi</b></a><br/><sub>Explorer</sub></td><td align="center" width="33%"><a href="https://github.com/OmegaShell/OmegaPsi"><img src="assets/omega-psi.svg" width="80" alt="Ω.Ψ"/><br/><b>Ω.Ψ — Psi</b></a><br/><sub>Analytics</sub></td></tr>
<tr><td align="center" width="33%"><a href="https://github.com/OmegaShell/OmegaTheta"><img src="assets/omega-theta.svg" width="80" alt="Ω.Θ"/><br/><b>Ω.Θ — Theta</b></a><br/><sub>Wallets</sub></td><td align="center" width="33%"><a href="https://github.com/OmegaShell/OmegaTau"><img src="assets/omega-tau.svg" width="80" alt="Ω.Τ"/><br/><b>Ω.Τ — Tau</b></a><br/><sub>Tokenization & Transactions</sub></td><td align="center" width="33%"><a href="https://github.com/OmegaShell/OmegaPhi"><img src="assets/omega-phi.svg" width="80" alt="Ω.Φ"/><br/><b>Ω.Φ — Phi</b></a><br/><sub>Payments & Accounting</sub></td></tr>
<tr><td align="center" width="33%"><a href="https://github.com/OmegaShell/OmegaIota"><img src="assets/omega-iota.svg" width="80" alt="Ω.Ι"/><br/><b>Ω.Ι — Iota</b></a><br/><sub>Identity & Authentication</sub></td><td align="center" width="33%"><a href="https://github.com/OmegaShell/OmegaMu"><img src="assets/omega-mu.svg" width="80" alt="Ω.Μ"/><br/><b>Ω.Μ — Mu</b></a><br/><sub>Messenger</sub></td><td align="center" width="33%"><a href="https://github.com/OmegaShell/OmegaDelta"><img src="assets/omega-delta.svg" width="80" alt="Ω.Δ"/><br/><b>Ω.Δ — Delta</b></a><br/><sub>Storage & Blockchain Proofs</sub></td></tr>
</table>

<p align="center"><a href="https://omegashell.omegadn.ir/lab/"><img src="assets/omega-lab.svg" width="80" alt="Ω.L"/><br/><b>Ω.L — Omega Lab</b></a><br/>Research &amp; prototyping · <a href="https://github.com/OmegaShell/OmegaLab">Private repository</a></p>

## Platform

### 01 — Distribution & Orchestration

[OmegaShell](https://github.com/OmegaShell/OmegaShell) provides the installation, configuration and orchestration layer of the ecosystem, bringing independent Omega products, blockchain infrastructure, AI runtimes and shared services together within a unified, self-hostable environment.

*Stage: integration and installation under development.*

### 02 — Commercial Services

A shared service layer designed to support user management, authentication, access control, resource metering, billing, payments and subscriptions across Omega products.

*Stage: planned integration.*

### 03 — Omega Lab

An independent environment for evaluating open-source technologies, developing prototypes, testing architectures and managing software provenance.

- [Omega Lab](https://github.com/OmegaShell/OmegaLab) — Research, experiments and MVPs (access required).
- [VibeCraft](https://github.com/VibeCraft-World/VibeCraft) — Independent open-source collaborator for architecture, infrastructure and software visualization.

*Stage: active research and prototyping.*

### 04 — Publication & Access

[rpcnode.ir](https://rpcnode.ir) serves as the public gateway to Omega infrastructure and its product ecosystem. [Website reference repository](https://github.com/OmegaShell/rpcnode.ir).

*Stage: public gateway; product integration ongoing.*

## Development Philosophy

- Modular and independently deployable products.
- Public blockchain interoperability.
- RPC and MCP as foundational interfaces.
- Open-source technology and transparent software provenance.
- Self-hosted infrastructure.
- Separation of research, integration and production releases.

Omega products are currently at different stages of development. Source availability does not necessarily indicate production readiness.
