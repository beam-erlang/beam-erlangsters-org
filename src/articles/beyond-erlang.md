# Beyond Erlang

The name “Erlang” can refer to several related things: a programming language, a runtime, or the entire Erlang/OTP distribution. BEAM/Erlang makes those boundaries more explicit so the runtime can serve different kinds of applications.

## Three related concepts

- **The Erlang language** provides syntax, pattern matching, processes and message passing.
- **The BEAM virtual machine and runtime** execute code, schedule processes, manage memory and provide the mechanisms through which Erlang code interacts with native facilities.
- **The OTP framework and applications** provide reusable patterns and services, including supervision, generic servers, application lifecycle and release handling.

They work well together. Shipping them together has also made it easy to assume that every use of the VM requires the same application framework and startup environment.

## Two distributions, one VM

The implemented architecture separates product ownership around one shared VM:

| Product | What it provides |
| --- | --- |
| **BEAM/Erlang** | `libbeam`, the public embedding and native SDK, modern components, compiler, shell and `beam` commands. |
| **Erlang/OTP distribution** | OTP applications, startup, native services, commands and installation, built against an explicitly selected installed BEAM/Erlang SDK. |

The VM supplies generic execution and lifecycle mechanisms. Each distribution supplies its own startup policy and services. A native host can also select a runtime composition through the public SDK; it does not have to launch a command-line distribution to embed the VM.

This work builds on upstream Erlang/OTP. The aim is to reorganize and develop that foundation, preserving its strengths while making the boundaries useful to developers. It is not a newly invented Erlang language or an unrelated VM implementation.

## Why these boundaries matter

A server using supervision and release management, a command-line utility, and a native application hosting Erlang have different requirements. Explicit composition lets a host select the code and facilities it needs and makes their ownership and lifetime visible. It provides a foundation for focused deployments, native integration and new library designs.

The wider BEAM ecosystem also shows why it is useful to distinguish the runtime from any one language or framework. Supporting additional language toolchains and packaging expectations still requires integration and verification; sharing the VM does not automatically make every existing project work unchanged.

Modern BEAM/Erlang interfaces and workflows can evolve independently. They do not promise compatibility with every historical OTP packaging or library assumption. The independent OTP distribution has a separate, explicit compatibility objective, initially OTP 29.0. [Re-imagining Erlang/OTP](/learn/re-imagining-erlang-otp) explains that boundary and its current status.

## A foundation for further experiments

Smaller self-contained deployments, alternative application frameworks, and desktop or mobile applications remain useful directions. Making framework code available through packages is one possible route to more selective applications; it is not how the current independent OTP distribution is assembled.

The shared VM and public SDK give those ideas a concrete starting point. They do not establish mobile support, a finished registry or complete OTP compatibility. Continue with [the OTP framework](/learn/bundled-otp), [embedding](/learn/embedding-beam), or [the application vision](/learn/graphical-applications).
