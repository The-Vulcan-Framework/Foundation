<h1 align="center">
  <img src="https://the-vulcan-framework.github.io/resources/graphics/logo/foundation.svg"
    height="100"
    alt="Vulcan Foundation"
  />
  <br>
  <a href="https://github.com/The-Vulcan-Framework/.github/blob/master/.github/SUPPORTED_VERSIONS.md">
    <img src="https://img.shields.io/badge/Release-DEV-white?style=flat&amp;labelColor=30363d"
      alt="Release status: Development"
  /></a>
  <a href="./CHANGELOG.md">
    <img src="https://img.shields.io/badge/Version-0.1.0-FF5722?style=flat&amp;labelColor=30363d"
      alt="Development version 0.1.0"
  /></a>
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/License-Vulcan%201.0-FF5722?style=flat&amp;labelColor=30363d"
      alt="Vulcan Framework License 1.0"
  /></a>
</h1>

[![Audit](https://github.com/The-Vulcan-Framework/Foundation/actions/workflows/Audit.yml/badge.svg?branch=develop)](https://github.com/The-Vulcan-Framework/Foundation/actions/workflows/Audit.yml?query=branch%3Adevelop)
[![Deny](https://github.com/The-Vulcan-Framework/Foundation/actions/workflows/Deny.yml/badge.svg?branch=develop)](https://github.com/The-Vulcan-Framework/Foundation/actions/workflows/Deny.yml?query=branch%3Adevelop)
[![Rustdoc](https://github.com/The-Vulcan-Framework/Foundation/actions/workflows/Rustdoc.yml/badge.svg?branch=develop)](https://github.com/The-Vulcan-Framework/Foundation/actions/workflows/Rustdoc.yml?query=branch=develop)
[![Clippy](https://github.com/The-Vulcan-Framework/Foundation/actions/workflows/Clippy.yml/badge.svg?branch=develop)](https://github.com/The-Vulcan-Framework/Foundation/actions/workflows/Clippy.yml?query=branch%3Adevelop)
[![Rustfmt](https://github.com/The-Vulcan-Framework/Foundation/actions/workflows/Rustfmt.yml/badge.svg?branch=develop)](https://github.com/The-Vulcan-Framework/Foundation/actions/workflows/Rustfmt.yml?query=branch%3Adevelop)
[![Tests](https://github.com/The-Vulcan-Framework/Foundation/actions/workflows/Tests.yml/badge.svg?branch=develop)](https://github.com/The-Vulcan-Framework/Foundation/actions/workflows/Tests.yml?query=branch%3Adevelop)
[![MSRV](https://github.com/The-Vulcan-Framework/Foundation/actions/workflows/MSRV.yml/badge.svg?branch=develop)](https://github.com/The-Vulcan-Framework/Foundation/actions/workflows/MSRV.yml?query=branch%3Adevelop)
[![Coverage](https://github.com/The-Vulcan-Framework/Foundation/actions/workflows/Coverage.yml/badge.svg?branch=develop)](https://github.com/The-Vulcan-Framework/Foundation/actions/workflows/Coverage.yml?query=branch%3Adevelop)
[![Codecov](https://codecov.io/gh/The-Vulcan-Framework/Foundation/branch/develop/graph/badge.svg)](https://app.codecov.io/gh/The-Vulcan-Framework/Foundation/tree/develop)

<p>
  <a href="https://github.com/The-Vulcan-Framework/Foundation/commits/develop/">
    <img src="https://img.shields.io/github/last-commit/The-Vulcan-Framework/Foundation/develop?style=flat&amp;logo=github&amp;labelColor=30363d" alt="Last commit on develop" />
  </a>
  <a href="https://github.com/The-Vulcan-Framework/Foundation/commits/develop/">
    <img src="https://img.shields.io/github/commit-activity/m/The-Vulcan-Framework/Foundation/develop?style=flat&amp;logo=github&amp;label=commits&amp;labelColor=30363d" alt="Monthly commit activity on develop" />
  </a>
  <a href="https://github.com/The-Vulcan-Framework/Foundation/compare/master...develop">
    <img src="https://img.shields.io/github/commits-difference/The-Vulcan-Framework/Foundation?base=master&amp;head=develop&amp;style=flat&amp;logo=github&amp;label=ahead%20of%20master&amp;labelColor=30363d" alt="Commits on develop ahead of master" />
  </a>
</p>

**Vulcan Foundation** is the Layer 1 (L1) library of
[The Vulcan Framework](https://github.com/The-Vulcan-Framework).
It is designed to provide reusable Rust types, value objects, collections,
and algorithms that implement the contracts defined in
[Vulcan Core Standard](https://github.com/The-Vulcan-Framework/Core-Standard).

> [!WARNING]
> You are viewing the **`develop` branch**. Use it for development and testing only.
> Public APIs may change without notice. Avoid deploying this branch to production.

[View master](https://github.com/The-Vulcan-Framework/Foundation/tree/master) ·
[Compare changes](https://github.com/The-Vulcan-Framework/Foundation/compare/master...develop) ·
[Read the changelog](./CHANGELOG.md)

---

## <img src="https://the-vulcan-framework.github.io/resources/graphics/icons/vulcan.svg" width="15" alt="" /> Development Workflow

Contributors target `develop` when submitting features and bug fixes.
Maintainers integrate changes here, check compatibility across Vulcan crates,
and create release branches from `develop`.

The version in [Cargo.toml](./Cargo.toml) identifies the package under
development. Commits with the same version can expose different APIs.
When reporting a problem, include the commit you tested.

```sh
git rev-parse HEAD
```

## <img src="https://the-vulcan-framework.github.io/resources/graphics/icons/vulcan.svg" width="15" alt="" /> Foundation Design

[Vulcan Core Standard](https://github.com/The-Vulcan-Framework/Core-Standard)
defines shared traits and enums. Foundation is where concrete types
implement those contracts. Keep application logic, runtime orchestration,
and transport protocols in the layers that use these types.

Foundation uses Rust's standard library (`std`). The current
[Cargo manifest](./Cargo.toml) declares no dependencies or feature flags.
You can build the crate without a separate Core checkout.

When adding a type, document its invariants and test its boundary cases.
For example, a percentage type restricted to 0–100 should accept both
endpoints and reject values outside the range. Include a Rustdoc example
that shows how a caller handles invalid input.

## <img src="https://the-vulcan-framework.github.io/resources/graphics/icons/vulcan.svg" width="15" alt="" /> Getting Started

Use stable Rust with Cargo, Rustfmt, and Clippy. The minimum supported Rust
version is **1.85.0** and the crate uses **Rust 2024**.

```sh
git clone --branch develop https://github.com/The-Vulcan-Framework/Foundation.git
cd Foundation
rustup component add rustfmt clippy
```

### Local Checks

Run these commands from the repository root before opening a pull request.

```sh
cargo fmt --all -- --check
cargo check --locked --all-targets
cargo clippy --locked --all-targets -- -D warnings
cargo test --locked
cargo doc --locked --no-deps
```

To browse the generated API documentation locally, run
`cargo doc --locked --no-deps --open`.

## <img src="https://the-vulcan-framework.github.io/resources/graphics/icons/vulcan.svg" width="15" alt="" /> Testing in Another Project

Choose one of the following dependencies in the consuming project's
`Cargo.toml`. Both configurations expose the library as `vulcan_foundation`.

### Git Dependency

Use this configuration to test commits from `develop`.

```toml
[dependencies]
vulcan-foundation = { git = "https://github.com/The-Vulcan-Framework/Foundation.git", branch = "develop" }
```

If the consuming project already has a lockfile, run
`cargo update -p vulcan-foundation` there to test a newer commit.

### Local Dependency

To test uncommitted changes, place the consuming project and
`Foundation` in the same parent directory. For example, use this
entry in `Vulcan-Playground/Cargo.toml`.

```toml
[dependencies]
vulcan-foundation = { path = "../Foundation" }
```

Run `cargo check` in the consuming project to verify the dependency.
The local path uses whichever branch is checked out in `Foundation`.

## <img src="https://the-vulcan-framework.github.io/resources/graphics/icons/vulcan.svg" width="15" alt="" /> Contributing

Read the [Contributing Guidelines](https://github.com/The-Vulcan-Framework/.github/blob/master/.github/CONTRIBUTING.md)
and [Code of Conduct](https://github.com/The-Vulcan-Framework/.github/blob/master/.github/CODE_OF_CONDUCT.md).
For changes to shared contracts, follow the RFC process in the
[Governance Model](https://github.com/The-Vulcan-Framework/.github/blob/master/.github/GOVERNANCE.md).

Report bugs through [GitHub Issues](https://github.com/The-Vulcan-Framework/Foundation/issues).
Report suspected vulnerabilities privately by following the
[Security Policy](https://github.com/The-Vulcan-Framework/.github/blob/master/.github/SECURITY.md).

## <img src="https://the-vulcan-framework.github.io/resources/graphics/icons/vulcan.svg" width="15" alt="" /> Authors and Contributors

The Vulcan Framework is developed and maintained through the collective
efforts of its teams and individual contributors.

- See [Authors](./.github/AUTHORS.md) for information about the teams,
  their responsibilities, and project maintenance.
- See [Contributors](./.github/CONTRIBUTORS.md) for information about
  individual contributions and community involvement.

The [CODEOWNERS](./.github/CODEOWNERS) file identifies the teams
responsible for reviewing changes to specific files and directories.

## <img src="https://the-vulcan-framework.github.io/resources/graphics/icons/vulcan.svg" width="15" alt="" /> Authors and Contributors

The Vulcan Framework is developed and maintained through the collective
efforts of its teams and individual contributors.

- See [Authors](./.github/AUTHORS.md) for information about the teams,
  their responsibilities, and project maintenance.
- See [Contributors](./.github/CONTRIBUTORS.md) for information about
  individual contributions and community involvement.

The [CODEOWNERS](./.github/CODEOWNERS) file identifies the teams
responsible for reviewing changes to specific files and directories.

## <img src="https://the-vulcan-framework.github.io/resources/graphics/icons/vulcan.svg" width="15" alt="" /> Citation

If you use Vulcan Core Standard in research, publications, or other
academic work, please cite the project using the metadata provided
in [CITATION.cff](./CITATION.cff).

## <img src="https://the-vulcan-framework.github.io/resources/graphics/icons/vulcan.svg" width="15" alt="" /> Brand & Trademark

The Vulcan Framework maintains a consistent visual identity across
all official projects, repositories, and documentation.

- Refer to our [Brand Guidelines](https://github.com/The-Vulcan-Framework/.github/blob/master/BRAND.md)
  for the correct use of logos, icons, colors, typography, and other
  visual identity elements.
- Review our [Trademark Policy](https://github.com/The-Vulcan-Framework/.github/blob/master/TRADEMARK.md)
  for permitted uses of the Vulcan name, trademarks, and associated branding.

## <img src="https://the-vulcan-framework.github.io/resources/graphics/icons/vulcan.svg" width="15" alt="" /> License

Usage, distribution, and modification are subject to the terms
and conditions defined in the license.

For more details, see the full [LICENSE](./LICENSE).