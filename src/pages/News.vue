<script setup>
import index from '@/news/index.yml';
</script>

<template>
<div class="container d-flex flex-column mt-4">
  <h1>News and development</h1>
  <p>
    BEAM/Erlang is under active development. Read the
    <router-link to="/about">current project status</router-link> for the working
    architecture, compatibility gaps and longer-term directions.
  </p>
  <h2 class="h4 mt-3">From the upstream and community archive</h2>
  <p class="text-body-secondary">
    These historical items concern upstream Erlang/OTP and the wider Erlang community.
    They are not BEAM/Erlang release announcements or statements of current availability.
  </p>
  <div
    v-for="(metadata, number) in index.news"
    :key="number"
    class="my-1"
  >
    <div class="card border-dark mb-3">
      <div class="card-header">
        <h3 class="h4 mb-1">{{ metadata.title }}</h3>
        <p class="fs-5 mb-1">
          <small>{{ metadata.date }}</small>
          -
          by <small>{{ metadata.author }}</small>
        </p>
      </div>
      <div class="card-body">
        <p class="card-text px-3 py-2">{{ metadata.overview }}</p>
        <router-link
          :to="`/news/${index.news.length - number}`"
          class="btn btn-link"
        >Read More</router-link>
      </div>
    </div>
  </div>
</div>
</template>
