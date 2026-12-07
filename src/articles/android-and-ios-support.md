# Android and iOS: a direction to explore

Using Erlang-family logic in a mobile application remains part of the vision.
BEAM/Erlang has not yet established a supported Android or iOS product. The
current Linux SDK and runtime acceptance do not certify mobile builds,
deployment or store distribution.

## A useful role inside an application

Native Kotlin or Swift interfaces can remain responsible for the platform UI
while Erlang manages application state, orchestration, networking or business
logic. Background work is another potential use, within the operating system's
lifecycle and scheduling rules. A graphics-intensive game presents a different
set of constraints from a companion tool or a service-oriented application.

Other managed runtimes show several possible integration patterns: a native
host, a runtime owning more of the application, or a bridge between the two.
The useful question for BEAM/Erlang is which workloads justify the runtime's
memory, startup and power costs, and whether the resulting application is
practical to build and maintain.

Elixir and Gleam are also interesting parts of this broader Erlang-family
vision. Their compilers, libraries and runtime assumptions would need their
own integration work; the modern Erlang distribution does not automatically
validate those stacks.

## What the current foundation contributes

The public embedding SDK offers a concrete boundary between a native host and
Erlang code. Explicit composition makes the required code and services visible,
and independent build machinery gives platform work a defined place to live.
Local native-package recipes are a starting point for architecture-specific
libraries and bindings.

Those decisions help frame the mobile work. They do not remove it. Upstream
cross-compilation recipes can inform an investigation, but a recipe or a
successful compile alone does not prove an application runs correctly on a
device. Earlier aspirations for broad mobile CI coverage remain future work.

## Questions a device prototype must answer

- **Build and packaging:** select a toolchain and architecture, account for
  native libraries, and produce the platform's application bundle with its
  resources, signing and installation requirements.
- **Execution:** determine which interpreter or JIT configurations the target
  permits, including restrictions on executable memory and delivered code.
  Keep platform and store requirements explicit rather than assuming a desktop
  deployment model.
- **Lifecycle:** handle suspension, resume, shutdown and limits on background
  execution. An Erlang process cannot override operating-system policy.
- **UI integration:** keep UI work on the required thread and exchange events
  without blocking the native event loop. The current C API's owner-thread
  rules need a concrete integration design.
- **Resources:** measure memory, startup time, battery use and network behavior
  on real devices. A minimal code inventory is useful, but is not a resource
  budget by itself.

OpenGL ES and native windowing bindings remain possible building blocks for
custom rendering. They are separate integration work from hosting concurrent
logic behind a native UI, and require their own context, thread and resource
ownership design.

The goal is still to make a selected runtime, its dependencies and native
assets reproducible enough to ship as part of a mobile application. A small
native-UI prototype with a bounded Erlang workload would be a useful first
proof. See [embedding](/learn/embedding-beam),
[graphical applications](/learn/graphical-applications) and
[packages](/learn/beam-format) for the related building blocks and ambitions.
