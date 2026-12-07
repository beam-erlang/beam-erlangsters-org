# Modern CMake Build System

BEAM/Erlang uses CMake to build the shared VM, modern components, command-line
tools and installed SDK. The independent Erlang/OTP distribution has its own
build over that installed SDK. This separation is now implemented: OTP owns
its applications, startup, native services and commands while both products
use the same `libbeam` VM.

## Why CMake

The goals are predictable configuration, ordinary out-of-source builds and
clear targets that native applications can consume. Exported CMake targets make
embedding and native-extension builds work through public headers and libraries,
without including private VM source directories or reaching into a sibling build.

CMake also gives the project a familiar foundation for toolchain selection and
CI automation. Broader cross-compilation remains a goal that needs target-specific
implementation and verification; selecting CMake does not establish mobile or
desktop platform support by itself.

## Building today

The supported BEAM/Erlang targets are 64-bit Linux on x86_64 and aarch64. The
`linux-emu` and `linux-jit` presets select the interpreter and JIT configurations.
The build requires CMake 3.25 or newer, Ninja, C/C++ compilers and Perl, with
additional dependencies for the full tests. Follow the README in the current
BEAM/Erlang development checkout for the complete prerequisites; the
[getting-started guide](/download) explains source availability.

Full distribution builds also require a selected local `beam-erlang-package`
checkout. Those companion sources are currently local-only and are not fetched
automatically. This is a real onboarding constraint; [getting started](/download)
explains the current availability.

Once those prerequisites are present, the interpreter workflow is:

```sh
cmake --preset linux-emu
cmake --build --preset linux-emu
ctest --preset linux-emu
cmake --install build/linux-emu
```

The JIT flavor uses `linux-jit` and a separate build and install tree. Current
acceptance exercises both Linux flavors; the older proposed macOS, Windows,
Android, iOS and broader Linux matrix remains a
[verification goal](/learn/workflow-cicd), not a list of available releases.

## Independent compiler bootstraps

Each product owns a source-attested compiler bootstrap. Normal builds verify
checked-in seed inputs and reproduce deterministic bytecode before using the
source-built compiler tooling. An existing system Erlang is not a compiler or
execution fallback.

OTP's build uses its own bootstrap over the selected installed runtime SDK.
It does not borrow BEAM's private compiler or depend on a sibling source/build
tree. Installed SDK metadata and artifact hashes help establish exactly which
runtime is being consumed. This is a reproducibility boundary, not a claim that
every application is already compatible with OTP 29.0.

## Packages and native applications

The installed SDK exposes runtime, CLI, NIF and driver targets for explicit
consumer needs. Runtime-only discovery does not require compiler tools.
[Embedding clients](/learn/embedding-beam) use this public boundary, and
[deployment helpers](/learn/standalone-vms) package selected runtime assets.

Experimental native packages own their CMake recipes and build against the
selected installed SDK. They currently support host Linux builds and reject
cross-compilation. Extending that workflow to portable native packages and
platform installers remains useful work, separate from making the VM or OTP
distribution depend on a particular package format.
