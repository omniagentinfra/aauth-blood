# aauth-blood

AAuth reference SDK for the [Blood](https://github.com/anomalyco/blood) language, documented at <https://omniagentinfra.github.io/aauth-blood/>. AAuth lets AI agents sign their HTTP requests with their own keys and get authorization from a person's server. This SDK aims to cover every AAuth role: agent, resource, agent provider, person server and access server.

> **Pre-alpha, not for production.** Blood is pre-alpha, and this SDK signs and verifies with Blood's cryptography and TLS, which [Blood's own README](https://github.com/anomalyco/blood) calls unaudited. Use it to learn and to test interoperability, not to protect anything real.

## Specifications

The SDK tracks these revisions; [`SPEC.md`](SPEC.md) pins each to a commit.

- AAuth Protocol 1.0, draft 00
- OpenID Signature Keys 1.0, draft 00

The [Go reference SDK](https://github.com/aauth-dev/aauth-go) is the comparison point, and its wire-format test vectors are in [`vectors/go/`](vectors/go/). It implements the earlier IETF drafts of both specifications (protocol -11 and signature keys -09); where they disagree with the revisions above, this SDK follows the revisions above.

## Milestones

1. **A: wire formats.** Keys, signed tokens, HTTP Message Signatures, AAuth headers and metadata pass the Go SDK's vectors.
2. **B: an agent reaches a resource**, tagged v0.1.0. Resource verification and challenges, the agent's signing and token exchange, deferred responses, revocation and delegation.
3. **C: the three servers.** Agent provider, person server with missions, permission and audit, and access server with federation.
4. **D: real HTTP, sandbox and release**, tagged v0.2.0. An HTTP binding, a sandbox that runs every role, and interop runs against the Go and TypeScript SDKs.

## Use it

The SDK has no protocol code yet. Once it is tagged, add it to a Blood package with:

```sh
blood pkg add github:omniagentinfra/aauth-blood@TAG --path aauth
```

## Develop

Install Clang 16 or newer and Blood 0.0.24 (`.agents/setup` does both on Debian 13 or Ubuntu 24.04), then run the checks from the repository root:

```sh
blood check
blood lint
blood test
```

The documentation site is built with MkDocs Material from `docs/` and `mkdocs.yml`. To check it, install [uv](https://docs.astral.sh/uv/) and run the strict build, which uses the exact versions in `docs/uv.lock`:

```sh
uv run --project docs --locked mkdocs build --strict
```

## License

Apache-2.0; see [`LICENSE`](LICENSE). The vendored Blood skill in `.agents/skills/blood/` and the Go SDK vectors in `vectors/go/` keep their MIT licenses.
