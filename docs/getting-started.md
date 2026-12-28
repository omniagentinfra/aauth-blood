# Getting started

This page adds the `aauth` package to a new Blood package and runs a test against it. The package has no protocol code yet, so a consumer can use only its four spec-pin constants:

| Constant | Value |
| --- | --- |
| `aauth.PROTOCOL_SPEC` | `"aauth-protocol-1_0-00"` |
| `aauth.PROTOCOL_SPEC_COMMIT` | `"9a92f1672c500a0a64d45fa68e8995b9fac314a7"` |
| `aauth.SIGNATURE_KEYS_SPEC` | `"openid-signature-keys-1_0-00"` |
| `aauth.SIGNATURE_KEYS_SPEC_COMMIT` | `"e3d423f2514c4cb02efdcdc589d844afbc643623"` |

## Install Blood 0.0.24

The SDK is pinned to Blood 0.0.24, and Blood makes no promise of backward compatibility, so install exactly that version. Blood also needs Clang 16 or newer and `ld.lld` on the `PATH`. Blood's installer verifies the release archive against its published SHA-256 sums:

```sh
curl -fsSL --compressed -o install.sh https://raw.githubusercontent.com/anomalyco/blood/v0.0.24/tools/install/install.sh
sh install.sh --version 0.0.24
export PATH="$HOME/.blood/bin:$PATH"
blood --version
```

The last command prints:

```text
blood 0.0.24 (store vintage #e480e909)
```

## Add the package

Create a library package and add `aauth` from this repository:

```sh
blood new hello --lib
cd hello
blood pkg add github:omniagentinfra/aauth-blood --branch main --path aauth
```

`blood pkg add` writes the dependency into `package.blood` and locks it in `package.lock`:

```text
pkg: added aauth
  Dep { name: "aauth", source: .Git { url: "https://github.com/omniagentinfra/aauth-blood.git", branch: "main", path: "aauth" } }
  + aauth 0.0.0 (a51dfbbc076f)
  + jwt 0.1.0 (41b020de0f82)
```

The repository has no release tags yet, so the dependency follows `main`. The commit in the output is whatever `main` points to when you run the command. `jwt` comes from Blood's own repository at the `v0.0.24` tag.

## Declare no host access

The `aauth` package declares no host access, so a package that declares `caps: []` can depend on it. Add `caps: []` to `package.blood`:

```blood
Package {
    name: "hello"
    version: "0.1.0"
    caps: []
    deps: [Dep { name: "aauth", source: .Git { url: "https://github.com/omniagentinfra/aauth-blood.git", branch: "main", path: "aauth" } }]
}
```

Then lock again. `blood pkg lock` refuses a dependency that needs more host access than the package declares:

```sh
blood pkg lock
```

```text
pkg: 2 verified dependencies
```

## Run a test

Replace `lib.blood` with a test that reads the constants:

```blood
namespace hello

test "aauth implements the pinned specs" {
    assert aauth.PROTOCOL_SPEC == "aauth-protocol-1_0-00"
    assert aauth.SIGNATURE_KEYS_SPEC == "openid-signature-keys-1_0-00"
}
```

```sh
blood test
```

```text
ok listed=0 picked=1 executed=1 passed=1 failed=0 skipped=0 refused=0
```
