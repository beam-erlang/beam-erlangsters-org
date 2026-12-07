# Graphical applications

Making ordinary desktop applications in Erlang-family languages remains an
important direction: tools, IDEs, configuration interfaces, dashboards and
data visualizers all have concurrent work to coordinate. A native user
interface with Erlang managing jobs and state is one promising design; a
higher-level Erlang GUI toolkit is another.

BEAM/Erlang now has an embedding SDK, explicit runtime composition and local
native-package workflows. These provide a foundation to investigate desktop
applications. They do not yet constitute a supported, portable GUI stack or
an end-to-end desktop installer workflow.

## Workloads and boundaries

Concurrency can help separate UI state, background work and external events.
It does not eliminate rendering costs. GPU-facing code needs appropriate
buffer layouts and careful control of copying and ownership. A form-based
tool and a graphics-intensive game impose very different demands, so we need
to measure the intended workload rather than declare the language universally
suitable or unsuitable.

For graphics-heavy applications, a native renderer can retain responsibility
for frame timing and bulk data while Erlang handles orchestration. For simpler
interfaces, the balance may be different. The embedding and native-extension
boundaries let us explore both arrangements.

## Thread affinity needs a design

Window systems and graphics contexts often require calls on a designated
thread. Erlang processes may run on different scheduler threads, so a NIF
cannot assume that successive calls happen on the same one.

A context-owning native thread with a queue of commands is a possible design;
another is a native UI host that exchanges work with Erlang. A single-scheduler
configuration may be useful in an experiment, but does not by itself establish
the platform's required UI-thread identity or event-loop integration. Those
contracts must be checked explicitly.

EGL, OpenGL, OpenGL ES and GLFW bindings remain useful ecosystem directions.
Low-level bindings can support higher-level widget, scene or rendering
libraries, but each layer must define its resource lifetime, thread affinity
and shutdown behavior. This site does not present them as a verified set of
installable BEAM packages.

## Shipping a desktop application

A user should eventually be able to launch a desktop tool without assembling
an Erlang development environment first. Current SDK deployment helpers can
bundle a selected runtime with a native host; that provides a starting point
for the application boundary.

The remaining desktop work includes native library discovery, icons and other
resources, platform app bundles, installers, signing and upgrades. Windows,
macOS and Linux need their own verification. The current Linux interpreter
and JIT acceptance is not evidence that the whole desktop workflow already
works across those platforms.

Package-provided bundling tools could make these steps reusable. Project tasks
already provide a place to invoke development commands, while automatic
discovery of commands from dependency packages remains a design question.
Selecting only needed runtime facilities also remains valuable; it does not
imply that the OTP distribution is already available as interchangeable GUI
library packages.

The next useful proofs would be small applications with a real event loop,
background work, native resource cleanup and a copied or relocated bundle.
They would reveal what a portable workflow actually requires. See
[embedding](/learn/embedding-beam), [deployment](/learn/standalone-vms) and
[mobile applications](/learn/android-and-ios-support) for related directions.
