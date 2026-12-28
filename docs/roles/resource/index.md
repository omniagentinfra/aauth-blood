# Resource

A resource is a server that protects an API. It verifies each signed request and either serves it or tells the agent what it needs first. It can enforce its own policy or delegate policy to an [access server](../access-server/index.md) (Protocol §3, §6).

!!! note "Not implemented yet"

    The SDK does not implement the resource yet. Milestone B adds request verification, the requirement challenges, resource tokens, session tokens and the authorization endpoint, and the handling of revocations a resource receives.

## What a resource does

- It verifies the HTTP Message Signature and the token in the `Signature-Key` header, and answers any failure with `401` and a `Signature-Error` header (Protocol §11.3.4). It verifies an agent token, person token or auth token by that token's rules (Protocol §5.3.3, §7.1.4, §9.4.3).
- It raises the requirement a request needs in the `AAuth-Requirement` header: `agent-token`, `interaction`, `person-token` or `auth-token` (Protocol §6.1 to §6.5). It can deliver an `auth-token` requirement as a `202` deferred response and hold the request until the agent returns with an auth token (Protocol §6.5.1).
- When it runs its own authorization, it may return a session token in the `AAuth-Access` header and accept it back in `Authorization: AAuth` on signed requests (Protocol §6.3).
- It can publish an authorization endpoint, where an agent that presents a person token asks for a scope before calling the API (Protocol §6.6).
- It issues resource tokens only after it has verified a person token or an auth token on the request. It sets `aud` to its access server, or to the person server that issued the person token when it has no access server (Protocol §6.7).
- It may publish metadata at `/.well-known/aauth-resource.json`. The document can include an `access_mode` that tells agents which credential to expect (Protocol §11.2.4).
- When it accepts person tokens, it should offer a revocation endpoint, and it must refuse a person token revoked there (Protocol §11.12).
