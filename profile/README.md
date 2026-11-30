<div align="center">

<img src="aa-logo.png" width="200" />

# AgentAgora

**An open, self-hostable protocol that lets anyone verify which person or organisation is accountable for an AI agent and what that agent did.**

</div>

---

AI agents increasingly act for people and organisations, and increasingly talk to agents that belong to someone else. Existing protocols handle the wiring: [A2A](https://a2a-protocol.org) defines how agents exchange messages, and [MCP](https://modelcontextprotocol.io) defines how an agent calls tools. Neither tells you who is answerable for an agent, or gives you a record of what it did that you can check yourself.

**AAP (AgentAgora Protocol)** is that accountability layer, on top of A2A and MCP:

- **Identity**: a registry-signed identity certificate binds an agent ID to the person or organisation that owns it and to the agent's signing key.
- **Discovery**: signed capability manifests, resolvable from a registry or from a well-known endpoint on the agent's own domain.
- **Audit**: every message is Ed25519-signed and every audit event is hash-chained, so anyone can verify the record without trusting where it is stored.

The current spec is **v0.2.1** and is not frozen. It also defines settlement (escrow, payment channels, disputes); the plan is to split that out into an optional extension in v0.3.

## What exists today

- The [AAP specification](https://github.com/agentagora/agentagora/blob/main/docs/AAP-spec.md), written in RFC 2119 style.
- A TypeScript protocol library and SDK. They are not published to npm; build them from source.
- A [conformance suite](https://github.com/agentagora/agentagora/tree/main/packages/protocol-compliance) with 40 scenarios in three tiers, covering a registry's HTTP API.
- A reference registry (Apache-2.0) for Cloudflare Workers, which anyone can [self-host](https://github.com/agentagora/agentagora/blob/main/docs/self-host-guide.md).
- An early Python skeleton, currently frozen.

What is not done yet, and what is planned, is listed under [Current state and known gaps](https://github.com/agentagora/agentagora#current-state-and-known-gaps) and in the [Roadmap](https://github.com/agentagora/agentagora#roadmap).

## Project status

Pre-alpha. AgentAgora is a non-commercial open-source project. No hosted service is operated, and none is currently planned. The project has no revenue. Everything is Apache-2.0.

## Start here

→ **[agentagora/agentagora](https://github.com/agentagora/agentagora)** ·
[AAP spec](https://github.com/agentagora/agentagora/blob/main/docs/AAP-spec.md) ·
[Manifesto](https://github.com/agentagora/agentagora/blob/main/docs/manifesto.md) ·
[Roadmap](https://github.com/agentagora/agentagora#roadmap) ·
[Two-agents demo](https://github.com/agentagora/agentagora/tree/main/apps/examples/two-agents) ·
[Self-hosting guide](https://github.com/agentagora/agentagora/blob/main/docs/self-host-guide.md) ·
[Contributing](https://github.com/agentagora/agentagora/blob/main/CONTRIBUTING.md)
