# aauth-blood

AAuth reference SDK in Blood, a pre-alpha language that is not in your training data.

- Load the `blood` skill (`.agents/skills/blood/`) before reading or writing any `.blood` file, including the manifests `package.blood` and `workspace.blood`. `blood guide packages` covers manifests, workspaces and capabilities.
- The finish gate, run from the repository root before you commit, is `blood check`, `blood lint` and `blood test`.
- The `aauth` package stays `caps: []`; its tests may get host access through `test_caps`. Code that needs host access, such as the file system for ES256 or the network for HTTP, goes in a separate workspace member.
- The spec pins are in `SPEC.md` and mirrored as constants in `aauth/aauth.blood`; a test fails when the two drift. The Go SDK's test vectors are in `vectors/go/`, unchanged; where they disagree with AAuth Protocol 1.0 draft 00, follow 1.0 draft 00 and change the expectation in the runner (the test code that runs the vector file), not the vector file.
- The toolchain is pinned to Blood 0.0.24 in `workspace.blood` and `.agents/setup`, and `.github/workflows/ci.yml` names the version in its install step. Blood has no backward compatibility, so move the pin only in a commit of its own that changes all three, runs `blood pkg update`, and refreshes the vendored skill.

## Refreshing the vendored skill

`.agents/skills/blood/` is the toolchain's `share/skill/` copied unchanged, plus Blood's MIT `LICENSE`. After installing the new toolchain, replace it from the repository root:

```sh
v=X.Y.Z
rm -rf .agents/skills/blood
cp -r "$HOME/.blood/toolchains/v$v/share/skill" .agents/skills/blood
cp "$HOME/.blood/toolchains/v$v/LICENSE" .agents/skills/blood/LICENSE
```
