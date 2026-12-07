# Native extensions

Native extensions let Erlang call code written against a C interface. They can
wrap a platform SDK, reuse an existing library or implement a carefully chosen
operation close to native buffers and hardware. This is different from
[embedding](/learn/embedding-beam), where a native application owns the VM and
calls Erlang through `beam.h`.

## The current SDK boundary

The installed SDK provides public NIF and driver headers through the CMake
targets `BEAM::NIF` and `BEAM::Driver`. Extension builds use these targets rather
than private headers from a sibling VM checkout. For an explicitly composed
NIF, the helper adds the required matching-SDK descriptor:

```cmake
find_package(BEAM CONFIG REQUIRED)
add_library(example_nif MODULE example_nif.c)
beam_target_nif(example_nif)
```

This builds an artifact; it does not load or activate it. A modern host selects
the Erlang module and its NIF binding in its composition, then activates the
selected facilities. A native library lying beside an application does not
become an implicit dependency.

The independent Erlang/OTP distribution owns its ordinary extension-loading
policy, drivers and application resources through public runtime admission.
Those process-lifetime facilities and a returning embedded host have different
lifetime requirements. The public headers do not make every loading mechanism
available in every execution mode.

The APIs and composition descriptors remain experimental, with matching builds
required. A descriptor is not a stable third-party provider ABI or a promise of
hot rebinding. Native code also shares the host process: resource ownership,
cleanup and scheduler behavior matter as much as its function signature.

## Choosing the native boundary

Useful candidates include graphics and window-system bindings, cryptography or
hardware acceleration, database integrations and protocols that need careful
buffer management. A package can expose an Erlang API while keeping its native
implementation behind that boundary.

A normal NIF runs on a VM scheduler thread. Native code is not automatically
outside scheduling constraints: long or blocking work needs a suitable dirty
scheduler, asynchronous design or external process. UI and graphics APIs may
also require a particular thread, which needs explicit coordination rather
than arbitrary calls from Erlang processes.

## Packages and future portability

The experimental package tooling can build and select local native artifacts
alongside Erlang modules. That is a useful foundation for reproducible native
dependencies, but an artifact recipe does not establish support for every
operating system or architecture.

The longer-term goal remains to make platform-specific implementations ordinary
dependencies: users select a package, and maintained recipes account for its
native libraries, build tools and deployment assets. Broader cross-compilation,
artifact distribution and convenient graphics bindings still require platform
work and verification. Hosted registry distribution is not available today.

See [package format](/learn/beam-format),
[graphical applications](/learn/graphical-applications) and the
[SDK overview](/learn/embedding-beam).
