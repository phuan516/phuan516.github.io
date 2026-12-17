<template>
  <nav id="top" class="nav" aria-label="Site navigation">
    <ul class="nav-links">
      <li v-for="link in links" :key="link.id"><a :href="`#${link.id}`" class="link--quiet link--target">{{ link.label }}</a></li>
    </ul>
    <button class="theme-btn link link--quiet link--target" :aria-label="`Switch to ${other.toLowerCase()} theme`" @click="$emit('toggle-theme', $event.currentTarget)">{{ other }}</button>
  </nav>
</template>

<script setup>
import { computed } from 'vue'
import { sections as links } from '../sections.js'

const props = defineProps({ theme: { type: String, required: true } })
defineEmits(['toggle-theme'])

const other = computed(() => (props.theme === 'dark' ? 'Light' : 'Dark'))

</script>

<style scoped>
.nav {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: var(--gap);
  padding-top: 0.75rem;
  font-size: var(--text-sm);
}

/* Phones and short screens: the section bar takes over; this keeps its space and the #top anchor */
@media not ((min-width: 761px) and (min-height: 560px)) {
  .nav {
    visibility: hidden;
    height: var(--bar-h);
    overflow: hidden;
  }
}

.nav-links {
  display: flex;
  flex-wrap: wrap;
  column-gap: 1.75rem;
}

</style>
