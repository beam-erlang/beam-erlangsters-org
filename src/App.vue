<script setup>
import ModeButton from './widgets/ModeButton.vue'
</script>

<template>
  <header>
    <nav class="navbar navbar-expand-lg border-bottom" aria-label="Main navigation">
      <div class="container">
        <router-link to="/" class="navbar-brand">
          <img src="@/assets/logo.svg" alt="" width="42" height="42" class="d-inline-block align-text-middle me-2">
          BEAM/Erlang
        </router-link>
        <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#main-navigation" aria-controls="main-navigation" aria-expanded="false" aria-label="Toggle navigation">
          <span class="navbar-toggler-icon"></span>
        </button>
        <div class="collapse navbar-collapse" id="main-navigation">
          <ul class="navbar-nav me-auto mb-2 mb-lg-0">
            <li class="nav-item"><router-link class="nav-link" active-class="active" to="/learn">Learn</router-link></li>
            <li class="nav-item"><router-link class="nav-link" active-class="active" to="/download">Get started</router-link></li>
            <li class="nav-item"><router-link class="nav-link" active-class="active" to="/about">About</router-link></li>
            <li class="nav-item"><router-link class="nav-link" active-class="active" to="/news">News</router-link></li>
            <li class="nav-item"><router-link class="nav-link" active-class="active" to="/learn/package-manager">Packages</router-link></li>
          </ul>
          <div class="d-flex align-items-center gap-2 pb-2 pb-lg-0">
            <router-link class="btn btn-primary" to="/learn">Documentation</router-link>
            <mode-button />
            <a class="btn" href="https://github.com/beam-erlang" aria-label="Project organization on GitHub">
              <i class="bi bi-github fs-5" aria-hidden="true"></i>
            </a>
          </div>
        </div>
      </div>
    </nav>
  </header>
  <main class="d-flex">
    <router-view />
  </main>
  <footer class="border-top py-3">
    <div class="container d-flex flex-wrap justify-content-between gap-2 small">
      <span>A project of the Erlangsters community.</span>
      <router-link to="/about">Project and development status</router-link>
    </div>
  </footer>
</template>

<style scoped>
main { flex: 1; min-width: 0; }
</style>
