<script setup>
import { ref } from 'vue'
import consoleTabs from '@/assets/consoleTabs.yml'

const tabs = consoleTabs.tabs
const activeTab = ref(0)
</script>

<template>
  <div class="showcase">
    <div class="nav nav-tabs" role="group" aria-label="Command examples">
      <button
        v-for="(tab, index) in tabs"
        :key="tab.name"
        type="button"
        class="nav-link"
        :class="{ active: activeTab === index }"
        :aria-pressed="activeTab === index"
        aria-controls="command-example"
        @click="activeTab = index"
      >{{ tab.name }}</button>
    </div>
    <div id="command-example" class="console-panel rounded-bottom p-3" aria-live="polite">
      <pre class="m-0"><code>{{ tabs[activeTab].text }}</code></pre>
    </div>
    <p class="small text-body-secondary mt-3 mb-1">{{ tabs[activeTab].description }}</p>
    <router-link :to="tabs[activeTab].link" class="small">{{ tabs[activeTab].linkText }}</router-link>
  </div>
</template>

<style scoped>
.showcase { min-width: 0; }
.console-panel { color: #f2f2f2; background: #171a1e; min-height: 21rem; }
pre { white-space: pre-wrap; overflow-wrap: anywhere; }
</style>
