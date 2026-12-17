<template>
  <SectionBlock id="projects" label="Projects">
    <ProjectList :projects="active" />
    <details class="archived">
      <summary class="archived-summary">Archived projects ({{ archived.length }})</summary>
      <ProjectList :projects="archived" class="archived-list" />
    </details>
  </SectionBlock>
</template>

<script setup>
import { resume } from '../content.js'
import ProjectList from './ProjectList.vue'
import SectionBlock from './SectionBlock.vue'

const active = resume.projects.filter((p) => p.status !== 'Archived')
const archived = resume.projects.filter((p) => p.status === 'Archived')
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
