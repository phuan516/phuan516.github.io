<template>
  <SectionBlock id="projects" label="Projects">
    <ProjectList :projects="active" :open-name="openName" @toggle="toggle" />
    <details class="archived">
      <summary class="archived-summary">Archived projects ({{ archived.length }})</summary>
      <ProjectList :projects="archived" :open-name="openName" class="archived-list" @toggle="toggle" />
    </details>
  </SectionBlock>
</template>

<script setup>
import { ref } from 'vue'
import { resume } from '../content.js'
import ProjectList from './ProjectList.vue'
import SectionBlock from './SectionBlock.vue'

const active = resume.projects.filter((p) => p.status !== 'Archived')
const archived = resume.projects.filter((p) => p.status === 'Archived')

const openName = ref(null)
const toggle = (name) => { openName.value = openName.value === name ? null : name }
</script>

<style scoped>
.archived { margin-top: 2.5rem; }

.archived-summary {
  width: fit-content;
  padding: 0.5rem 0;
  list-style: none;
  cursor: pointer;
  text-decoration: underline;
  text-decoration-thickness: 1px;
  text-decoration-color: var(--muted);
  text-underline-offset: 0.25em;
}
.archived-summary::-webkit-details-marker { display: none; }
.archived-summary:hover { text-decoration-color: currentColor; }

.archived-list { margin-top: 2rem; }
</style>
