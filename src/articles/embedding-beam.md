# Embedding the BEAM

Embedding runs Erlang inside a larger native application. BEAM/Erlang now
provides `libbeam.so`, the public `beam.h` interface and an installed CMake SDK
for that purpose. A host can start a VM, call Erlang functions, receive results
and terminate the VM while the host continues running.

The SDK is experimental. The current installed acceptance covers Linux
interpreter and JIT configurations; use matching headers, libraries and native
components. There is no source or binary compatibility promise yet.

## What a host controls

The host chooses the Erlang code and runtime composition. A bare VM contains a
small embedded core; ordinary modern base modules live in a separately selected
base component. Neither initialization nor loading a module silently starts
OTP applications, a compiler or an automatic code loader.

File, network, compression and other services are explicit choices. Native
extensions are selected through composition and activated deliberately.
Preparation, worker startup and activation have separate lifecycle steps, so
the host can validate what it is about to run and own its cleanup.

The independent Erlang/OTP distribution uses the same public SDK boundary to
supply its own startup, applications and native facilities. Embedding does not
require installing a framework through a package registry.

## Start with a complete example

In a BEAM/Erlang development checkout, the maintained example at
`tests/installed/sdk/consumer/first-call/` contains a C host, an Erlang module
returning `42`, and a CMake recipe. It
compiles the module with the installed compiler and embeds the bytecode in the
host executable. No compiler is needed when that executable runs.

You need access to the current source checkout and a matching installed SDK
with its compiler to build this example. See [getting started](/download) for
source availability; a public example or SDK download is not linked here yet.

A host links the public runtime target:

```cmake
find_package(BEAM CONFIG REQUIRED)
add_executable(my_host main.c)
target_link_libraries(my_host PRIVATE BEAM::Runtime)
```

Configure it with `-DCMAKE_PREFIX_PATH=/path/to/installed/sdk`. Consumers that
need the compiler during their build can explicitly require the SDK's `CLI`
component. Runtime-only discovery does not require command-line tooling.

The example initializes the system and a VM, loads copied bytecode, starts the
VM and calls an export with `beam_vm_call`. Arguments and returned values cross
the boundary as copied External Term Format (ETF) data, rather than borrowed VM
heap pointers. C operation status and Erlang outcome are separate: an outcome
may be a return, an exception, a halt or host-selected terminal completion
(`BEAM_COMPLETE`). The host releases result storage and terminates the VM and
system through checked cleanup paths.

## Lifetimes and host integration

Initialize the system on the main thread and serialize VM operations on that
owner thread. One VM may exist at a time. After terminating it, the same system
can create a fresh VM with different code and composition. Concurrent VMs and
cross-thread VM calls are unsupported.

The optional host-request bridge lets Erlang ask the host to perform work.
Callbacks execute serially on the owner thread during an active call, or
during process-owned execution, and must not reenter VM operations. Embedding
in an existing event loop therefore needs an explicit integration design;
the API is not an asynchronous UI callback framework.

## Where we want to use it

Useful targets include adding concurrent business logic to an existing
application, building appliances and developer tools, or hosting actor-style
scripting inside a game engine. A small, selected runtime can also support
plugins or components in a larger native product.

C++ hosts can use the C interface. Rust, Zig and other languages with a C
foreign-function interface are also interesting host environments, but this
SDK does not provide maintained bindings for all of them. Language-specific
wrappers, richer term codecs and integration with native event loops remain
development directions.

See [native extensions](/learn/extending-c-api) for Erlang calling native code
and [deployment](/learn/standalone-vms) for bundling a host. The installed
`beam.h` header, maintained at `src/beam.h` in the development checkout,
defines the exact interface.
