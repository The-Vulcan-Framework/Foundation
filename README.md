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
      alt="Development version"
  /></a>
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/License-Vulcan%201.0-FF5722?style=flat&amp;labelColor=30363d"
      alt="Vulcan Framework License 1.0"
  /></a>
</h1>

<p>
  <a href="https://github.com/The-Vulcan-Framework/Foundation">
    <img src="https://img.shields.io/github/created-at/The-Vulcan-Framework/Foundation?style=flat&amp;logo=github&amp;label=created&amp;labelColor=30363d" alt="Repository creation date" />
  </a>
  <a href="https://github.com/The-Vulcan-Framework/Foundation/commits/master/">
    <img src="https://img.shields.io/github/last-commit/The-Vulcan-Framework/Foundation/master?style=flat&amp;logo=github&amp;labelColor=30363d" alt="Last commit on master" />
  </a>
  <a href="https://github.com/The-Vulcan-Framework/Foundation/graphs/commit-activity">
    <img src="https://img.shields.io/github/commit-activity/m/The-Vulcan-Framework/Foundation/master?style=flat&amp;logo=github&amp;label=commits&amp;labelColor=30363d" alt="Monthly commit activity" />
  </a>
  <a href="https://github.com/The-Vulcan-Framework/Foundation/graphs/contributors">
    <img src="https://img.shields.io/github/contributors/The-Vulcan-Framework/Foundation?style=flat&amp;logo=github&amp;labelColor=30363d" alt="Repository contributors" />
  </a>
  <a href="https://github.com/The-Vulcan-Framework/Foundation/">
    <img src="https://img.shields.io/github/languages/count/The-Vulcan-Framework/Foundation?style=flat&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIGhlaWdodD0iMjRweCIgdmlld0JveD0iMCAtOTYwIDk2MCA5NjAiIHdpZHRoPSIyNHB4IiBmaWxsPSIjOTU5ZGE1Ij48cGF0aCBkPSJNMzIwLTI0MCA4MC00ODBsMjQwLTI0MCA1NyA1Ny0xODQgMTg0IDE4MyAxODMtNTYgNTZabTMyMCAwLTU3LTU3IDE4NC0xODQtMTgzLTE4MyA1Ni01NiAyNDAgMjQwLTI0MCAyNDBaIi8+PC9zdmc+&logoColor=959da5&label=language%20count&labelColor=31373e"
      alt="GitHub language count"
  /></a>
  <a href="https://github.com/The-Vulcan-Framework/Foundation/">
    <img src="https://img.shields.io/github/languages/top/The-Vulcan-Framework/Foundation?style=flat&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIGhlaWdodD0iMjRweCIgdmlld0JveD0iMCAtOTYwIDk2MCA5NjAiIHdpZHRoPSIyNHB4IiBmaWxsPSIjOTU5ZGE1Ij48cGF0aCBkPSJNMzIwLTI0MCA4MC00ODBsMjQwLTI0MCA1NyA1Ny0xODQgMTg0IDE4MyAxODMtNTYgNTZabTMyMCAwLTU3LTU3IDE4NC0xODQtMTgzLTE4MyA1Ni01NiAyNDAgMjQwLTI0MCAyNDBaIi8+PC9zdmc+&logoColor=959da5&label=top%20language&labelColor=31373e"
      alt="GitHub top language"
  /></a>
  <a href="https://github.com/The-Vulcan-Framework/Foundation">
    <img src="https://img.shields.io/github/repo-size/The-Vulcan-Framework/Foundation?style=flat&amp;logo=github&amp;labelColor=30363d"
      alt="Repository size"
  /></a>
  <a href="https://github.com/The-Vulcan-Framework/Foundation">
    <img src="https://img.shields.io/github/languages/code-size/The-Vulcan-Framework/Foundation?style=flat&amp;logo=github&amp;labelColor=30363d"
      alt="Source code size"
  /></a>
</p>

