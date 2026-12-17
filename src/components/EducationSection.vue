<template>
  <SectionBlock id="education" label="Education">
    <div v-for="ed in resume.education" :key="ed.school">
      <h3 class="edu-degree">{{ ed.degree }}</h3>
      <p class="edu-school">{{ ed.school }}</p>
      <p class="muted">{{ ed.period }}, {{ ed.detail.replace(/\.$/, '') }}</p>
    </div>
  </SectionBlock>
</template>

<script setup>
import { resume } from '../content.js'
import SectionBlock from './SectionBlock.vue'
</script>

<style scoped>
.edu-degree,
.edu-school {
  font-size: var(--text-lg);
  line-height: 1.35;
}
.edu-school { margin-bottom: var(--gap-tight); }
</style>
