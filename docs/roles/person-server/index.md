# Person server

A person server represents the person to the rest of the protocol. The person chooses it. It tells resources which person an agent acts for, asks the person for consent, governs the agent through missions, and brokers authorization for the agent (Protocol §3, §7).

!!! note "Not implemented yet"

    The SDK does not implement the person server yet. Milestone C adds it: the person token and auth token endpoints, consent and interaction, clarification, missions, permission and audit, revocation, and federation with access servers.

## What a person server does

- It issues person tokens from its person token endpoint. A person token identifies the person to one resource, carries no authorization, and lives at most one hour (Protocol §7.1).
- It issues auth tokens from its auth token endpoint, in exchange for a resource token and the token the agent presented to the resource. When the resource token's `aud` is the person server itself, it issues the auth token. When `aud` names an access server, it federates with that access server (Protocol §7.2, §9.3).
- It should derive a different `sub` for the same person at each resource. A `sub` is unique only within the person server that minted it (Protocol §7.1.4, §9.4.1).
- It reaches the person when a request needs consent, through interaction, consent screens and clarification questions the person asks the agent (Protocol §7.3 to §7.6).
- It can offer a permission endpoint, where the agent asks before acting, and an audit endpoint, where the agent reports what it did under a mission (Protocol §7.7, §7.8).
- It can run missions: the agent proposes one, the person server approves it, and the person server judges later requests against it and its log (Protocol §8).
- It should offer a revocation endpoint, and it revokes the tokens it issued, cascading to the resources and access servers that hold them (Protocol §11.12).
- It publishes metadata at `/.well-known/aauth-person.json`. The required members are `issuer`, `jwks_uri`, `person_token_endpoint` and `auth_token_endpoint` (Protocol §11.2.2).
