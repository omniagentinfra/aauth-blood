# Agent provider

An agent provider is the server that gives an agent its identity. It assigns the agent an identifier and issues agent tokens that bind that identifier to the agent's signing key (Protocol §5.1).

!!! note "Not implemented yet"

    The SDK does not implement the agent provider yet. Milestone C adds it: agent token issuance for self-hosted agents and for hosted providers, its metadata, sub-agent tokens, enrollment and key refresh, and revocation of the agent tokens it issued.

## What an agent provider does

- It assigns identifiers of the form `aauth:local@domain`, where `domain` is its own domain (Protocol §5.2).
- It issues agent tokens, typed `aa-agent+jwt`, with the agent's public key in `cnf.jwk`. An agent token should not live longer than 24 hours (Protocol §5.3.1). How an agent proves its identity to its provider depends on the platform. AAuth Protocol leaves that to the AAuth Bootstrap draft, which also defines the key-refresh ceremony and is not one of the specifications the SDK pins.
- It issues sub-agent tokens, which carry a `parent_agent` claim and a key different from the parent's. It does not issue a sub-agent token whose parent is itself a sub-agent (Protocol §10.2).
- It decides whether to keep treating an agent as authorized, and enforces that decision by issuing or refusing fresh agent tokens (Protocol §4.4).
- It revokes an agent token at the agent's person server, which is the only party that receives agent token revocations (Protocol §11.12).
- It publishes metadata at `/.well-known/aauth-agent.json`, whose `jwks_uri` holds the keys that agent tokens verify against (Protocol §11.2.1).

A self-hosted agent is its own agent provider, and a resource that calls downstream resources as an agent must be its own agent provider (Protocol §4.3).
