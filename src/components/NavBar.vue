<template>
  <nav class="nav" role="navigation" aria-label="Site navigation">
    <div class="nav-inner">
      <a href="#about" class="nav-brand">
        <span class="c-accent">~/</span>{{ resume.github }}
      </a>
      <ul class="nav-links">
        <li v-for="link in links" :key="link.id"><a :href="`#${link.id}`">{{ link.label }}</a></li>
      </ul>
      <button class="theme-btn" @click="$emit('toggle-theme')" title="Toggle theme (T)">
        {{ theme === 'dark' ? '☼' : '☽' }}
      </button>
    </div>
  </nav>
</template>

<script setup>
import { resume } from '../content.js'

defineProps({ theme: { type: String, required: true } })
defineEmits(['toggle-theme'])

const links = [
  { id: 'about', label: 'about' },
  { id: 'experience', label: 'experience' },
  { id: 'projects', label: 'projects' },
  { id: 'skills', label: 'skills' },
  { id: 'contact', label: 'contact' },
]
</script>

<style scoped>
.nav-inner {
  max-width: 1000px;
  margin: 0 auto;
  padding: 4px 32px;
  display: flex;
  align-items: center;
  gap: 24px;
}

.nav-brand {
  color: var(--ink);
  text-decoration: none;
  font-weight: 500;
  font-size: 14px;
  flex-shrink: 0;
}

.nav-links {
  display: flex;
  align-items: center;
  gap: 18px;
  list-style: none;
  flex: 1;
  min-width: 0;
  overflow-x: auto;
  scrollbar-width: none;
}
.nav-links::-webkit-scrollbar { display: none; }

.nav-links a {
  color: var(--muted);
  text-decoration: none;
  font-size: 13px;
  white-space: nowrap;
  padding: 4px 1px;
  border-bottom: 1px solid transparent;
  transition: color 0.15s, border-color 0.15s;
}
.nav-links a:hover { color: var(--ink); border-color: var(--accent); }

.theme-btn {
  background: transparent;
  border: 1px solid var(--line);
  color: var(--muted);
  font-family: inherit;
  font-size: 13px;
  padding: 5px 10px;
  border-radius: 4px;
  cursor: pointer;
  flex-shrink: 0;
  transition: color 0.15s, border-color 0.15s;
}
.theme-btn:hover { color: var(--ink); }

@media (max-width: 480px) {
  .nav-inner { padding: 6px 20px; gap: 14px; }
  .nav-links { gap: 14px; }
}
</style>
