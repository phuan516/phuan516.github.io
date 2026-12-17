<template>
  <SectionBlock id="projects" label="Projects">
    <ProjectList :projects="active" :open-name="openName" @toggle="toggle" />
    <details class="archived">
      <summary class="archived-summary"><span class="link link--target">Archived projects ({{ archived.length }})</span></summary>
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
.archived { margin-top: calc(2.5rem - 0.625rem); }

.archived-summary {
  display: block;
  width: fit-content;
  list-style: none;
  cursor: pointer;
}
.archived-summary::-webkit-details-marker { display: none; }

.archived-list { margin-top: calc(2rem - 0.625rem); }
</style>
