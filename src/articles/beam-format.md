# The BEAM Package Format

BEAM Packages explores a familiar way to describe, build and share Erlang
libraries and applications, including libraries with native code. The format
is experimental: local package graphs work today, while registry distribution
and several richer build features remain future work.

## What a package describes today

A source project uses a `beam.toml` manifest to declare its identity, explicit
source files, exported headers and resources, dependencies, and any native
build recipe. It can also declare an application resource or a program entry.
Application metadata alone does not start an OTP application.

Dependencies currently name exact versions and explicit local source or archive
locations. The builder records the selected dependency closure in `beam.lock`,
with SHA-256 archive identities. It detects conflicting providers and dependency
selections; package names do not create separate Erlang module namespaces.
There is no version-range solver or automatic network acquisition.

The generated `.bpkg.tar.gz` archive contains compiled modules, portable package
metadata, licenses and selected headers or resources. Local source locations
and development tasks are excluded. Installation verifies the locked archive
selection and materializes a project-local environment that can be run or
opened in the [project shell](/learn/repl-shell).

## Native code and platform identity

A package may own a CMake recipe that produces explicitly declared native
outputs. NIF bindings are declared separately, so merely installing a shared
library does not implicitly activate it. The builder uses the selected installed
SDK; native artifacts carry matching SDK provenance and must agree with the
runtime that consumes them.

Current native builds support the host Linux interpreter and JIT SDKs.
Cross-compilation is rejected. Native recipes execute trusted build code, and
archives do not automatically bundle system C/C++ runtime dependencies. This
is an experimental matching-build contract, not a stable native ABI.

## Scripts, tools and future distribution

Source manifests can define development tasks as literal argument arrays.
Those tasks belong to the checkout and are excluded from archives, locks and
installed environments. See [building and packaging](/learn/beamify) for the
current workflow.

The broader goal remains a simple format that can serve libraries, framework
components, command-line tools and applications. Version constraints, separate
build dependencies, compiler plugins, driver packaging, platform-specific artifact
selection and registry publication need further design and implementation.
Package-provided commands and installation hooks are not current extension interfaces.

## Relationship to Erlang/OTP

The original vision included distributing OTP framework applications as optional
packages. That remains a possible packaging direction, but the independent
[Erlang/OTP distribution](/learn/re-imagining-erlang-otp) is assembled by its own
build and consumes the installed BEAM SDK. Package delivery is not a prerequisite
for that distribution.

Existing OTP package drafts describe whole applications. Their recipes and
overlaps with modern BEAM module providers remain unresolved; they are not
currently usable OTP package compositions. Keeping this distinction allows the
package format to evolve without making it a contract for the VM or OTP assembly.

The package-tool sources own the detailed format and command specification.
For the available workflow and the status of the proposed registry, continue to
[the package manager](/learn/package-manager).
