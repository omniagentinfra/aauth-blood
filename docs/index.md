# aauth-blood

aauth-blood is an AAuth reference SDK for the [Blood](https://github.com/anomalyco/blood) language. AAuth lets AI agents sign their HTTP requests with their own keys and get authorization from a person's server.

!!! danger "Pre-alpha, not for production"

    Blood is pre-alpha, and this SDK signs and verifies with Blood's cryptography and TLS, which [Blood's own README](https://github.com/anomalyco/blood) calls unaudited. Use it to learn and to test interoperability, not to protect anything real.

## The SDK has no protocol code yet

The `aauth` package holds only the names and commits of the two specifications it implements. The SDK will cover every AAuth role: agent, resource, agent provider, person server and access server. Four milestones add that code, as the [README](https://github.com/omniagentinfra/aauth-blood#milestones) lists. Each part gets its page on this site in the pull request that adds it, so the site describes only what is merged.

## The SDK follows two pinned specifications

| Specification | Revision | Pinned at |
| --- | --- | --- |
| AAuth Protocol 1.0 | draft 00 | [`openid/aauth-protocol@9a92f16`](https://github.com/openid/aauth-protocol/blob/9a92f1672c500a0a64d45fa68e8995b9fac314a7/aauth-protocol-1_0.md) |
| OpenID Signature Keys 1.0 | draft 00 | [`openid/signature-keys@e3d423f`](https://github.com/openid/signature-keys/blob/e3d423f2514c4cb02efdcdc589d844afbc643623/openid-signature-keys-1_0.md) |

The [Go reference SDK](https://github.com/aauth-dev/aauth-go) is the comparison point, and the repository holds its wire-format test vectors in `vectors/go/`. Later tasks add the tests that run them. The Go SDK implements earlier drafts of both specifications. Where those drafts disagree with the pinned ones, this SDK follows the pinned ones. [`SPEC.md`](https://github.com/omniagentinfra/aauth-blood/blob/main/SPEC.md) records the pins and how they move.

## Where to go next

- [Getting started](getting-started.md) adds the `aauth` package to a Blood package.
- [How AAuth works](how-aauth-works.md) explains the roles, the tokens and the five resource access modes.
- The role pages say what each role does and when the SDK will implement it: [agent](roles/agent/index.md), [resource](roles/resource/index.md), [agent provider](roles/agent-provider/index.md), [person server](roles/person-server/index.md) and [access server](roles/access-server/index.md).
