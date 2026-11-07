<template>
  <div class="loading" id="loading">生成粒子中…</div>
  <DownloadCard :theme="theme" @toggle-theme="toggleTheme" />
  <IconWave />
  <div class="typer-section" ref="typerRef">
	    <Typer v-if="typerVisible" :repeat="0" :erase-delay="9999999" :erase-style="'clear'" :type-delay="50" text="Google Antigravity is our agentic development platform, allowing anyone to build in the agent-first era." />
  </div>
</template>

<script setup>
import { ref, watch, onMounted, onBeforeUnmount } from 'vue'
import { Typer } from 'vue3-typer'
import 'vue3-typer/dist/vue-typer.css'
import DownloadCard from './components/DownloadCard.vue'
import IconWave from './components/IconWave.vue'

const theme = ref('light')
function toggleTheme() {
  theme.value = theme.value === 'light' ? 'dark' : 'light'
}
// the stylesheet keys its palette off this attribute, so the page follows the particles
watch(theme, v => { document.documentElement.dataset.theme = v }, { immediate: true })

const typerRef = ref(null)
const typerVisible = ref(false)
let observer = null

onMounted(() => {
  if (!typerRef.value) return
  observer = new IntersectionObserver(([entry]) => {
    if (entry.isIntersecting) {
      typerVisible.value = true
      observer.disconnect()
    }
  }, { threshold: 0.3 })
  observer.observe(typerRef.value)
})

onBeforeUnmount(() => {
  if (observer) observer.disconnect()
})
</script>
