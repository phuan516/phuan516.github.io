<template>
  <SectionBlock id="skills" label="Skills">
    <dl class="skills">
      <div v-for="(items, category) in resume.skills" :key="category">
        <dt class="muted">{{ category }}</dt>
        <dd class="skills-items">{{ items.join(', ') }}</dd>
      </div>
    </dl>
  </SectionBlock>
</template>

<script setup>
import { resume } from '../content.js'
import SectionBlock from './SectionBlock.vue'
</script>

<style scoped>
.skills {
  display: grid;
  gap: 2rem;
}

.skills-items {
  font-size: var(--text-lg);
  line-height: 1.5;
}
</style>
