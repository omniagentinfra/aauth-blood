# How AAuth works

AAuth gives every agent its own cryptographic identity and binds every request the agent makes to that identity. A resource can decide on the agent's identity alone, run its own authorization, or rely on a person server and an access server for the person's identity, consent and policy.

This page follows the two specifications the SDK implements, at the commits in [`SPEC.md`](https://github.com/omniagentinfra/aauth-blood/blob/main/SPEC.md): [AAuth Protocol 1.0 draft 00](https://github.com/openid/aauth-protocol/blob/9a92f1672c500a0a64d45fa68e8995b9fac314a7/aauth-protocol-1_0.md) and [OpenID Signature Keys 1.0 draft 00](https://github.com/openid/signature-keys/blob/e3d423f2514c4cb02efdcdc589d844afbc643623/openid-signature-keys-1_0.md). "Protocol §6.1" means section 6.1 of the first, and "Signature Keys §3" means section 3 of the second.

## Five roles take part

| Role | What it does | Metadata document |
| --- | --- | --- |
| [Agent](roles/agent/index.md) | An HTTP client that acts for a person and signs every request with its own key. Its identifier has the form `aauth:local@domain`. | its agent provider's |
| [Agent provider](roles/agent-provider/index.md) | Issues agent tokens, which bind an agent's identifier to its key. | `/.well-known/aauth-agent.json` |
| [Resource](roles/resource/index.md) | Protects an API and tells the agent what each request needs. | `/.well-known/aauth-resource.json` |
| [Person server](roles/person-server/index.md) | Represents the person: issues person tokens and auth tokens, asks the person for consent, and runs missions. | `/.well-known/aauth-person.json` |
| [Access server](roles/access-server/index.md) | Evaluates a resource's policy and issues auth tokens on the resource's behalf. | `/.well-known/aauth-access.json` |

An HTTPS URL identifies each server role. It holds only the scheme and host, in lowercase, with no port, path or trailing slash (Protocol §11.1.1). The agent provider, person server and access server publish a metadata document at their well-known paths, and a resource may publish one. A document's `issuer` must equal the URL it was fetched from, minus the well-known path (Protocol §11.2). These are roles, not deployments: one server can fill several, such as a person server that is also an access server (Protocol §4.3).

## Every request is signed

The agent signs every request with an HTTP Message Signature ([RFC 9421](https://www.rfc-editor.org/rfc/rfc9421)) and sends the key in the `Signature-Key` header that Signature Keys §3 defines. The signature covers `@method`, `@authority`, `@path` and the `Signature-Key` header itself, plus `@query` when the URL has a query. When the request has a body and goes to a person server, an access server, a resource's authorization endpoint or a revocation endpoint, the signature also covers `content-digest` and `content-type` (Protocol §11.3.3).

Signature Keys defines eight schemes for conveying a key. AAuth uses two of them:

- An agent uses the `jwt` scheme (Signature Keys §3.9). It presents a token whose `cnf` claim holds its public key, and it signs with the matching private key.
- A server that makes a request of its own, such as a person server calling an access server or sending a revocation, uses the `jwks_uri` scheme (Signature Keys §3.7). The verifier finds the key through the server's metadata.

The agent provider's key-refresh ceremony also uses the `jkt-jwt` scheme, and nothing else in AAuth does (Protocol §11.3.2).

Every party must support `Ed25519` and should support `ES256`. A key's algorithm comes from the `alg` member of its JWK, which must name the algorithm fully. AAuth forbids the polymorphic `EdDSA` identifier, `none` and symmetric algorithms (Protocol §11.3.1, Signature Keys §3.4).

A server verifies in seven steps, and AAuth answers any failure with `401` (Protocol §11.3.4). The response carries a `Signature-Error` header naming the error (Signature Keys §5). The signature's `created` time must fall within the server's validity window, which defaults to 60 seconds.

## No token is a bearer credential

AAuth has four kinds of JWT and one opaque token. Each JWT binds to the agent's key, so a stolen token is useless without that key.

| Token | `typ` | Issued by | Used for | Lifetime |
| --- | --- | --- | --- | --- |
| Agent token | `aa-agent+jwt` | agent provider | names the agent (Protocol §5.3) | should not exceed 24 hours |
| Person token | `aa-person+jwt` | person server | names the person to one resource and carries no authorization from the person server (Protocol §7.1.1) | at most 1 hour |
| Resource token | `aa-resource+jwt` | resource | describes the access the agent asks its person server for (Protocol §6.7) | should not exceed 5 minutes |
| Auth token | `aa-auth+jwt` | person server or access server | grants access to one resource (Protocol §9.4) | at most 1 hour |
| Session token | none | resource | carries the resource's own authorization state (Protocol §6.3) | not set by AAuth |

The agent, person and auth tokens bind to the agent's key through `cnf.jwk`. The resource token binds through `agent_jkt`, the RFC 7638 thumbprint of that key. All four JWTs share the claims `iss`, `dwk`, `jti`, `iat` and `exp`. A verifier finds the issuer's keys through the metadata at `{iss}/.well-known/{dwk}` and checks `typ` before anything else (Protocol §11.5). Only `typ` tells a person token from an auth token that a person server issued (Protocol §7.1.4).

The session token is opaque to the agent. A resource returns it in the `AAuth-Access` response header, and the agent sends it back in `Authorization: AAuth`, which the request's signature covers. The resource must wrap the session token so that it means nothing without the agent's signature. The resource refreshes it by sending a new one on any response.

## The resource says what it needs

A resource answers a request it cannot serve yet with an `AAuth-Requirement` header (Protocol §11.6). The agent satisfies the requirement and retries. A resource can raise four requirements:

| Requirement | Status | The agent |
| --- | --- | --- |
| `agent-token` | `401` | presents its agent token (Protocol §6.1) |
| `interaction` | `202` | sends the person to the resource's page and polls (Protocol §6.2) |
| `person-token` | `401` | gets a person token from its person server (Protocol §6.4) |
| `auth-token` | `401` or `202` | takes the enclosed resource token to its person server for an auth token (Protocol §6.5) |

A resource, person server or access server can answer `202` with `interaction`, `approval` or `clarification`, and an access server can ask a person server for `claims`. An agent that does not recognize a requirement reports it as an error.

A `202 Accepted` response with a `Location` URL is a deferred response: the agent polls that URL with signed `GET` requests until the result arrives. A `202` without `Location` is the final response. The agent states how long it will wait for an answer with `Prefer: wait` (Protocol §11.8). A resource may also send `402 Payment Required` with an `AAuth-Requirement` header when it needs payment as well (Protocol §6.5).

## Five resource access modes

The five modes differ in what the resource learns and which party established it (Protocol §4.2). A resource can use different modes on different endpoints.

| Mode | The resource learns | Established by | Parties |
| --- | --- | --- | --- |
| Agent identity | which agent | the agent provider | agent, resource |
| Resource-managed (two-party) | which person | the resource's own flow | agent, resource |
| Person identity | which person | the person server | agent, resource, person server |
| PS authorization (three-party) | the person and the scope they consented to | the person server | agent, resource, person server |
| Federated authorization (four-party) | the person and the policy verdict | the access server | agent, resource, person server, access server |

**Agent identity.** The agent signs with its agent token, and the resource decides on who the agent is. This mode replaces API keys (Protocol §4.2.1).

**Resource-managed.** The resource runs its own login, consent or existing OAuth flow, answering with `202` and `requirement=interaction`. When the person finishes, the resource may return a session token in `AAuth-Access` (Protocol §4.2.2).

**Person identity.** The agent asks its person server for a person token for this resource and signs with it in place of the agent token. The resource learns which person the agent acts for and decides whether that identity is enough to serve the request. The person server takes no part in later calls (Protocol §4.2.3, §7.1.1).

**PS authorization.** The resource has no access server. Once it has verified a person token, it issues a resource token whose `aud` is the person server. The agent sends that resource token, with the token it presented, to its person server, which returns an auth token. The resource applies its own policy to the auth token's claims (Protocol §4.2.4).

**Federated authorization.** The resource has an access server, and the resource token's `aud` names it. The person server sends the access server the resource token, the agent token and the presented token, signed under `jwks_uri`. The access server issues the auth token, and the person server verifies it before passing it to the agent (Protocol §4.2.5, §9).

The agent's identifier reaches the resource only in the first two modes. In the other three, no token the resource reads carries it.

## Missions govern an agent's work

A mission is a Markdown description of what the agent intends to do. The agent proposes it at its person server, and the person server approves it. Missions are optional. Under a mission, the agent names the mission's hash, `mission_s256`, when it gets a person token, and the hash flows from there into the resource token and the auth token. The person server then judges every token request against the mission and the log of what the agent has done. That reaches the resource only in the three modes where the agent presents a person token (Protocol §4.5, §8).

A person server can also offer a permission endpoint, which the agent asks before an action no resource governs, and an audit endpoint, where the agent reports an action it took. Audit works only under a mission (Protocol §7.7, §7.8).

## Agents can delegate

A resource that needs a downstream resource to serve a request acts as an agent itself, with its own agent token. When it asks for tokens, it passes the token the calling agent presented as `upstream_token` to the person server that token names. This is call chaining (Protocol §10.1.1).

An agent can also run sub-agents. A sub-agent has its own identifier and key, and its agent token carries a `parent_agent` claim naming the parent. Delegation goes one level deep, and only the parent asks the person server for tokens on a sub-agent's behalf (Protocol §10.2).

## Revocation and lifetimes end access

The issuer of a token revokes it with a signed `POST` of the token's `jti` and `exp` to the revocation endpoint of each party that holds it. An agent provider revokes an agent token at the person server, and a person server or access server revokes what it issued at the resource. A revocation cascades: a person server that revokes a person token tells the resource and every access server it presented the token to (Protocol §11.12).

A party that no revocation reaches relies on lifetimes alone. That is at most one hour for a person token or an auth token, five minutes for a resource token, and the agent token's lifetime when a resource accepts the agent token directly.
