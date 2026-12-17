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

const props = defineProps({ theme: { type: String, required: true } })
defineEmits(['toggle-theme'])

const other = computed(() => (props.theme === 'dark' ? 'Light' : 'Dark'))

const links = [
  { id: 'about', label: 'About' },
  { id: 'experience', label: 'Experience' },
  { id: 'projects', label: 'Projects' },
  { id: 'volunteering', label: 'Volunteering' },
  { id: 'education', label: 'Education' },
  { id: 'skills', label: 'Skills' },
  { id: 'contact', label: 'Contact' },
]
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

.nav-links {
  display: flex;
  flex-wrap: wrap;
  column-gap: 1.75rem;
}

</style>
