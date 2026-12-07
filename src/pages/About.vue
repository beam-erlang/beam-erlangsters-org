<template>
  <div class="container py-4">
    <div class="row justify-content-center">
      <div class="col-12 col-lg-9">
        <h1>About BEAM/Erlang</h1>
        <p class="lead">An Erlangsters project exploring a modern home for the BEAM virtual machine and Erlang language.</p>
        <p>
          Erlang's lightweight processes, message passing and fault-handling model
          are useful far beyond a single deployment style. We want to make the VM
          easier to embed, give applications explicit control over their runtime
          composition, and provide modern tools for developing and shipping Erlang.
        </p>
        <p>
          Earlier material called this project “OTPless Erlang.” The work now has
          two distinct products: BEAM/Erlang supplies the shared VM, SDK and modern
          tools; an independent Erlang/OTP distribution brings OTP applications and
          familiar commands to that same VM through the installed SDK.
        </p>
        <h2 class="h4 mt-4">The design taking shape</h2>
        <ul>
          <li>One shared VM implementation, with product-specific startup, libraries and commands.</li>
          <li>A public SDK boundary for embedding and for the independent OTP distribution.</li>
          <li>Explicit selection of code, native components and services, with runtime-owned lifecycle and cleanup.</li>
          <li>Independent, source-verified compiler bootstraps for the two distributions.</li>
          <li>Room to evolve modern interfaces while preserving the selected OTP compatibility target through shared mechanisms or adaptation.</li>
        </ul>
        <p><router-link to="/learn/re-imagining-erlang-otp">Read why the products are separated.</router-link></p>
        <h2 class="h4 mt-4">Current development status</h2>
        <p>
          The VM and product ownership migration is complete. The modern command,
          compiler, shell and embedding SDK have recorded installed acceptance on
          Linux interpreter and JIT configurations, including relocation and isolation checks.
          These are bounded results for recorded builds, not a claim of universal compatibility.
        </p>
        <p>
          The independent OTP distribution targets OTP 29.0, but compatibility work
          is unfinished and application expansion is paused. ET product validation
          and socket-sendfile have known failures; Observer and Reltool are not yet
          assembled. wx compatibility and GUI-dependent acceptance remain deferred,
          and several suite coverage gates remain open. Detailed evidence belongs
          in the OTP repository's application and test records.
        </p>
        <p>
          Public interfaces and package tooling remain experimental. Local package
          workflows exist, while the hosted registry is parked. Desktop, mobile,
          portable bundling and a broader package ecosystem remain useful directions
          to explore. The Learn articles retain those ideas alongside their current limits.
        </p>
        <h2 class="h4 mt-4">Lineage and contributing</h2>
        <p>
          This work builds on Erlang/OTP and the contributions of Ericsson and the
          Erlang community. It starts from a recorded upstream source baseline and
          retains upstream licenses and acknowledgments. The experimental Erlangsters
          distributions should not be confused with upstream Erlang/OTP releases.
        </p>
        <p>
          The <a href="https://github.com/beam-erlang">public project organization</a>
          lists published repositories; this site also describes work in development
          checkouts that may not yet be reflected in those public snapshots.
          Useful contributions include reproducible bug reports, documentation,
          SDK consumers and work on clearly bounded compatibility gaps. Consult the
          owning repository's guidance and existing evidence before changing behavior.
        </p>
        <p><router-link to="/download">Check build prerequisites and source availability before getting started.</router-link></p>
      </div>
    </div>
  </div>
</template>
