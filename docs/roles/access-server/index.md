# Access server

An access server is a policy engine that a resource deploys. It evaluates token requests against the resource's policy and issues auth tokens on the resource's behalf. Only person servers call its token endpoint (Protocol §3, §9.3).

!!! note "Not implemented yet"

    The SDK does not implement the access server yet. Milestone C adds its token endpoint, pending requests and revocation, and federation with person servers, including a person server and access server that run as one.

## What an access server does

- Its token endpoint takes a signed request from a person server carrying the resource token, the agent's agent token and the token the agent presented to the resource. It verifies all three (Protocol §9.1.1).
- It answers with an auth token, or defers with `202` to ask for interaction, identity claims or clarification, or answers `402` when it requires payment first (Protocol §9.1.2, §9.2).
- It can trust a person server through a prior agreement, or come to trust it through the person's interaction, a payment or the claims it provides (Protocol §9.3.1).
- It issues auth tokens with `dwk` set to `aauth-access.json`. Their `ps` claim names the person server, and their `sub` is the person server's identifier for the person at this resource (Protocol §9.4.1).
- When the person server revokes a person token at the access server, the access server revokes the auth tokens it issued against that person token at their resources (Protocol §11.12.4).
- It publishes metadata at `/.well-known/aauth-access.json` (Protocol §11.2.3).

When the agent's person server is also the resource's access server, federation collapses into one evaluation inside that server (Protocol §9.3.3).
