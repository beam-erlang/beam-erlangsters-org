<script setup>
import ShowcaseConsole from '@/widgets/ShowcaseConsole.vue'
</script>

<template>
  <div class="container py-4 py-lg-5">
    <div class="row g-4 g-xl-5 align-items-start">
      <div class="col-12 col-lg-5">
        <p class="text-body-secondary mb-2">An Erlangsters project · Experimental</p>
        <h1 class="display-5 fw-semibold">BEAM/Erlang</h1>
        <p class="fs-4">A modern distribution of the BEAM virtual machine and the Erlang language.</p>
        <p>
          Run Erlang from source, explore it in a shell, or embed the VM in a native
          application. Choose the code and runtime services your application needs
          through explicit composition and a public SDK.
        </p>
        <div class="d-flex flex-wrap gap-2 my-4">
          <router-link to="/download" class="btn btn-primary">Get started</router-link>
          <router-link to="/learn" class="btn btn-outline-secondary">Explore the design</router-link>
        </div>
        <p class="small text-body-secondary">
          Working Linux interpreter and JIT configurations. Interfaces and package
          tooling are still evolving. <router-link to="/about">Read the current status.</router-link>
        </p>
      </div>
      <div class="col-12 col-lg-7">
        <showcase-console />
      </div>
    </div>

    <section class="mt-5 pt-4 border-top" aria-labelledby="shared-vm">
      <h2 id="shared-vm" class="h3">One VM, two distributions</h2>
      <p>
        BEAM/Erlang owns the shared <code>libbeam</code> VM and its SDK. The independent
        Erlang/OTP distribution uses that installed SDK and owns its applications,
        startup, native services and familiar commands.
      </p>
      <div class="row g-3">
        <div class="col-md-6">
          <div class="card h-100 bg-body-tertiary">
            <div class="card-body">
              <h3 class="h5">BEAM/Erlang</h3>
              <p>Modern <code>beam</code> commands, selected runtime components and embedding through a public C interface.</p>
              <router-link to="/learn/embedding-beam">Explore embedding and composition</router-link>
            </div>
          </div>
        </div>
        <div class="col-md-6">
          <div class="card h-100 bg-body-tertiary">
            <div class="card-body">
              <h3 class="h5">Erlang/OTP</h3>
              <p>A separately assembled product targeting OTP 29.0 compatibility. Ownership separation is complete; compatibility work continues.</p>
              <router-link to="/learn/re-imagining-erlang-otp">Understand the relationship</router-link>
            </div>
          </div>
        </div>
      </div>
    </section>
    <p class="mt-4 mb-0">
      The longer-term vision includes <router-link to="/learn/graphical-applications">desktop applications</router-link>,
      <router-link to="/learn/android-and-ios-support">mobile integration</router-link>
      and <router-link to="/learn/standalone-vms">self-contained deployments</router-link>.
      Each topic explains the working foundation and the questions still ahead.
    </p>
  </div>
</template>
