---
layout: home
hero:
  name: FakeSign
  text: 
  tagline: Redirecting...
---

<script setup>
import { onMounted } from 'vue'
onMounted(() => {
  const raw = (navigator.language || navigator.languages?.[0] || 'en').toLowerCase()
  const lang = raw.replace('_', '-')
  let target = '/en/'
  if (lang.startsWith('zh')) {
    target = /^zh-(tw|hk|mo|hant)/.test(lang) ? '/zh-TW/' : '/zh/'
  } else if (lang.startsWith('ja')) {
    target = '/ja/'
  } else if (lang.startsWith('ko')) {
    target = '/ko/'
  } else if (lang.startsWith('fr')) {
    target = '/fr/'
  } else if (lang.startsWith('de')) {
    target = '/de/'
  } else if (lang.startsWith('es')) {
    target = '/es/'
  } else if (lang.startsWith('pt')) {
    target = '/pt/'
  } else if (lang.startsWith('it')) {
    target = '/it/'
  } else if (lang.startsWith('ru')) {
    target = '/ru/'
  } else if (lang.startsWith('ar')) {
    target = '/ar/'
  }
  window.location.replace(target)
})
</script>
