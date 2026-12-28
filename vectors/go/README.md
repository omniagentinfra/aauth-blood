# Go SDK wire-format vectors

These nine JSON files are `testdata/vectors/*.json` from the AAuth Go SDK at [`aauth-dev/aauth-go@ae3796e3d77803aae5b542fb89aa96288d9c5190`](https://github.com/aauth-dev/aauth-go/tree/ae3796e3d77803aae5b542fb89aa96288d9c5190/testdata/vectors), copied unchanged. They are covered by the Go SDK's MIT license in [`LICENSE`](LICENSE).

The Go SDK implements `draft-hardt-oauth-aauth-protocol-11` and `draft-hardt-httpbis-signature-key-09`, the drafts the pinned specs derive from. Where a vector disagrees with a pinned spec, this SDK follows the pinned spec and changes the expectation in the test code that runs the vector, not in these files; see [`SPEC.md`](../../SPEC.md).
