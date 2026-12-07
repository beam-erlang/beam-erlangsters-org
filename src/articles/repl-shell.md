# The Erlang shell

`beam shell`, or simply `beam`, opens BEAM/Erlang's interactive shell. It is
part of the modern distribution, with its own explicit code and service
selection. The independent Erlang/OTP distribution provides its `erl` shell
for the OTP environment.

## Interactive work today

The modern shell supports numbered prompts, multiline expressions, persistent
bindings, local functions, records and types. It also provides command history,
Unicode editing and asynchronous output. An evaluation error reports the
failure and leaves the session usable.

```erlang
1> Numbers = [1, 2, 3].
[1,2,3]
2> [N * N || N <- Numbers].
[1,4,9]
3> q().
```

Use the Up and Down keys to recall input. `h().` shows expression history,
`e(N).` repeats an expression and `v(N).` retrieves a saved result. History and
results are local to the running VM. `q().` ends the session; piped input also
finishes cleanly at EOF.

The shell deliberately has a smaller convenience layer than OTP's shell.
Helpers such as `c/1`, `rr/1`, `cd/1` and `ls/0` are not implemented. Compile
sources with `beam compile` and select or load their code explicitly. An
undefined function call does not trigger dependency discovery or an automatic
module download. This is an execution model, not a sandbox for untrusted code.

## Open an installed project

After explicitly building and installing a project, start a shell with its
selected packages:

```sh
beam build .
beam-pkg install .
beam shell --project .
```

This supports library projects as well as projects with `main/1`. The shell
uses the installed package selection and activates its selected native
extensions before interaction begins. It does not build or install on launch.

The project shell has interactive I/O, but adds no implicit filesystem, socket,
compression or external-program services. It is not the same service recipe
as the ordinary `beam shell`. Packages must fit the selected environment;
opening a project does not turn it into an OTP application environment.

## Further exploration

We still want quick experiments with individual packages and a lightweight way
to move from an exploratory session to a reproducible project. Temporary
dependency selections, project discovery and richer interactive helpers remain
possible improvements. Their acquisition and persistence rules need to be
decided explicitly; they are not additional shell flags available today.

See [developer tools](/learn/new-cli-utility) for the command overview and
[packages](/learn/package-manager) for the experimental project model.
