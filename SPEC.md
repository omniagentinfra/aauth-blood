# Pinned sources

This SDK implements fixed revisions of the AAuth specifications. The pins move only in a commit of their own that says what changed in the spec and what the SDK changed to match.

| Source | Revision | Pinned at |
| --- | --- | --- |
| AAuth Protocol 1.0 | draft 00 (`aauth-protocol-1_0.md`) | [`openid/aauth-protocol@9a92f1672c500a0a64d45fa68e8995b9fac314a7`](https://github.com/openid/aauth-protocol/blob/9a92f1672c500a0a64d45fa68e8995b9fac314a7/aauth-protocol-1_0.md) |
| OpenID Signature Keys 1.0 | draft 00 (`openid-signature-keys-1_0.md`) | [`openid/signature-keys@e3d423f2514c4cb02efdcdc589d844afbc643623`](https://github.com/openid/signature-keys/blob/e3d423f2514c4cb02efdcdc589d844afbc643623/openid-signature-keys-1_0.md) |
| Go reference SDK, for comparison only | implements AAuth draft -11 | [`aauth-dev/aauth-go@ae3796e3d77803aae5b542fb89aa96288d9c5190`](https://github.com/aauth-dev/aauth-go/tree/ae3796e3d77803aae5b542fb89aa96288d9c5190) |

The `aauth` package exposes the two spec pins as `aauth.PROTOCOL_SPEC`, `aauth.PROTOCOL_SPEC_COMMIT`, `aauth.SIGNATURE_KEYS_SPEC` and `aauth.SIGNATURE_KEYS_SPEC_COMMIT`; a test in `aauth/aauth_tests.blood` fails when the commits drift from this table.

## Where the Go SDK and 1.0 draft 00 disagree, this SDK follows 1.0 draft 00

AAuth Protocol 1.0 draft 00 is draft -11 plus later edits, so some of the Go SDK's behavior and test vectors describe the older draft. The pull request that runs a vector file lists each vector whose expectation it changes, with the section of 1.0 draft 00 that requires the change.

## Test vectors

`vectors/go/` holds the Go SDK's nine wire-format vector files, copied unchanged from `testdata/vectors/` at the pinned commit, under the Go SDK's MIT license. Each protocol module's tests run the cases that cover it.
