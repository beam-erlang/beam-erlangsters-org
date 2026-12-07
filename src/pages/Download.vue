<template>
  <div class="container py-4">
    <div class="row justify-content-center">
      <div class="col-12 col-lg-9">
        <h1>Get started with BEAM/Erlang</h1>
        <p class="lead">An experimental modern Erlang runtime, compiler and embedding SDK.</p>
        <p class="alert alert-secondary" role="status">No qualified public preview is available yet. Development currently starts from source.</p>
        <p>
          The development build targets
          include Debian, Alpine, Windows MSVC/MSYS2, macOS Apple Silicon, Android and iOS.
          Concrete build routes are being qualified; their presence does not imply a public download or a passing platform port.
        </p>
        <p>
          Complete source builds select matching commits from
          <a href="https://github.com/beam-erlang/beam-erlang">BEAM/Erlang</a> and
          <a href="https://github.com/beam-erlang/beam-erlang-package">the package tool</a>.
          Sources are never downloaded by CMake. Public snapshots may lag current
          development; use the input record associated with the selected release.
        </p>
        <h2 class="h4 mt-4">Building the modern distribution</h2>
        <p>
          Start with a current BEAM/Erlang development checkout.
          Its README owns the build prerequisites and commands. The current build uses
          CMake 3.25 or newer, Ninja, C and C++ compilers, and Perl; acceptance checks
          require additional development libraries and host facilities.
          The build supplies and verifies its own Erlang compiler bootstrap.
        </p>
        <p>
          With the required sources available, use the <code>linux-emu</code> or
          <code>linux-jit</code> CMake preset. Each has its own build and installation
          directories. Select the installed <code>bin/beam</code> explicitly, or put
          that installation's <code>bin</code> directory on your <code>PATH</code>.
        </p>
        <pre class="bg-body-tertiary rounded p-3"><code>beam help
beam shell</code></pre>
        <p>
          The <router-link to="/learn/new-cli-utility">CLI guide</router-link> introduces
          source execution and compilation. The
          <router-link to="/learn/package-manager">package guide</router-link> explains
          the experimental local project workflow; the hosted registry is parked.
        </p>
        <h2 class="h4 mt-4">Building the Erlang/OTP distribution</h2>
        <p>
          The independent Erlang/OTP development checkout
          builds against a matching installed BEAM/Erlang SDK, selected with
          <code>BEAM_SDK_ROOT</code>. It has its own bootstrap, native dependencies,
          build instructions and installation containing <code>erl</code>,
          <code>erlc</code> and <code>escript</code>.
          Its installed runtime assets allow it to run independently of the original build SDK.
        </p>
        <p>
          Full OTP 29.0 compatibility remains incomplete. Read the repository's
          application and test records before choosing it for an OTP workload.
          <router-link to="/about">Current project status</router-link> summarizes the main gaps.
        </p>
        <h2 class="h4 mt-4">Embedding and future targets</h2>
        <p>
          Begin with the <router-link to="/learn/embedding-beam">embedding guide</router-link>
          and its maintained first-call example. The SDK is experimental and needs
          a matching build. For future targets, read about
          <router-link to="/learn/graphical-applications">graphical applications</router-link>,
          <router-link to="/learn/android-and-ios-support">Android and iOS</router-link>,
          and <router-link to="/learn/standalone-vms">deployment bundles</router-link>.
        </p>
        <p class="small text-body-secondary">
          The <a href="https://github.com/beam-erlang">public project organization</a>
          lists the published repositories. Public snapshots may lag the development
          work described here; use the matching source and SDK instructions for your checkout.
        </p>
      </div>
    </div>
  </div>
</template>
