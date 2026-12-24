# Quick start

Load `zopa.wasm` in Node and make three decisions with the role-based policy from [examples/decide/](../examples/decide/): a request it denies, the same request with the missing permission granted, and an input it cannot parse. You need Node 18 or later, and Zig 0.17.0 if you build the module yourself.

## Install

The runner and the example policy are in the repository, so start from a clone:

```sh
git clone --depth 1 https://github.com/dyokto/zopa
cd zopa
```

<!-- tabs -->

### Release download

Each release attaches the module as `zopa-<tag>.wasm` with a SHA-256 file. This puts it at `zopa.wasm` in the clone.

<!-- test: skip -->
```console
$ curl -fsSLO https://github.com/dyokto/zopa/releases/download/v1.0.0/zopa-v1.0.0.wasm
$ curl -fsSLO https://github.com/dyokto/zopa/releases/download/v1.0.0/zopa-v1.0.0.wasm.sha256
$ shasum -a 256 -c zopa-v1.0.0.wasm.sha256
zopa-v1.0.0.wasm: OK
$ mv zopa-v1.0.0.wasm zopa.wasm
```

### Build from source

Needs Zig 0.17.0, the version pinned in CI and the Dockerfile. `build.zig.zon` declares no dependencies, so nothing is fetched.

```console
$ zig version
0.17.0
$ zig build --release=small
$ cp zig-out/bin/zopa.wasm .
```

<!-- /tabs -->

## A request the policy denies

[`policy.json`](../examples/decide/policy.json) is a default-deny rule written as zopa's JSON AST; [`policy.rego`](../examples/decide/policy.rego) is the same policy in Rego. It allows a request when the path starts with `/api/`, the role is not `suspended`, and `required_perms` is not empty, and every entry in it is among the user's `perms`.

In [`request-denied.json`](../examples/decide/request-denied.json) an `editor` sends `POST /api/v2/orders`, which requires `orders:read` and `orders:write`, but holds only `orders:read` and `reports:read`:

```json
"user": { "role": "editor", "perms": ["orders:read", "reports:read"] },
"required_perms": ["orders:read", "orders:write"]
```

[`decide.mjs`](../examples/decide/decide.mjs) passes both files to the `evaluate` export, prints the decision and exits `0` for allow, `1` for deny and `2` for an error. A script that gates on it must allow only on exit `0` and treat any other code as deny, so that an error never lets a request through.

<!-- test: exit=1 -->
```console
$ node examples/decide/decide.mjs zopa.wasm examples/decide/policy.json examples/decide/request-denied.json
deny
```

zopa returns a decision, not a reason: it does not say which condition failed.

## The same request with the permission granted

[`request-allowed.json`](../examples/decide/request-allowed.json) differs in one line, `orders:write` added to the user's `perms`:

```json
"user": { "role": "editor", "perms": ["orders:read", "orders:write", "reports:read"] },
```

```console
$ node examples/decide/decide.mjs zopa.wasm examples/decide/policy.json examples/decide/request-allowed.json
allow
```

## A request with no role

[`request-no-role.json`](../examples/decide/request-no-role.json) is the allowed request without `user.role`. In Rego, `input.user.role != "suspended"` is undefined when `role` is missing, so the rule does not hold. The JSON policy uses a `compare` with `neq`, which behaves the same way; a `not` around an `eq` would hold for a missing role and allow the request.

<!-- test: exit=1 -->
```console
$ node examples/decide/decide.mjs zopa.wasm examples/decide/policy.json examples/decide/request-no-role.json
deny
```

## A request that requires nothing

[`request-empty-perms.json`](../examples/decide/request-empty-perms.json) is the allowed request with `required_perms` set to `[]`. `every` over an empty list holds, so without a guard the rule would allow it whatever the user's `perms`. Both policies check `count(input.required_perms) > 0` first:

<!-- test: exit=1 -->
```console
$ node examples/decide/decide.mjs zopa.wasm examples/decide/policy.json examples/decide/request-empty-perms.json
deny
```

## An input it cannot parse

Anything zopa cannot parse or evaluate returns `-1`, which a host must treat as deny. Passing a Markdown file as the input:

<!-- test: exit=2 -->
```console
$ node examples/decide/decide.mjs zopa.wasm examples/decide/policy.json README.md
error (-1): treated as deny
```

## Verify a release

Each release has the module signed keylessly with cosign (`zopa-<tag>.wasm.sigstore.json`), a CycloneDX SBOM with its own signature, and SLSA v1.0 provenance (`zopa-<tag>.wasm.intoto.jsonl`). Releases up to v0.8.0 were built and signed as `kanywst/zopa`, before the repository moved; later releases are signed as `dyokto/zopa`.

<!-- test: skip -->
```console
$ gh release download v1.0.0 -R dyokto/zopa
$ cosign verify-blob \
    --bundle zopa-v1.0.0.wasm.sigstore.json \
    --certificate-identity https://github.com/dyokto/zopa/.github/workflows/release.yml@refs/tags/v1.0.0 \
    --certificate-oidc-issuer https://token.actions.githubusercontent.com \
    zopa-v1.0.0.wasm
Verified OK
$ gh attestation verify zopa-v1.0.0.wasm --repo dyokto/zopa \
    --signer-workflow dyokto/zopa/.github/workflows/release.yml \
    --source-ref refs/tags/v1.0.0
Loaded digest sha256:e913876093ac778387b2013c5c06896c51610b69dc3e491de5cd96b63c9305b1 for file://zopa-v1.0.0.wasm
Loaded 1 attestation from GitHub API
...
✓ Verification succeeded!
```

Up to v0.8.0 the provenance came from `slsa-github-generator`. Those releases have no GitHub attestation, so check the release asset with `slsa-verifier`:

<!-- test: skip -->
```console
$ slsa-verifier verify-artifact zopa-v0.8.0.wasm \
    --provenance-path zopa-v0.8.0.wasm.intoto.jsonl \
    --source-uri github.com/kanywst/zopa --source-tag v0.8.0
...
PASSED: SLSA verification passed
```

[SECURITY.md](../SECURITY.md#verifying-a-release) also checks the SBOM signature and that the SBOM describes this module.

## Next

- [Policy AST](ast.md): every node type, the four builtins, and multi-package bundles
- [Envoy proxy-wasm filter](proxy-wasm.md): the same module as an HTTP filter, with phases and body buffering
- [AuthZEN](authzen.md): an AuthZEN Access Evaluation request as zopa input, and why `-1` must map to `false`
- [Architecture](architecture.md): the host allocator, the per-request arena, and compiled policies