**Vulcan Foundation** is the Layer 1 (L1) library of
[The Vulcan Framework](https://github.com/The-Vulcan-Framework).
It is designed to provide reusable Rust types, value objects, collections,
and algorithms that implement the contracts defined in
[Vulcan Core Standard](https://github.com/The-Vulcan-Framework/Core-Standard).

---

## <img src="https://the-vulcan-framework.github.io/resources/graphics/icons/vulcan.svg" width="15" alt="" /> About Vulcan

**Vulcan** is a modular Rust framework designed for building HTTP services,
command-line tools, desktop applications, background workers, and other
application types.

Its architecture is guided by the following principles.

- **Rust First** – Embrace Rust's ownership model, type system, and idioms.
- **Modularity** – Build independent, reusable, and composable components.g
- **Type Safety** – Express constraints and invariants through the type system.
- **Memory Safety** – Prefer safe Rust and explicit ownership.
- **Performance** – Minimize unnecessary allocations and runtime overhead.
- **Explicitness** – Keep dependencies, behavior, and control flow visible.
- **Portability** – Support multiple platforms and execution environments.
- **Maintainability** – Preserve clear boundaries and predictable APIs.

Vulcan combines layered architecture with ports and adapters to separate
application logic from execution environments and external integrations.

## <img src="https://the-vulcan-framework.github.io/resources/graphics/icons/vulcan.svg" width="15" alt="" /> Repository Purpose

Foundation gives Vulcan components a shared implementation of common
operations. For example, a percentage type could validate its range at
construction so that callers can rely on the value being between 0 and 100.

The planned scope includes the following components.

- **Value objects** that enforce constraints when values are created.
- **Text types** for working with borrowed and owned strings.
- **Collections and data structures** for storing and traversing values.
- **Conversions and algorithms** that operate on these types.

Application startup, service registration, database access, and transport
protocols belong to higher layers. Foundation types should be usable in a
command-line tool, an HTTP service, or a worker without starting a runtime.

## <img src="https://the-vulcan-framework.github.io/resources/graphics/icons/vulcan.svg" width="15" alt="" /> Architecture

The Vulcan Framework organizes its components into six architectural layers.

| Layer | Name | Responsibility |
|-------|------|----------------|
| L0 | Standard | Fundamental types, contracts, and abstractions |
| **L1** | **Foundation** | Concrete types, collections, and reusable algorithms |
| L2 | Runtime | Application execution, lifecycle, and orchestration |
| L3 | Capability | Reusable functional capabilities |
| L4 | Adapter | Transport protocols and external integrations |
| L5 | Application | Application composition and business logic |

Dependencies may point toward lower layers or remain within the same
layer, provided that no circular dependencies are introduced.

Foundation depends on the contracts in Core Standard (L0). Core Standard
remains independent of Foundation. For example, Core can define how a
collection reports its length while Foundation chooses how to store its items.

### Memory Allocation

Foundation targets `#![no_std]` with Rust's `alloc` crate. This allows
implementations to use owned types such as `String` and `Vec<T>` without
requiring the full standard library. Applications that use heap allocation
must provide an allocator through their execution environment.

## <img src="https://the-vulcan-framework.github.io/resources/graphics/icons/vulcan.svg" width="15" alt="" /> Requirements

| Requirement | Specification |
|-------------|---------------|
| Cargo package | `vulcan-foundation` |
| Library name | `vulcan_foundation` |
| Programming language | Rust |
| Rust edition | 2024 |
| Minimum supported Rust version (MSRV) | 1.85.0 |
| Toolchain | Stable |
| Package manager | Cargo |
| Documentation | Rustdoc |

### Target Platforms

| Platform | Architecture | Support Target |
|----------|--------------|----------------|
| Linux | x86_64, ARM64 | Primary |
| Windows | x86_64, ARM64 | Primary |
| macOS | x86_64, ARM64 | Primary |
| FreeBSD | x86_64 | Secondary |

Additional platforms may be supported depending on individual
component requirements and compatibility.

## <img src="https://the-vulcan-framework.github.io/resources/graphics/icons/vulcan.svg" width="15" alt="" /> Installation

> [!IMPORTANT]
> Vulcan Foundation is currently under active development.
> A stable release is not yet available.
> Public APIs and implementation details may change without notice.

Installation instructions will be provided with the first published release.

For development and experimental usage, refer to the
[development branch](https://github.com/The-Vulcan-Framework/Foundation/tree/develop).

## <img src="https://the-vulcan-framework.github.io/resources/graphics/icons/vulcan.svg" width="15" alt="" /> Documentation

Project documentation covers architectural principles, public APIs,
component responsibilities, and usage examples.

- [Official Website](https://the-vulcan-framework.github.io/)
- [GitHub Organization](https://github.com/The-Vulcan-Framework)
- [Changelog](./CHANGELOG.md)

Once the crate is available locally, API documentation can be generated
using Rustdoc.

```sh
cargo doc --no-deps --open
```

## <img src="https://the-vulcan-framework.github.io/resources/graphics/icons/vulcan.svg" width="15" alt="" /> Versioning and Support

Vulcan Core Standard follows
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

| Version | Description |
|---------|-------------|
| MAJOR | Backward-incompatible changes |
| MINOR | Backward-compatible functionality |
| PATCH | Backward-compatible fixes |

During initial development (`0.x.x`), public APIs may change between
releases as the architecture evolves.

All notable changes are documented in the [Changelog](./CHANGELOG.md).

For release lifecycle information, maintenance periods, and security
support, refer to the
[Supported Versions](https://github.com/The-Vulcan-Framework/.github/blob/master/.github/SUPPORTED_VERSIONS.md)
policy.

## <img src="https://the-vulcan-framework.github.io/resources/graphics/icons/vulcan.svg" width="15" alt="" /> Security

The Vulcan Framework takes security vulnerabilities seriously.

If you discover a potential vulnerability, please report it privately
according to our
[Security Policy](https://github.com/The-Vulcan-Framework/.github/blob/master/.github/SECURITY.md).

Do not disclose unresolved security vulnerabilities through public
issues, pull requests, or discussions.

## <img src="https://the-vulcan-framework.github.io/resources/graphics/icons/vulcan.svg" width="15" alt="" /> Community

[![Watchers](https://img.shields.io/github/watchers/The-Vulcan-Framework/Foundation?style=social)](https://github.com/The-Vulcan-Framework/Foundation/watchers)
[![Stars](https://img.shields.io/github/stars/The-Vulcan-Framework/Foundation?style=social)](https://github.com/The-Vulcan-Framework/Foundation/stargazers)
[![Forks](https://img.shields.io/github/forks/The-Vulcan-Framework/Foundation?style=social)](https://github.com/The-Vulcan-Framework/Foundation/forks)

The Vulcan Framework welcomes community participation, feedback,
and contributions across its ecosystem.

- Review our [Code of Conduct](https://github.com/The-Vulcan-Framework/.github/blob/master/.github/CODE_OF_CONDUCT.md)
  to understand the standards of behavior expected within our community.
- Read our [Contributing Guidelines](https://github.com/The-Vulcan-Framework/.github/blob/master/.github/CONTRIBUTING.md)
  to learn how to contribute to the project.
- Explore our [Governance Model](https://github.com/The-Vulcan-Framework/.github/blob/master/.github/GOVERNANCE.md)
  to understand organizational roles, decision-making, the RFC process,
  and release management.

## <img src="https://the-vulcan-framework.github.io/resources/graphics/icons/vulcan.svg" width="15" alt="" /> Support

<p>
  <a href="https://github.com/The-Vulcan-Framework/Foundation/issues">
    <img src="https://img.shields.io/github/issues/The-Vulcan-Framework/Foundation?label=open%20issues&amp;style=flat&amp;logo=github&amp;labelColor=30363d"
      alt="Open issues"
  /></a>
  <a href="https://github.com/The-Vulcan-Framework/Foundation/pulls">
    <img src="https://img.shields.io/github/issues-pr/The-Vulcan-Framework/Foundation?style=flat&amp;logo=github&amp;labelColor=30363d"
      alt="Open pull requests"
  /></a>
</p>

For assistance with Vulcan Core Standard, use the following resources.

- [GitHub Discussions](https://github.com/orgs/The-Vulcan-Framework/discussions)
  for questions, technical guidance, and general discussions.
- [GitHub Issues](https://github.com/The-Vulcan-Framework/Foundation/issues)
  for bug reports and repository-specific issues.
- [Support Guidelines](https://github.com/The-Vulcan-Framework/.github/blob/master/.github/SUPPORT.md)
  for information about requesting assistance.
- [Official Documentation](https://the-vulcan-framework.github.io/)
  for guides, examples, and technical references.

Standard edition support is provided on a best-effort basis,
without guaranteed response or resolution times.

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