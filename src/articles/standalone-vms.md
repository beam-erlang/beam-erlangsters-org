# Standalone VMs and Deployment

BEAM/Erlang is intended to support development tools and applications that ship
with a deliberately selected runtime. Explicit composition now gives that idea
a working foundation: a native host can select code and services through the
installed SDK and deploy their required runtime assets beside its executable.

## What works today

The CMake SDK provides deployment helpers for bare, base, component-based and
modern returning hosts. The application declares its required assets, installs
them into a bundle, and locates them relative to that bundle. Installed acceptance
checks relocation with the original SDK hidden, so a successful example does not
depend on an accidental development-prefix fallback.

Packaging assets does not initialize services. The host still selects its
composition and owns initialization, execution and cleanup through the
[embedding API](/learn/embedding-beam). Known runtime libraries, selected
components and required helpers can be deployed this way; arbitrary application
resources and operating-system dependencies remain the application's responsibility.

The experimental package workflow offers another building block: an installed
project contains its selected compiled dependency closure, and execution needs
neither the compiler nor the package build tools. It still needs the chosen
runtime. A package archive by itself is not a complete standalone executable or
an operating-system installer.

## The deployment vision

Explicit dependencies should make it easier to create release trees, executable
wrappers and platform installers containing the runtime and the code an
application actually uses. A wrapper may locate a bundled runtime or embed the
public SDK; neither approach requires promising a single static binary.

Container images are another possible delivery format, including Docker-based
workflows. Published images, their base-system dependencies and update policy
remain future distribution work rather than an available download on this site.

Desktop installers, appliances and mobile application logic remain motivating
uses. Smaller selected compositions are useful in constrained environments, but
their size and resource costs must be measured for the actual workload.
[Mobile support](/learn/android-and-ios-support) and broader cross-compilation
remain future work. Native package recipes currently reject cross-compilation.

The independent Erlang/OTP product follows its own deployment model: its
installation includes the selected shared VM and OTP-owned applications and
assets. It can run independently of the original build SDK; it does not rely on
turning OTP into individual BEAM packages.

## Long-running applications and tools

Earlier command sketches envisioned starting a detached VM, recording its
identity, attaching an interactive shell and requesting a clean stop. That
operational workflow is still a useful goal; daemon, attach and stop convenience
commands remain unimplemented.

Designing it requires decisions about process supervision, control-channel
authentication, terminal ownership, shutdown and recovery after a lost client.
Embedding lifecycle support supplies part of the foundation, not a ready-made
remote administration protocol. The current SDK supports sequential fresh VM
lifetimes with one VM at a time; it does not promise concurrent embedded VMs.

See [building and packaging](/learn/beamify) for the current project workflow
and [verification](/learn/workflow-cicd) for how deployed behavior is checked.
