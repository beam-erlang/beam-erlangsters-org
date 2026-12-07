# The BEAM Package Manager

The experimental package tool provides a local build, install and execution
workflow for BEAM/Erlang. Package policy is implemented separately from the VM;
the distribution bundles a selected build and exposes it through `beam` and
the `beam-pkg` alias. Earlier sketches called this tool “Spark”; that name does
not describe a current command.

## The working local workflow

With a matching installed distribution on `PATH` and a project containing a
supported `beam.toml` manifest:

```sh
beam build .
beam-pkg install .
beam run --project . -- hello
```

Build compiles explicit local sources, consumes selected archive dependencies
and writes archives and a lock. Install verifies that locked selection and creates
an immutable project-local environment. Run executes the installed root's `main/1`, passing
`hello` as a program argument. These are separate operations: launching never
silently builds, installs or fetches missing sources.

Library projects without an entry point can use `beam shell --project .`.
Source-only development tasks use `beam task`; their behavior is described in
[building and packaging](/learn/beamify). For a single Erlang source file, use
`beam run file.erl` without creating a package project.

The selected runtime and installed project supply the execution environment.
Project execution includes standard I/O and declared native bindings, but does
not implicitly provide OTP applications, filesystem or network services. The
plain source runner and shell have their own service selections.

## Familiar packaging, explicit boundaries

The aim is to make Erlang libraries and tools approachable to developers familiar
with manifest-based ecosystems: declare what a project needs, build a known
dependency closure, and run the installed selection. Native libraries are part
of that model, with explicit recipes and SDK compatibility checks.

This is a new format, not a drop-in replacement for existing Rebar projects or
OTP releases. Existing application metadata can inform migration, but does not
automatically become a package recipe. The [format article](/learn/beam-format)
explains the current boundaries and the role of exact versions and archive hashes.

## Registry and ecosystem direction

A public registry at `packages.beam.erlangsters.org` remains an intended home
for discoverable ecosystem packages. The hosted registry is parked, and network
resolution, publication and automated registry delivery are not implemented
workflows. The package-tool repository itself is currently local-only, which
also limits public build onboarding; see [getting started](/download).

Optional framework packages, package-provided tools, broader platform support
and familiar publishing workflows remain useful goals. They need explicit
decisions about compatibility, dependency resolution and distribution. Even
dependency-tree display is currently a stub; it should not be mistaken for a
finished registry client.

User-wide installation of command-line tools is another retained goal, separate
from project-local dependencies. Its version selection, executable discovery,
PATH integration and interaction with project locks remain open decisions;
there is no global-install command to demonstrate yet.

The independent Erlang/OTP distribution already has its own assembly path over
the shared VM. It does not acquire OTP through this package manager. Future
OTP package recipes can develop alongside it without blocking compatibility work.
