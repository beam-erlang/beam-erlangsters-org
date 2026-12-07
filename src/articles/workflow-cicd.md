# Workflow, CI/CD, and Verification

The project checks what an installed product lets a consumer do: compile and
run Erlang, use the shell, build native extensions, embed the VM and move a
deployment away from its original SDK. Building successfully is only one part
of that contract.

## Current verification

The maintained Linux presets select the interpreter and JIT flavors. Their
acceptance covers fresh installations, relocated SDKs and bundles, explicit
runtime composition, missing assets, error recovery and resource cleanup.
The distribution test guide, `tests/README.md` in the current BEAM/Erlang
development checkout, records the suites and their limits; retained upstream test sources do not by
themselves establish that those suites have run.

The checked-in GitHub Actions workflow declares Ubuntu builds for both flavors.
Hosted source acquisition for the currently local-only package-tool companion
is still unfinished, so the workflow definition is not evidence of a complete,
passing hosted pipeline. Local full builds likewise require those selected
sources rather than silently fetching or substituting another tool.

The independent Erlang/OTP product owns its application, startup, command and
native-service acceptance. It uses the installed public SDK, and its results
must remain distinct from modern BEAM acceptance. Ownership migration is
complete; compatibility with the initial OTP 29.0 target is still incomplete.
Failures, explicit skips, deferred cases and unexecuted suites must remain
visible rather than being counted as passes.

## Sources, artifacts and packages

Each product owns its compiler bootstrap inputs and verifies their source
identity and deterministic seed reproduction. Normal builds do not fall back
to an externally installed Erlang. Source revisions, SDK identities and selected
configuration make results meaningful; a passing run for one selection does
not certify every later change.

The package tool has separate command, local dependency-graph, native-build and
project-execution checks. Native package authors must validate the SDK and
platform they claim to support. Future registry publication should preserve
that provenance and make the selected package artifacts reproducible to
consumers, but a hosted publication pipeline is not implemented today.

## The wider platform goal

The original ambition remains broader than the present Linux verification:

- Linux x86_64 and aarch64, including investigation of glibc and musl deployment.
- macOS on arm64.
- Windows on x86_64 and arm64.
- Android and iOS cross-compilation, with suitable Linux, macOS or Windows build
  hosts where the target toolchains permit them.

These are platform and CI goals, not a matrix of verified releases. Each target
needs execution and deployment checks, native dependencies and lifecycle tests;
a successful cross-build alone would not establish runtime compatibility.
See the [CMake article](/learn/new-cmake-build-system) and
[mobile discussion](/learn/android-and-ios-support).

## Contributor workflow

Use the owning repository's documented build and test commands for the affected
product, including both supported Linux flavors. Focused checks are useful during
development, but do not replace the required full acceptance. Changes shared by
the VM also need assessment against OTP's compatibility target.

Upstream synchronization is a reviewed source change, with an explicit baseline
and product ownership decisions. It is not a promise that the modern distribution
always matches upstream or that fixes should be copied automatically. The public
site summarizes the direction; the repositories retain the detailed build and
compatibility evidence.
