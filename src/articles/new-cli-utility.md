# Developer CLI and tools

BEAM/Erlang provides `beam` for interactive Erlang, source execution and
compilation. The command is modern-only: the independent Erlang/OTP distribution
owns `erl`, `erlc`, `escript` and its other tools. The two products share a VM,
but choose their own startup and library environments.

## Available today

With an installed BEAM/Erlang `bin` directory on `PATH`:

```sh
beam help
beam shell
beam run hello_world.erl -- one two
beam compile -o build/ebin -- hello_world.erl
```

`beam run` compiles the source in memory and calls its exported `main/1`, passing
the arguments after `--` as strings. Compilation finishes in its own VM before
the program starts in a fresh VM. Returning from `main/1` ends execution and
cleans up the program's VM; background Erlang processes do not keep the command
alive. `beam compile` writes bytecode without running the entry function.

Source execution and the ordinary shell select modern I/O, code, file, socket,
compression and external-program services. They do not start OTP applications
or supply the full OTP library environment. Use the separate OTP product for
OTP workflows; changing a runtime flag on `beam` is not how that product starts.

## Projects and package policy

The experimental project workflow makes each step explicit:

```sh
beam build .
beam-pkg install .
beam run --project . -- one two
beam shell --project .
```

A project has a `beam.toml` manifest. Build and installation select its package
artifacts; launch uses the installed selection without rebuilding, reinstalling
or fetching missing dependencies. A project shell can also open a library
project without an application entry function.

`beam-pkg` is the package-tool entry point shipped alongside `beam`. Package
format, dependency selection and build policy belong to the package tooling,
outside the VM. The command exposes that policy without making a package format
part of the runtime contract. See [Packages](/learn/package-manager) for the
current workflow and its limits.

Projects can declare development tasks as literal argument arrays. `beam task`
lists them; `beam task NAME -- arguments` runs one. The tool runtime shuts down
before handing control to the native command. A shell is not inserted
implicitly, and dependency packages do not automatically run scripts.

## The developer experience we want

The goal remains a coherent set of everyday tools: explore an idea, declare
dependencies, build it, run it and prepare it for delivery. Project generators,
convenient package exploration and package-provided development or bundling
commands are still useful directions. They need designs for discovery, trust
and reproducible selection; the existing root-project task mechanism does not
settle all of those questions.

Read [the shell guide](/learn/repl-shell),
[source execution](/learn/beamify) and [getting started](/download) for the
practical starting points. The current development checkout's README and
`tests/fixtures/hello_world.erl` provide maintained usage examples.
