# Stability

zopa follows [Semantic Versioning](https://semver.org/). This covers the wasm module, not the Zig source or `tools/`.

## Kept in 1.x

- The [exports and imports](proxy-wasm.md#exports): names, parameters and return codes.
- The [policy AST](ast.md): a policy that builds keeps building and keeps its decisions.
- The [plugin configuration](proxy-wasm.md#plugin-configuration), the target rule of each phase, the input fields and the deny statuses.
- Anything zopa cannot decide is a deny.

## Can change in a minor release

- New exports, AST nodes, optional fields, builtins and input fields.
- Log messages, the size of the module and its memory use.
- The [limits](ast.md#limits), upwards.
- A decision that differs from OPA or from the JSON the backend reads. The [changelog](../CHANGELOG.md) lists each one, and a security fix can ship it in a patch release.
