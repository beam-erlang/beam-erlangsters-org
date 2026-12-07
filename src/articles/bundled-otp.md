# The OTP framework

Erlang processes and message passing provide a powerful way to organize concurrent programs. Reliable applications also need answers to recurring questions: who supervises a failed worker, how does a service start and stop, how is configuration managed, and how is a running system upgraded?

OTP turns those questions into reusable conventions and implementations. Behaviors such as `gen_server`, supervisors, the application lifecycle and release handling remain central to many Erlang systems. Separating the framework from the VM's ownership does not diminish that work.

## Why bundling makes sense

Erlang's telecom background helps explain the emphasis on long-lived, reliable systems. Shipping the language, runtime and framework together gives developers a coherent environment with established patterns for fault tolerance, distribution, configuration, logging and releases. Teams can reuse those patterns instead of rebuilding them for each project.

That remains a useful product. The independent Erlang/OTP distribution aims to reproduce the familiar OTP environment on the shared BEAM/Erlang VM, including its commands, application behavior, resources and release workflows. Achieving the full compatibility target is still ongoing work.

## Why make the boundary explicit?

The same runtime can be useful inside applications with different shapes: a server, an embedded device, a desktop tool, client-side logic or a game service. A native host may already control startup and shutdown. A small utility may not need the framework services used by a large server.

A separate VM and public SDK let these applications make explicit choices about their code and runtime facilities. The goals include:

- Focused deployments whose dependencies can be understood and selected.
- Native hosts that retain control of their application's lifecycle.
- Room to experiment with libraries and application frameworks independently.
- A more practical foundation for [desktop](/learn/graphical-applications), [mobile](/learn/android-and-ios-support) and other constrained environments.

Selecting fewer facilities may reduce the code and resources a deployment exposes. It is a design motivation, not a measured size or security guarantee; each composition still needs appropriate validation.

## What exists now

BEAM/Erlang provides a modern runtime distribution and embedding SDK. The separate Erlang/OTP product owns its applications, startup, native services and commands. It builds through the installed SDK and uses `libbeam` as its sole VM. Its installation includes the required runtime assets, so running it does not depend on retaining the build SDK.

This ownership migration is complete. Full OTP 29.0 compatibility is not: application assembly and validation have remaining gaps, and wx-dependent GUI acceptance is deferred. See [About](/about) for the public status overview.

## What remains open

Earlier versions of this vision described the entire OTP framework as individually installable packages. Selective framework delivery is still an interesting idea, but it is not the current distribution mechanism. Package tooling is experimental, the hosted registry is parked, and OTP assembly does not depend on either being finished.

Future package experiments can explore framework choices and smaller application compositions. They must account for application dependencies, initialization, resources and native services; selecting a few modules does not automatically produce a working framework. The full independent OTP distribution continues to have its own compatibility goal.

Read [Package management](/learn/package-manager) for those experiments, or [Re-imagining Erlang/OTP](/learn/re-imagining-erlang-otp) for the architecture that now supports both products.
