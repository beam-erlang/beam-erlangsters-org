# Building and Packaging Applications

The earlier “Beamify” idea was about taking Erlang source, dependencies and
configuration and producing something people could run or install. That goal
remains, but the working commands are now `beam` and `beam-pkg`; there is no
separate `beamify` tool.

## From source to an installed project

For a small program, `beam run file.erl -- arguments` compiles and runs source
directly. `beam compile` produces bytecode when a build needs persistent outputs.
The [CLI article](/learn/new-cli-utility) describes those workflows.

For a project with a supported `beam.toml` manifest and explicit local dependencies:

```sh
beam build .
beam-pkg install .
beam run --project . -- arguments
beam shell --project .
```

Build creates compiled archives and `beam.lock`; install verifies and selects
their dependency closure under the project-local `.beam/` directory. Run needs
an entry module exporting `main/1`, while project shell also supports ordinary
library roots. Neither command rebuilds or installs implicitly.

The [package format](/learn/beam-format) is experimental. Its current local
workflow does not fetch dependencies from a registry or make existing OTP
applications automatically usable as modern packages.

## Development tasks and tool extensibility

A source manifest can contain tasks such as:

```toml
[scripts]
shell = ["beam", "shell", "--project", "."]
demo = ["beam", "run", "--project", ".", "--"]
```

`beam task` lists them, and `beam task demo -- hello` appends `hello` as a literal
argument. Tasks invoke explicit argument arrays without an implicit shell. The
tool VM and its system terminate before native execution hands control to the
chosen command.

Tasks belong to the source checkout: they are excluded from archives, locks and
installed environments. There are no automatic install hooks or dependency
scripts. A developer can explicitly invoke build tools or packaging scripts,
but that does not turn those scripts into a portable package contract.

Package-provided tools and a richer extensible command experience remain useful
directions. They need decisions about command discovery, dependencies and runtime
requirements; the current package-tool hosting interface is not a general plugin API.

## Native code and delivery goals

Native packages use an explicit CMake recipe and matching installed SDK, with
declared native bindings. Current recipes build for the host Linux interpreter
or JIT selection and reject cross-compilation. Graphics and windowing libraries
remain motivating workloads: a uniform Erlang API could wrap platform-specific
native implementations. Portable graphics packages and installers are future work.

The longer-term goal still includes release trees, executable wrappers, platform
installers and reliably published packages. Some deployment foundations already
work for SDK consumers; see [standalone deployment](/learn/standalone-vms).
Registry publication and cross-platform packaging need further work.

The new format deliberately has its own conventions. Existing Rebar metadata
and OTP application resources can inform migration, but compatibility cannot be
assumed. The aim is a familiar, scriptable workflow for building and sharing
BEAM software, with its current limits visible as the design develops.
