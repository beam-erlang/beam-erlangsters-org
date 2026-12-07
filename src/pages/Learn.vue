<script setup>
import markdownit from 'markdown-it'
import { ref, watch, onUnmounted } from 'vue'
import { useRoute } from 'vue-router'
import catalogue from '@/articles/index.yml'

const markdown = markdownit()
const route = useRoute()
const articleGroups = catalogue.articles_groups
const articleHtml = ref('')
let loadId = 0
onUnmounted(() => { loadId = -1 })

const loadArticle = async () => {
  const myLoad = ++loadId
  const filename = route.params.article || 'learn-otpless-erlang'
  articleHtml.value = ''
  try {
    const module = await import(`../articles/${filename}.md?raw`)
    if (loadId === myLoad) articleHtml.value = markdown.render(module.default)
  } catch {
    if (loadId === myLoad) articleHtml.value = '<h1>Article not found</h1><p><a href="/learn">Return to the reading guide.</a></p>'
  }
}
watch(() => route.params.article, loadArticle, { immediate: true })
</script>

<template>
  <div class="container py-4">
    <div class="row g-4 g-xl-5">
      <aside class="col-12 col-lg-3">
        <button class="btn btn-outline-secondary d-lg-none mb-3" type="button" data-bs-toggle="collapse" data-bs-target="#article-navigation" aria-expanded="false" aria-controls="article-navigation">
          Browse articles
        </button>
        <nav id="article-navigation" class="collapse d-lg-block" aria-label="Learn articles">
          <router-link to="/learn" class="list-group-item list-group-item-action border rounded p-2 mb-3" exact-active-class="active">Reading guide</router-link>
          <div v-for="group in articleGroups" :key="group.title" class="mb-3">
            <p class="small fw-semibold mb-1">{{ group.title }}</p>
            <div class="list-group">
              <router-link v-for="article in group.articles" :key="article.url" :to="article.url" class="list-group-item list-group-item-action" exact-active-class="active">
                {{ article.title }}
              </router-link>
            </div>
          </div>
        </nav>
      </aside>
      <article class="col-12 col-lg-9 article-content" v-html="articleHtml"></article>
    </div>
  </div>
</template>

<style>
.article-content { min-width: 0; overflow-wrap: anywhere; line-height: 1.7; }
.article-content h1 { margin-bottom: 1rem; }
.article-content h2 { font-size: 1.5rem; margin-top: 2rem; }
.article-content h3 { font-size: 1.25rem; margin-top: 1.5rem; }
.article-content pre { padding: 1rem; background: var(--bs-tertiary-bg); border-radius: .375rem; overflow-x: auto; }
.article-content blockquote { border-left: 3px solid var(--bs-border-color); padding-left: 1rem; color: var(--bs-secondary-color); }
.article-content table { display: block; max-width: 100%; overflow-x: auto; margin-bottom: 1rem; }
.article-content th, .article-content td { padding: .5rem .75rem; border: 1px solid var(--bs-border-color); }
</style>
