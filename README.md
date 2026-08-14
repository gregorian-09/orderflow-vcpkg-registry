# Orderflow vcpkg Git Registry

This repository is the official vcpkg custom registry for Orderflow C ABI
packages, currently publishing:

- `orderflow-c`

The current baseline tracks Orderflow `v0.5.0`.

The curated-registry PR in `microsoft/vcpkg` was closed due to project maturity
requirements, so this Git registry is the supported path.

## Use This Registry

1. Copy `vcpkg-configuration.example.json` into your consumer project as
   `vcpkg-configuration.json`.
2. Replace `<registry-commit-sha>` with a commit from this repository:

```bash
git ls-remote https://github.com/gregorian-09/orderflow-vcpkg-registry.git HEAD
```

3. Add dependency in your project's `vcpkg.json`:

```json
{
  "dependencies": [
    "orderflow-c"
  ]
}
```

4. Install:

```bash
VCPKG_BINARY_SOURCES=clear vcpkg install
```

`VCPKG_BINARY_SOURCES=clear` disables binary-cache upload/download and avoids
non-fatal cache-submission warnings in ephemeral environments.

## Registry Layout

- `ports/orderflow-c/*`: current port files.
- `versions/baseline.json`: default baseline mapping.
- `versions/o-/orderflow-c.json`: version index via `git-tree` entries.
