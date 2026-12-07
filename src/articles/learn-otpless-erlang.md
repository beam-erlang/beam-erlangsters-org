# Learn BEAM/Erlang

BEAM/Erlang is an experimental modern distribution of the BEAM virtual machine and the Erlang language. It provides the `beam` command, a compiler and interactive shell, modern libraries and services, and a public C SDK for embedding the runtime in another application.

A separate Erlang/OTP distribution is being assembled on the same VM. It owns the OTP applications, startup, native services and familiar commands, and consumes an installed BEAM/Erlang SDK. The ownership separation is implemented; full compatibility with the initial OTP 29.0 target remains unfinished.

These articles explain the design and introduce the workflows. They assume some familiarity with Erlang processes, message passing and pattern matching. Each topic distinguishes working capabilities from future directions and unresolved questions. See [About](/about) for the current project status and [Get started](/download) for build prerequisites and availability.

## Architecture

Start with [Beyond Erlang](/learn/beyond-erlang) for the distinction between the language, VM and application framework. [The OTP framework](/learn/bundled-otp) explains why the framework remains valuable, while [Re-imagining Erlang/OTP](/learn/re-imagining-erlang-otp) describes the implemented relationship between the two distributions.

## CLI and projects

[Developer CLI and tools](/learn/new-cli-utility) introduces the modern `beam` command. [The interactive shell](/learn/repl-shell) covers exploratory work, and [Building and packaging](/learn/beamify) connects source code with project artifacts. Package workflows are experimental and continue to evolve.

## Embedding and deployment

[Embedding the BEAM](/learn/embedding-beam) explains how a native application can host the VM. [Extending the BEAM with C](/learn/extending-c-api) covers the different task of adding native functions or drivers. [Standalone VMs and deployment](/learn/standalone-vms) discusses self-contained deployment and future operational workflows.

## Packages

[The BEAM package format](/learn/beam-format) and [Package management](/learn/package-manager) describe the local package experiments and their broader goals. A hosted registry remains a future direction. Building the independent OTP distribution does not depend on delivering its applications as packages.

## Building and verification

[The CMake build](/learn/new-cmake-build-system) introduces the source build and installed SDK. [Workflow and verification](/learn/workflow-cicd) explains how installed consumers, relocation and compatibility checks inform development. Current Linux interpreter and JIT results do not establish support for every platform discussed on this site.

## Applications

[Graphical applications](/learn/graphical-applications) and [Android and iOS](/learn/android-and-ios-support) retain the longer-term vision: Erlang's concurrency model inside a wider range of applications. Native UI integration, platform constraints and deployment questions remain work to investigate.

## Technical reference

The BEAM/Erlang development checkout owns its current build, SDK and command
documentation. The Erlang/OTP development checkout owns its application assembly
and compatibility evidence. Use those records for exact prerequisites and tested
behavior; these articles provide the public orientation and the reasoning behind
the design. [Getting started](/download) explains current source-access requirements.
