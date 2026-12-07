# Re-imagining Erlang/OTP

BEAM/Erlang began with the goal of making the Erlang runtime easier to use independently of the traditional distribution. That goal has become a concrete architecture: one shared VM, a modern BEAM/Erlang distribution, and an independent Erlang/OTP distribution built through a public SDK.

The VM and distribution ownership migration is complete. Reproducing the full initial OTP 29.0 compatibility target remains work in progress.

## The implemented split

**BEAM/Erlang** owns `libbeam`, the public embedding and native SDK, modern runtime components, compiler, shell and `beam` commands. The VM owns generic execution, native admission and lifecycle mechanisms. Runtime services and distribution startup policy are supplied explicitly.

**The Erlang/OTP distribution** owns the OTP applications, startup code, native services and drivers, helpers, commands, resources, build machinery and installation. It selects an installed BEAM/Erlang SDK and uses its public headers and CMake targets. `libbeam` is its sole VM.

This boundary is exercised as an installed dependency. OTP does not build by reaching into a sibling VM source or build tree. Its resulting installation carries the required runtime assets and can run without the original SDK prefix. System and third-party dependencies still need to be supplied.

The modern `beam` command serves BEAM/Erlang workflows. The OTP product supplies its familiar `erl`, `erlc`, `escript` and other commands. They are independently assembled products sharing a VM, rather than modes selected inside one command.

## A reproducible starting point

The initial compatibility target is the official Erlang/OTP 29.0 source baseline. Each product records its upstream origin so later changes can be understood against a defined input. A known starting point makes compatibility work and upstream maintenance reviewable.

Both products now have their own compiler bootstrap hosts. Their builds check recorded seed artifacts against retained sources and reproduce the expected outputs using `libbeam`; an external Erlang installation is not a compiler or execution fallback. This gives the two source builds an independent foundation without requiring full compiler self-hosting as the first milestone.

CMake provides the current build and SDK discovery workflow. Linux interpreter and JIT configurations have recorded installed, relocated and isolated acceptance. [Building](/learn/new-cmake-build-system) and [verification](/learn/workflow-cicd) explain the practical workflow and its limits.

## What the separation enables

The public SDK is useful beyond the two distributions: a native application can embed the VM and choose its own runtime composition. Product policy can evolve without being hardwired into the shared runtime. Modern libraries and commands can explore new interfaces while the OTP distribution pursues a defined compatibility target.

Shared VM changes still have to account for OTP behavior. Upstream changes, including correctness and security fixes, need deliberate review for both products. A common source baseline does not imply automatic synchronization or an “always compatible” promise.

Focused deployments, independently evolving frameworks, package delivery and broader platform support remain part of the vision. The installed SDK and explicit ownership make those directions easier to investigate. They do not make every future integration complete, and the OTP distribution no longer depends on the earlier proposal to deliver the framework entirely through packages.

## Compatibility is a separate milestone

A working shell, an assembled application or a passing selected suite cannot establish complete OTP compatibility. The objective also includes standard tooling, application and native-extension behavior, distributed interoperability, installation resources, restart and release creation, upgrades and downgrades.

Application expansion is currently paused. ET product validation remains unfinished, Observer and Reltool are not yet assembled, and wx-dependent GUI acceptance remains deferred. Known failures and skipped coverage remain visible in the owning records. Ownership completion must not be read as completion of these requirements.

The current BEAM/Erlang development checkout documents the runtime and SDK.
The Erlang/OTP development checkout documents its build and compatibility
evidence; it is an active product repository, not merely an upstream tracker.
Public source availability is described in [getting started](/download).
[About](/about) gives a shorter project overview.
